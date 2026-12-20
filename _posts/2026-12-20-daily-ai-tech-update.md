---
layout: post
title: "에이전틱 워크플로우를 위한 자동화된 평가 시스템 구축: LLM-as-a-Judge와 G-Eval 기반의 신뢰성 검증 전략"
date: 2026-12-20 09:00:00 +0900
categories: [AI, Engineering]
tags: [Agent-Evaluation, LLM-as-a-Judge, G-Eval, MLOps, DeepEval]
---

AI 에이전트 기술이 단순한 챗봇을 넘어 복잡한 도구 사용(Tool-use)과 다단계 추론(Multi-step Reasoning)을 수행하는 단계로 진화함에 따라, 개발자들은 전례 없는 난관에 봉착했습니다. 바로 "이 에이전트가 정말 제대로 작동하는가?"라는 질문에 객관적으로 답하는 것이 불가능에 가까워졌다는 점입니다. 기존의 단위 테스트(Unit Test)나 단순 결정론적 검증으로는 비결정론적인 LLM의 궤적(Trajectory)과 도구 호출의 적절성을 평가할 수 없습니다.

단순히 "결과값이 그럴듯하다"는 'Vibe Check' 방식의 평가는 프로덕션 환경에서 치명적인 장애로 이어집니다. 오늘 포스트에서는 에이전트의 사고 과정과 실행 결과를 정량적으로 측정하기 위한 **LLM-as-a-Judge** 패턴과 **G-Eval** 프레임워크를 활용한 자동화된 평가 파이프라인 구축 전략을 심도 있게 다룹니다.

### 1. 에이전트 평가의 패러다임 변화: 결과에서 과정(Trajectory)으로

과거의 RAG(Retrieval-Augmented Generation) 평가는 단순히 질문에 대한 답변의 유사도나 문맥 적합성(Faithfulness)을 측정하는 데 집중했습니다. 하지만 LangGraph나 AutoGen과 같은 프레임워크로 구축된 '에이전틱 워크플로우'에서는 평가의 대상이 완전히 달라집니다.

에이전트는 목표를 달성하기 위해 스스로 계획을 세우고, API를 호출하며, 오류가 발생하면 스스로 수정(Self-correction)합니다. 따라서 우리는 다음과 같은 다차원적인 지표를 측정해야 합니다.

*   **도구 호출 정확도(Tool Selection Accuracy):** 특정 상황에서 적절한 도구를 선택했는가?
*   **추론 일관성(Reasoning Alignment):** 사고 과정(Chain of Thought)이 논리적이며 최종 답변과 일치하는가?
*   **상태 전이 효율성(Step Efficiency):** 불필요한 루프를 돌지 않고 최단 경로로 정답에 도달했는가?
*   **안전성 및 가드레일 준수:** 도구 사용 과정에서 민감한 데이터를 유출하거나 금지된 동작을 수행하지 않았는가?

이러한 복잡한 지표를 인간이 매번 전수 조사할 수 없기에, 우리는 고성능 모델(GPT-4o, Claude 3.5 Sonnet 등)을 '판사(Judge)'로 세워 자동화된 평가 체계를 구축해야 합니다.

### 2. LLM-as-a-Judge와 G-Eval: 정성적 지표의 정량화

**LLM-as-a-Judge**는 특정 평가 루브릭(Rubric, 채점 기준)을 가진 프롬프트를 사용하여 다른 LLM의 출력을 채점하는 방식입니다. 여기서 한 단계 더 나아간 **G-Eval** 기법은 Chain-of-Thought를 평가 프로세스에 도입합니다. 평가 모델이 먼저 평가 기준을 분석하고, 세부적인 평가 단계를 생성한 뒤, 각 단계에 따라 점수를 부여함으로써 인간의 평가와 높은 상관관계(Correlation)를 보여줍니다.

특히 에이전트 평가에서는 '참조 정답(Ground Truth)'이 없는 경우가 많습니다. 이때는 **참조 없는 평가(Reference-less Evaluation)** 모델을 사용합니다. 예를 들어, 에이전트가 생성한 SQL 쿼리가 실행 가능한지, 그리고 원래 질문의 의도를 반영했는지를 실행 로그와 함께 판사 모델에게 전달하여 "정확성" 점수를 도출하는 방식입니다.

