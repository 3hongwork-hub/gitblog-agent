---
layout: post
title: "DSPy와 MIPROv2 기반의 선언적 프롬프트 프로그래밍: 파이프라인 자동 컴파일을 통한 LLM 인스트럭션과 Few-shot 최적화"
date: 2026-12-12 09:00:00 +0900
categories: [AI, Software-Engineering]
tags: [DSPy, Prompt-Programming, MIPROv2, LLM-Optimization, Declarative-AI]
---

대규모 언어 모델(LLM)을 활용한 복합 파이프라인을 구축할 때 가장 소모적이고 유지보수를 어렵게 만드는 요소는 단연 '취약한 프롬프트 문자열 튜닝(Prompt Engineering)'입니다. 모델 가중치가 업데이트되거나, 기반 LLM을 Llama 3에서 Claude나 GPT 계열로 교체할 때마다 마크다운 템플릿, Few-shot 예제 포맷, 시스템 인스트럭션을 일일이 수작업으로 재수정해야 하는 기술 부채는 엔터프라이즈 환경에서 매우 치명적입니다.

이제 AI 소프트웨어 엔지니어링은 '수동 프롬프트 작성'에서 PyTorch와 유사한 형태의 **선언적 프롬프트 프로그래밍(Declarative Prompt Programming)** 패러다임으로 진화했습니다. 스탠퍼드 대학교에서 시작된 프레임워크인 **DSPy**는 프롬프트 문자열 조작을 모듈(Module)과 시그니처(Signature)로 추상화하고, 컴파일러(Teleprompter/Optimizer)를 통해 타깃 메트릭을 극대화하는 최적의 인스트럭션 및 데모(Few-shot)를 자동으로 합성합니다. 

이번 글에서는 DSPy의 아키텍처 원리를 짚어보고, 최신 프롬프트 최적화 알고리즘인 **MIPROv2(Multi-prompt Instruction Proposal Optimizer v2)**를 활용해 멀티홉 추론 파이프라인을 자동 컴파일하는 실전 프로덕션 구현을 살펴보겠습니다.

---

### 1. 프롬프트 템플릿의 종말: DSPy의 3대 핵심 추상화 계층

DSPy는 전통적인 딥러닝 프레임워크가 레이어와 손실 함수, 옵티마이저를 분리한 구조를 그대로 LLM 파이프라인에 이식했습니다. 엔지니어는 더 이상 원시 문자열 템플릿을 다루지 않고 세 가지 핵심 계층을 조립합니다.

1. **시그니처(Signatures)**: 함수 인터페이스와 유사하게 입력(Inputs)과 출력(Outputs) 필드의 스키마와 의미론적 역할을 정의합니다. 예를 들어 `question -> context, answer`와 같이 서술하면 모델 호출 시 필요한 필드 매핑이 내부적으로 추상화됩니다.
2. **모듈(Modules)**: PyTorch의 `nn.Module`처럼 동작하며, `Predict`, `ChainOfThought`, `ReAct` 등 다양한 추론 전략을 캡슐화합니다. 모듈들은 중첩되어 복잡한 연산 그래프(Computation Graph)를 구성합니다.
3. **옵티마이저(Teleprompters / Optimizers)**: 검증 데이터셋과 평가 지표(Metric)를 기반으로 파이프라인 내부 각 모듈의 **인스트럭션 텍스트**와 **Few-shot 예제 조합**을 자동으로 탐색 및 튜닝하는 컴파일러 역할을 수행합니다.

이러한 분리를 통해 모델 백엔드를 교체하더라도 파이프라인 코드 자체는 한 줄도 바꿀 필요 없이, 컴파일러를 재실행(Re-compiling)하는 것만으로 최적의 성능을 도출할 수 있습니다.

---

### 2. MIPROv2의 최적화 메커니즘: 베이지안 탐색과 인스트럭션 생성

초기의 텔레프롬프터(BootstrapFewShot 등)는 단순히 파이프라인 실행 중 성공한 트레이스(Trace)를 모아 Few-shot 예제로 주입하는 수준에 머물렀습니다. 반면 **MIPROv2**는 인스트럭션(시스템 프롬프트)과 데모(Few-shot 예제)를 동시에 공동 탐색(Joint Optimization)하는 고도화된 최적화 엔진입니다.

```
+-------------------------------------------------------------+
|                      MIPROv2 Optimizer                      |
|                                                             |
|  1. Trace Generation  -->  2. Instruction Proposal (LLM)    |
|         │                           │                       |
|         ▼                           ▼                       |
|  Candidate Demos Pool      Candidate Instructions Pool      |
|         │                           │                       |
|         └─────────────┬─────────────┘                       |
|                       ▼                                     |
|          3. Bayesian Optimization (TPE)                     |
|           - Score candidate combinations                    |
|           - Maximize Validation Metric                      |
+-------------------------------------------------------------+
                                │
                                ▼
                   Compiled Pipeline Output
```

