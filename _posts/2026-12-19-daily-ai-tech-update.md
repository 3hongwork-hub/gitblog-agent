---
layout: post
title: "Speculative Decoding과 Medusa 헤드를 활용한 실시간 LLM 추론 가속화: 초거대 모델의 지연 시간을 3배 단축하는 전략"
date: 2026-12-19 09:00:00 +0900
categories: [AI, Infrastructure]
tags: [Speculative Decoding, Medusa, LLM Inference, vLLM, Deep Learning]
---

대규모 언어 모델(LLM)이 비즈니스의 핵심으로 자리 잡으면서, 엔지니어들에게 남겨진 가장 큰 숙제는 '추론 비용(Cost)'과 '지연 시간(Latency)'의 최적화입니다. 특히 Llama 3.1 405B나 GPT-4o 수준의 거대 모델을 실시간 서비스에 도입할 때, 토큰당 생성 속도가 사용자의 인내심을 시험하는 경우가 많습니다. LLM 추론은 본질적으로 메모리 대역폭에 제한을 받는(Memory-bound) 작업이며, 한 번에 하나의 토큰만 생성하는 자기회귀(Auto-regressive) 방식이 병목의 주원인입니다.

오늘 포스트에서는 이 병목을 획기적으로 해결할 수 있는 **Speculative Decoding(추측성 디코딩)**과 그 진화된 형태인 **Medusa(메두사)** 아키텍처를 심층 분석합니다. 별도의 작은 모델을 사용하는 전통적 방식부터, 모델 내부에 다중 예측 헤드를 심는 최신 기법까지 실전 가이드를 제공합니다.

### 1. Speculative Decoding: 초안 작성과 검토의 이중주

Speculative Decoding의 핵심 아이디어는 "작고 빠른 모델(Draft Model)이 여러 토큰을 미리 추측하고, 크고 느린 모델(Target Model)이 이를 한 번에 검증한다"는 것입니다. 

일반적인 디코딩은 10개의 토큰을 만들 때 거대 모델이 10번의 순차적인 Forward Pass를 수행해야 합니다. 반면 Speculative Decoding은 다음과 같은 프로세스를 따릅니다:
1. **Drafting**: 가벼운 모델(예: Llama-3-8B)이 다음 5~6개의 토큰을 빠르게 생성합니다.
2. **Verification**: 거대 모델(예: Llama-3-405B)이 이 5~6개의 토큰을 입력으로 받아 **단 한 번의 Forward Pass**로 각 토큰의 확률 분포를 계산합니다.
3. **Acceptance**: 거대 모델의 판단과 드래프트 모델의 결과가 일치하는 지점까지 토큰을 수용합니다.

이 방식은 거대 모델의 연산 능력이 병렬 처리 시에 더 효율적이라는 점을 이용합니다. 한 번의 연산으로 여러 토큰을 검증하므로, 수용률(Acceptance Rate)이 높을수록 전체 추론 속도는 수 배 이상 빨라집니다.

### 2. Medusa: 별도의 드래프트 모델 없는 단일 모델 가속화

전통적인 Speculative Decoding은 드래프트 모델을 별도로 관리해야 하며, 두 모델 간의 토큰 분포(Tokenizer)가 일치해야 한다는 제약이 있습니다. 이를 극복하기 위해 등장한 것이 **Medusa** 아키텍처입니다.

Medusa는 별도의 모델을 쓰는 대신, 베이스 모델(Target Model)의 마지막 Hidden State 위에 **여러 개의 'Medusa Heads'**를 추가합니다. 
- **Head 1**: 다음 1번째 토큰 예측 (기본 헤드)
- **Head 2**: 다음 2번째 토큰 예측
- **Head 3**: 다음 3번째 토큰 예측