### 3. 실전 평가 파이프라인 구현: DeepEval과 CI/CD 통합

실제 엔지니어링 환경에서는 이러한 평가 로직이 개발 워크플로우에 녹아들어야 합니다. 아래 코드는 `DeepEval` 프레임워크를 사용하여 에이전트의 도구 사용 궤적을 평가하는 테스트 케이스 예시입니다.

```python
import pytest
from deepeval import assert_test
from deepeval.test_case import LLMTestCase, ToolCall
from deepeval.metrics import AnswerCorrectnessMetric, GEval
from deepeval.test_utils import assert_test

# 1. 평가 루브릭 정의 (G-Eval 활용)
# 에이전트가 도구를 얼마나 효율적이고 정확하게 사용했는지 평가하는 지표
tool_usage_metric = GEval(
    name="Agentic Tool Efficiency",
    criteria="에이전트가 질문 해결을 위해 최소한의 필요한 도구만 사용했는지, 그리고 호출 인자가 정확한지 평가하세요.",
    evaluation_steps=[
        "사용자의 최종 목표를 확인합니다.",
        "에이전트가 호출한 도구 목록과 인자(Arguments)를 분석합니다.",
        "불필요한 중복 호출이나 잘못된 API 파라미터가 있는지 체크합니다.",
        "1점부터 10점 사이의 점수를 부여합니다. (10점이 최적)"
    ],
    threshold=0.7 # 7점 미만일 경우 테스트 실패
)

def test_agent_customer_lookup():
    # 에이전트 실행 결과 모사 (실제 환경에서는 에이전트 실행 로그를 캡처)
    actual_output = "고객님은 현재 프리미엄 플랜을 이용 중이며, 지난달 사용량은 150GB입니다."
    retrieval_context = ["고객 ID: 12345, 플랜: Premium, 사용량: 150GB"]
    
    # 에이전트가 실행한 도구 호출 궤적
    tool_calls = [
        ToolCall(name="get_customer_info", arguments={"customer_id": "12345"}),
        ToolCall(name="get_usage_stats", arguments={"customer_id": "12345", "month": "last"})
    ]

    # 2. 테스트 케이스 구성
    test_case = LLMTestCase(
        input="ID 12345 고객의 현재 플랜과 지난달 사용량을 알려줘.",
        actual_output=actual_output,
        retrieval_context=retrieval_context,
        # 에이전트의 궤적 정보를 포함하여 평가
        additional_metadata={"tool_calls": tool_calls}
    )

    # 3. 검증 실행
    assert_test(test_case, [tool_usage_metric])

# 실행 방법: pytest test_agent.py
```

위와 같은 테스트 코드를 GitHub Actions와 같은 CI 파이프라인에 통합하면, 에이전트의 프롬프트나 로직을 수정할 때마다 기존의 복잡한 시나리오들이 여전히 잘 작동하는지(Regression Testing) 자동으로 확인할 수 있습니다.

### 결론: 신뢰할 수 있는 에이전트를 향한 여정

AI 에이전트 개발에서 가장 위험한 것은 "잘 되겠지"라는 막연한 기대입니다. 에이전틱 워크플로우가 복잡해질수록, 개발자의 역할은 단순히 코드를 짜는 것을 넘어 **'평가자(Evaluator)를 설계하는 설계자'**로 확장되어야 합니다.

오늘 살펴본 LLM-as-a-Judge와 G-Eval 기반의 자동화 평가 시스템은 에이전트의 블랙박스 내부를 정량적인 지표로 시각화해 줍니다. 이를 통해 우리는 더 과감하게 에이전트를 최적화하고, 프로덕션 환경에서도 흔들리지 않는 신뢰성을 확보할 수 있습니다. 이제 여러분의 에이전트에게도 엄격한 '판사'를 붙여보시기 바랍니다. 그것이 바로 'Vibe Check'에서 벗어나 진정한 AI 엔지니어링으로 나아가는 첫걸음입니다.