MIPROv2의 최적화 단계는 다음과 같이 체계적으로 진행됩니다.

- **인스트럭션 제안(Instruction Proposal)**: 파이프라인의 시그니처와 실제 성공/실패 데이터를 바탕으로, 보조 LLM(Teacher LLM)을 실행하여 해당 모듈에 적합한 수십 개의 고품질 자연어 인스트럭션 후보군을 자동 생성합니다.
- **부트스트랩 데모 샘플링(Bootstrap Demo Sampling)**: 모듈 간 상호작용 속에서 생성된 유효 입출력 쌍을 샘플링하여 Few-shot 후보군 풀(Pool)을 구축합니다.
- **베이지안 최적화(Bayesian Optimization via TPE)**: Tree-structured Parzen Estimator(TPE)를 사용하여 인스트럭션 후보와 데모 후보 간의 조합 공간을 탐색합니다. 적은 수의 평가 횟수(Evaluation trials)만으로도 지표를 최대화하는 글로벌 최적의 프롬프트 구성을 찾아냅니다.

---

### 3. 실전 구축: DSPy와 MIPROv2 기반 멀티홉 추론 에이전트 파이프라인

이제 복잡한 질문을 여러 단계로 분해하여 사고하는 멀티홉(Multi-hop) 질문-답변 시스템을 구축하고, MIPROv2를 통해 컴파일하는 전체 파이프라인 코드를 작성해 보겠습니다.

```python
import dspy
from dspy.teleprompt import MIPROv2
from dspy.evaluate import Evaluate
from typing import List

# 1. LLM 런타임 환경 설정
# 실제 운영 환경에 맞춰 메인 추론 모델과 프롬프트 제안을 위한 교사(Teacher) 모델을 분리 설정
turbo = dspy.LM('openai/gpt-4o-mini', temperature=0.7)
teacher = dspy.LM('openai/gpt-4o', temperature=1.0)
dspy.settings.configure(lm=turbo)

# 2. 입출력 시그니처 정의 (선언적 인터페이스)
class GenerateSubQuestions(dspy.Signature):
    """복합 질문을 해결하기 위해 필요한 논리적 세부 질문 목록을 생성합니다."""
    original_question: str = dspy.InputField(desc="사용자의 원본 복합 질문")
    sub_questions: List[str] = dspy.OutputField(desc="순차적으로 해결해야 할 세부 질문 2-3개")

class SynthesizeAnswer(dspy.Signature):
    """원래 질문과 세부 질문-답변 쌍들을 종합하여 최종 결론을 도출합니다."""
    question: str = dspy.InputField()
    sub_answers_context: str = dspy.InputField(desc="수집된 세부 질문과 답변 정보")
    final_answer: str = dspy.OutputField(desc="팩트에 기반한 간결하고 정확한 최종 답변")

# 3. DSPy 모듈을 활용한 파이프라인 네트워크 구축
class MultiHopReasoningModule(dspy.Module):
    def __init__(self):
        super().__init__()
        # 내부 단계별 Chain-of-Thought 모듈 선언
        self.planner = dspy.ChainOfThought(GenerateSubQuestions)
        self.synthesizer = dspy.ChainOfThought(SynthesizeAnswer)

    def forward(self, original_question: str):
        # 1단계: 세부 질문 분해
        plan_res = self.planner(original_question=original_question)
        
        # 2단계: 모의 데이터베이스/검색기 질의 (실제 환경에서는 Retriever 호출)
        collected_context = []
        for q in plan_res.sub_questions:
            # 프로덕션에서는 Vector DB 검색 또는 Web API 연동 수행
            mock_fact = f"[단서: {q} 에 대한 분석 완료]"
            collected_context.append(f"Q: {q}\nA: {mock_fact}")
            
        context_str = "\n".join(collected_context)
        
        # 3단계: 종합 결론 도출
        result = self.synthesizer(question=original_question, sub_answers_context=context_str)
        
        return dspy.Prediction(
            final_answer=result.final_answer, 
            sub_questions=plan_res.sub_questions
        )

# 4. 검증 데이터셋 준비
train_set = [
    dspy.Example(
        original_question="양자 컴퓨팅과 고전 슈퍼컴퓨팅의 하이브리드 아키텍처에서 큐비트 노이즈 보정이 수렴 속도에 미치는 영향은 무엇인가?",
        final_answer="큐비트 노이즈 보정(QEM)은 양자 처리 장치(QPU)의 fidelity를 보장하여 고전 최적화 루프의 그래디언트 오차를 줄임으로써 전반적인 알고리즘 수렴 속도를 대폭 단축시킵니다."
    ).with_inputs('original_question'),
    dspy.Example(
        original_question="MSA 분산 환경에서 Kafka 이벤트 브로커와 Outbox 패턴 적용 시 트랜잭션 일관성이 유지되는 원리는?",
        final_answer="애플리케이션 데이터베이스의 트랜잭션 내에 비즈니스 데이터와 메시지를 outbox 테이블에 원자적으로 커밋한 뒤, CDC 도구가 브로커로 비동기 발행하므로 이중 쓰기 불일치를 원천 차단합니다."
    ).with_inputs('original_question')
]

# 5. 정량적 평가 메트릭 함수 정의 (LLM 기반 평가 또는 규칙 기반 검증)
def multi_hop_metric(example, pred, trace=None):
    # 핵심 키워드 포함 여부 및 답변 포괄성 검증
    target_answer = example.final_answer.lower()
    predicted_answer = pred.final_answer.lower()
    
    # 팩트 유사성 및 서브 질문의 적절성 판단
    is_valid_length = len(predicted_answer) > 30
    sub_q_generated = len(pred.sub_questions) >= 2
    
    # 단순화된 스코어링 로직 (실제는 Semantic / F1 스코어 조합 가능)
    score = 0.0
    if is_valid_length and sub_q_generated:
        score += 0.5
    if any(word in predicted_answer for word in ["수렴", "일관성", "오차", "브로커", "qpu"]):
        score += 0.5
        
    return score

# 6. MIPROv2 텔레프롬프터 기반 파이프라인 컴파일
teleprompter = MIPROv2(
    metric=multi_hop_metric,
    teacher_settings=dict(lm=teacher), # 인스트럭션 제안에 사용할 고성능 모델
    num_candidates=7,                  # 생성할 인스트럭션 후보군 수
    init_temperature=1.0,
    verbose=True
)

print("[INFO] 파이프라인 자동 컴파일(프롬프트 최적화)을 시작합니다...")
uncompiled_pipeline = MultiHopReasoningModule()

compiled_pipeline = teleprompter.compile(
    student=uncompiled_pipeline,
    trainset=train_set,
    num_trials=15,                     # 베이지안 탐색 시행 횟수
    max_bootstrapped_demos=2,          # 주입할 Few-shot 데모 개수
    max_labeled_demos=1
)

# 7. 최적화된 컴파일 파이프라인 영속화 및 실행
compiled_pipeline.save("compiled_multihop_v1.json")
print("[INFO] 최적화된 프롬프트와 데모가 포함된 파이프라인이 저장되었습니다.")

# 실행 테스트
test_query = "대규모 분산 LLM 서빙 시 PagedAttention과 RadixAttention의 메모리 관리 차이점은?"
prediction = compiled_pipeline(original_question=test_query)

print("\n--- [컴파일된 파이프라인 추론 결과] ---")
print(f"생성된 서브 질문: {prediction.sub_questions}")
print(f"최종 답변: {prediction.final_answer}")
```