이 헤드들은 파라미터 수가 매우 적은 MLP(Multi-Layer Perceptron) 레이어이며, 베이스 모델을 동결(Freeze)한 상태에서 짧은 시간 내에 학습할 수 있습니다. 추론 시에는 베이스 모델이 하나의 토큰을 결정할 때 Medusa 헤드들이 그 뒤에 올 후보군들을 동시에 쏟아냅니다. 이후 Tree-structured Attention 기술을 통해 여러 후보 경로를 한 번에 검증하여, 드래프트 모델 오버헤드 없이도 성능을 극대화합니다.

### 3. 실전 구축: vLLM과 Medusa를 활용한 고성능 서빙 레이어

최근 vLLM은 Medusa와 Eagle 같은 고급 추측성 디코딩 기법을 공식 지원하기 시작했습니다. 아래는 Medusa 최적화가 적용된 Llama-3 모델을 서빙하는 가상의 파이프라인 구성 예시입니다.

```python
# vLLM을 활용한 Medusa 가속 엔진 설정 예시
from vllm import LLM, SamplingParams

# 1. Medusa 헤드가 포함된 모델 경로 지정
# 일반적으로 베이스 모델과 메두사 웨이트가 병합된 형태를 사용합니다.
model_name = "FasterDecoding/Llama-3-70B-Medusa"

# 2. Medusa 전용 설정과 함께 모델 로드
# num_lookahead_slots는 한 번에 추측할 토큰의 수를 정의합니다.
llm = LLM(
    model=model_name,
    tensor_parallel_size=4, # A100 80GB x 4EA 구성
    speculative_model="medusa", 
    num_lookahead_slots=5, # 5개의 미래 토큰을 동시에 예측
    max_model_len=4096,
    trust_remote_code=True
)

# 3. 샘플링 파라미터 설정
# Medusa는 확정적 검증을 수행하므로 temperature 설정에 유의해야 합니다.
sampling_params = SamplingParams(
    temperature=0.7,
    top_p=0.95,
    max_tokens=512,
    use_beam_search=False
)

# 4. 추론 실행 및 지연 시간 측정
prompts = ["현대적 추론 가속화 기법인 Medusa 아키텍처의 장점을 설명해줘."]
outputs = llm.generate(prompts, sampling_params)

for output in outputs:
    prompt = output.prompt
    generated_text = output.outputs[0].text
    # 수용된 평균 토큰 수(Efficiency) 확인이 가능합니다.
    print(f"Generated: {generated_text}")
    print(f"Token throughput: {len(output.outputs[0].token_ids) / output.metrics.finished_time:.2f} tokens/s")
```

이 아키텍처를 실제 프로덕션에 적용할 때 주의할 점은 **'Tree Attention'의 크기**입니다. 너무 많은 후보 경로를 검증하려고 하면 오히려 거대 모델의 Verification 단계에서 연산 부하가 커져 지연 시간이 늘어날 수 있습니다. 따라서 대상 도메인의 텍스트 정형성(예: 코드 생성은 수용률이 높고, 창의적 글쓰기는 낮음)에 따라 `num_lookahead_slots`를 튜닝하는 과정이 필수적입니다.

### 결론: 지연 시간의 벽을 넘어서는 엔지니어링

Speculative Decoding과 Medusa는 "모델이 크면 느릴 수밖에 없다"는 고정관념을 깨뜨리고 있습니다. 특히 Medusa 방식은 별도의 드래프트 모델 서빙 인프라를 구축할 필요가 없다는 점에서 엔터프라이즈 환경에 매우 매력적입니다.

2026년 현재, 우리는 단순히 모델의 파라미터를 줄이는 양자화(Quantization)를 넘어, 연산의 구조적 병렬성을 극대화하는 알고리즘적 혁신 단계에 와 있습니다. 여러분의 서비스에서 LLM 응답 속도가 비즈니스 전환율의 병목이 되고 있다면, 지금 바로 Medusa 헤드를 통한 추론 가속화를 검토해 보시기 바랍니다. 이는 단순한 속도 개선을 넘어, 더 복잡한 에이전트 워크플로우를 실시간으로 구현할 수 있게 하는 핵심 동력이 될 것입니다.