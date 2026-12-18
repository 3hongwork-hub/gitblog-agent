---
layout: post
title: "LangGraph 상태 기반 멀티에이전트 오케스트레이션: 동적 서브그래프와 순환 제어 구조 설계 실전"
date: 2026-09-03 09:00:00 +0900
categories: [AI, Architecture]
tags: [LangGraph, MultiAgent, StateMachine, Python, AIArchitecture]
---

현대 생성형 AI 애플리케이션은 단순한 단발성 질의응답을 넘어, 복잡한 비즈니스 로직을 스스로 분할하고 협업하여 해결하는 '멀티에이전트 시스템'으로 진화하고 있습니다. 고정된 순서로 실행되는 체인(Chain) 아키텍처는 예외 상황이나 동적인 요구사항에 유연하게 대처하지 못하는 한계가 있습니다. 이를 극복하기 위해 상태(State)를 중심으로 에이전트 간의 흐름을 제어하는 상태 기반 오케스트레이션 프레임워크가 필수적입니다.

이번 포스트에서는 **LangGraph**를 활용하여 복잡한 엔터프라이즈 워크플로우를 위한 동적 서브그래프(Subgraphs)와 순환 제어 구조(Cyclic Control Flow)를 어떻게 설계하고 구현하는지 심층적으로 다룹니다.

---

### 1. 상태 기반 오케스트레이션과 순환 제어 구조의 이해

기존의 유향 비순환 그래프(DAG) 기반 파이프라인은 한 번 지난 노드로 되돌아갈 수 없습니다. 반면 AI 에이전트는 코드 실행 결과를 보고 에러가 발생하면 **다시 수정 노드로 되돌아가는 순환 루프(Cycle)**가 반드시 필요합니다.

```
[Start] ──> [Planner Node] ──> [Worker Subgraph]
                  ▲                    │
                  │ (재시도/수정 필요)   ▼
                  └─────────── [Evaluator Node] ──(통과)──> [END]
```

LangGraph는 공유 상태(`TypedDict` 또는 Pydantic 모델)를 리듀서(Reducer) 함수로 안전하게 누적 갱신하며, 조건부 엣지(Conditional Edge)를 통해 런타임 상태에 따른 동적 라우팅을 수행합니다.

---

### 2. 실전 Python 구현: 조건부 순환 루프 및 서브그래프

```python
from typing import TypedDict, Annotated
import operator
from langgraph.graph import StateGraph, END

class OrchestratorState(TypedDict):
    requirement: str
    draft_code: str
    review_feedback: str
    retry_count: int
    logs: Annotated[list[str], operator.add]

def worker_node(state: OrchestratorState):
    attempt = state.get("retry_count", 0) + 1
    feedback = state.get("review_feedback", "")
    # 피드백을 반영해 코드 생성 시뮬레이션
    code = f"# Attempt {attempt}\ndef solve(): return 'ok' # {feedback}"
    return {
        "draft_code": code,
        "retry_count": attempt,
        "logs": [f"[Worker] {attempt}차 코드 생성 완료"]
    }

def evaluator_node(state: OrchestratorState):
    # 첫 번째 시도는 의도적으로 보완 요청, 2회차부터 통과
    if state["retry_count"] < 2:
        return {
            "review_feedback": "예외 처리 보강 필요",
            "logs": ["[Evaluator] 반려 -> 재수정 요청"]
        }
    return {
        "review_feedback": "APPROVED",
        "logs": ["[Evaluator] 최종 검수 통과"]
    }

def route_after_eval(state: OrchestratorState) -> str:
    if state["review_feedback"] == "APPROVED" or state["retry_count"] >= 3:
        return "end"
    return "retry"

builder = StateGraph(OrchestratorState)
builder.add_node("worker", worker_node)
builder.add_node("evaluator", evaluator_node)

builder.set_entry_point("worker")
builder.add_edge("worker", "evaluator")
builder.add_conditional_edges(
    "evaluator",
    route_after_eval,
    {"retry": "worker", "end": END}
)

graph = builder.compile()

if __name__ == "__main__":
    result = graph.invoke({"requirement": "API 핸들러 작성", "retry_count": 0, "logs": []})
    print("\n".join(result["logs"]))
```

---

### 3. 프로덕션 설계 시 핵심 고려사항

1. **무한 루프 방지 상한선(Max Retries)**: 순환 그래프에서는 반드시 `retry_count` 상한을 두어 토큰 비용 폭주를 차단해야 합니다.
2. **체크포인터(Checkpointer) 연동**: 장애 복구와 Human-in-the-loop 승인을 위해 `PostgresSaver` 등 영속적 상태 저장소를 연결하세요.
3. **서브그래프 상태 격리**: 각 도메인 에이전트(리서처, 코더, 리뷰어)는 필요한 최소 필드만 공유 스키마로 노출해 결합도를 낮추는 것이 좋습니다.

---

### 4. 결론

LangGraph의 상태 기반 순환 제어 구조와 서브그래프 패턴은 복잡한 비결정적 AI 작업을 예측 가능하고 복원력 있는 엔터프라이즈 시스템으로 탈바꿈시키는 핵심 설계 도구입니다.