### 코드 아키텍처 상세 분석

1. **관심사의 완벽한 분리**: `GenerateSubQuestions`와 `SynthesizeAnswer`는 오직 입출력 인터페이스만 규정할 뿐, 내부에 긴 시스템 프롬프트를 하드코딩하지 않습니다.
2. **Teacher-Student 최적화 루프**: 컴파일 과정에서 `teacher` 모델은 파이프라인 모듈의 입력/출력 행동을 관찰하여 모듈별로 가장 적합한 고수준 인스트럭션을 생성(Instruction Proposal)합니다. 이후 실제 서빙 모델인 `student`가 이 인스트럭션과 Few-shot 데모 조합을 실행하며 검증 지표를 계산합니다.
3. **영속화(Serialization)**: `compiled_pipeline.save()`는 최적화된 프롬프트 파라미터(인스트럭션 문자열, 발췌된 최적의 Few-shot 예제 메타데이터)를 JSON 파일로 직렬화합니다. 런타임에는 재최적화 비용 없이 가볍게 로드하여 즉시 프로덕션 트래픽을 처리할 수 있습니다.

---

### 결론: AI 엔지니어링 패러다임의 대전환

수동 프롬프트 엔지니어링은 과거 머신러닝 초기 시절 인간이 수동으로 특징(Feature)을 추출하던 'Feature Engineering'과 같습니다. 딥러닝이 특징 추출을 역전파 알고리즘으로 자동화했듯이, **DSPy와 같은 선언적 프롬프트 프로그래밍은 프롬프트 작성을 컴파일러의 자동 최적화 영역으로 완전히 전환**시키고 있습니다.

MIPROv2를 도입하면 파이프라인의 복잡도가 증가하고 도구 호출(Tool Calling)과 멀티홉 추론 단계가 늘어나더라도, 엔지니어는 데이터셋과 손실(Metric) 함수를 정교화하는 본질적인 시스템 아키텍처 설계에만 집중할 수 있습니다. 수작업 프롬프트 튜닝으로 발생하는 취약성을 제거하고 프로덕션 수준의 안정성과 재현성을 확보하고자 한다면, 선언적 AI 파이프라인으로의 전환을 적극적으로 검토해야 할 시점입니다.