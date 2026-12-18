---
layout: post
title: "LangGraph 기반의 계층형 멀티에이전트(Hierarchical Multi-Agent) 워크플로우 설계: 서브그래프와 Human-in-the-Loop를 활용한 복합 엔터프라이즈 태스크 자동화"
date: 2026-12-05 09:00:00 +0900
categories: [AI, Agent]
tags: [LangGraph, MultiAgent, Subgraphs, HumanInTheLoop, StateMachine]
---

복잡한 비즈니스 프로세스를 LLM 에이전트로 자동화하려는 시도가 늘어나면서, 단일 ReAct(Reasoning + Acting) 루프에 의존하는 방식의 구조적 한계가 명확해졌습니다. 단일 에이전트에 수십 개의 도구를 바인딩하고 장기 추론(Long-horizon reasoning)을 맡길 경우, 컨텍스트 윈도우가 급격히 오염(Context Poisoning)되고 도구 호출 환각이 증가하며 결정론적인 제어가 불가능해집니다.

이를 해결하기 위해 2026년 엔터프라이즈 AI 아키텍처의 표준으로 자리 잡은 패턴이 바로 **'상태 머신 기반 계층형 멀티에이전트(Hierarchical Multi-Agent with Subgraphs)'**입니다. 본 글에서는 LangGraph를 활용하여 감독관(Supervisor) 에이전트와 도메인 특화 서브그래프(Subgraph)를 결합하고, 중요한 비가역적 액션 이전에 사람의 승인을 받는 Human-in-the-Loop(HITL) 제어 레이어를 프로덕션 레벨로 구현하는 아키텍처를 심도 있게 다룹니다.

---

### 1. 계층형 서브그래프(Hierarchical Subgraphs) 구조와 상태 분리 설계

멀티에이전트 시스템을 안정적으로 프로덕션에 배포하기 위한 첫 번째 원칙은 **'상태(State)의 격리'**입니다. 모든 에이전트가 단일 글로벌 상태를 공유하면 에이전트 간섭이 발생하고 디버깅이 사실상 불가능해집니다. 계층형 구조에서는 최상위 슈퍼바이저 그래프(Top-level Supervisor Graph)가 전체 워크플로우의 상태를 조율하고, 각 도메인 작업(예: 데이터 분석, 보고서 작성, 외부 API 트랜잭션)은 독립된 서브그래프에서 수행됩니다.

서브그래프는 자체적인 내부 스키마(`InternalState`)를 유지하며 작업을 완결하고, 최종 결과물만을 정제된 형태로 부모 그래프의 공유 스키마(`ParentState`)에 반환합니다. 이를 통해 다음과 같은 아키텍처적 이점을 얻을 수 있습니다.

- **컨텍스트 격리**: 서브그래프 내부의 시행착오(중간 도구 호출 로그, 에러 재시도 등)가 최상위 컨텍스트로 전파되지 않아 토큰 비용을 최소화합니다.
- **모듈화 및 재사용성**: 특정 도메인 서브그래프(예: SQL 분석 서브그래프)를 독립적으로 테스트하고 다른 워크플로우에 레고 블록처럼 재사용할 수 있습니다.
- **엄격한 타입 안전성**: Pydantic 스키마를 통해 상태 전이(State Transition) 단계마다 데이터 무결성을 보장합니다.

```
       [Top-level Supervisor Graph]
                   │
      ┌────────────┴────────────┐
      ▼                         ▼
[Research Subgraph]    [Publishing Subgraph]
  - State: Internal      - State: Internal
  - Tools: Web, Docs     - Tools: CMS, Slack
```

---

### 2. 슈퍼바이저 패턴과 조건부 엣지(Conditional Edges)를 통한 동적 오케스트레이션

슈퍼바이저 패턴(Supervisor Pattern)은 마스터 LLM이 작업 지침을 분석하여 적절한 전문 서브그래프 노드로 작업을 라우팅하고 결과를 취합하는 구조입니다. 하드코딩된 체인 방식과 달리, 슈퍼바이저는 런타임에 동적으로 다음 실행할 노드를 결정하거나 모든 서브태스크가 완료되었을 때 워크플로우를 종료(`__end__`)할 수 있습니다.

이때 핵심은 `Command` 객체 및 `Send` API를 활용한 조건부 엣지 라우팅입니다. LangGraph의 현대적 패턴에서는 라우팅 로직을 별도의 엣지 함수로 분리하지 않고, 슈퍼바이저 노드가 의사결정 결과에 따라 다음 목적지와 업데이트할 상태를 원자적으로 방출(Emit)하는 방식을 권장합니다.

---

### 3. Checkpointer 기반의 영속적 상태 저장과 Human-in-the-Loop(HITL)

엔터프라이즈 환경에서 에이전트가 데이터베이스 레코드를 수정하거나, 결제를 승인하거나, 외부 고객에게 이메일을 발송하는 등의 액션을 자율적으로 수행하게 두는 것은 심각한 위험을 수반합니다. 따라서 민감한 노드 직전에 실행을 일시 중단하고 관리자의 검토와 개입을 기다리는 **Human-in-the-Loop(HITL)** 메커니즘이 필수적입니다.

LangGraph는 분산 스토리지(Redis, PostgreSQL 등)를 지원하는 `Checkpointer` 레이어를 통해 그래프의 매 실행 스텝을 체크포인트로 영속화합니다. `interrupt()` 함수를 선언하면 그래프는 특정 노드 진입 전이나 중간에 실행을 안전하게 일시 정지(Suspend)하며, 상태는 고유 `thread_id`와 함께 저장됩니다. 관리자가 외부 UI(대시보드 또는 사내 슬랙 봇)를 통해 상태를 조회하고 승인/반려/수정 페이로드를 전달하면, 그래프는 중단된 지점부터 정확히 복원(Resume)되어 실행을 이어갑니다.

---

### 4. 실전 프로덕션 아키텍처 구현

아래 코드는 데이터 리서치 서브그래프와 슬랙 배포 서브그래프를 제어하며, 배포 직전에 인간의 승인을 받는 프로덕션급 계층형 LangGraph 워크플로우의 전체 구현입니다.

```python
import operator
from typing import Annotated, Sequence, TypedDict, Literal
from pydantic import BaseModel, Field
from langchain_openai import ChatOpenAI
from langchain_core.messages import BaseMessage, HumanMessage, AIMessage, SystemMessage
from langgraph.graph import StateGraph, START, END
from langgraph.checkpoint.memory import MemorySaver
from langgraph.types import interrupt, Command

# -------------------------------------------------------------
# 1. 스키마 정의 (Global State & Worker Schemas)
# -------------------------------------------------------------
class AgentState(TypedDict):
    """최상위 슈퍼바이저 그래프에서 공유되는 상태 스키마"""
    messages: Annotated[Sequence[BaseMessage], operator.add]
    research_data: str
    draft_content: str
    review_status: str

class SupervisorRouter(BaseModel):
    """슈퍼바이저의 라우팅 결정을 구조화하는 Pydantic 모델"""
    next_action: Literal["research_node", "draft_node", "publish_node", "finish"] = Field(
        description="다음에 작업을 위임할 노드 또는 완료 플래그"
    )
    instruction: str = Field(description="선택된 노드에 전달할 구체적 지시사항")

# LLM 초기화
llm = ChatOpenAI(model="gpt-4o", temperature=0)

# -------------------------------------------------------------
# 2. 서브그래프 및 워커 노드 구현
# -------------------------------------------------------------
def research_subgraph_node(state: AgentState) -> dict:
    """자료 조사 작업을 전담하는 서브그래프 노드"""
    query = state["messages"][-1].content
    # 실제 프로덕션에서는 내부 검색기(Retriever)나 웹 검색 서브그래프가 구동됨
    simulated_result = f"'{query}'에 대한 리서치 완료: 2026년 멀티에이전트 시장은 상태 머신 기반이 주도함."
    return {
        "research_data": simulated_result,
        "messages": [AIMessage(content=f"[리서치 팀] 조사 완료: {simulated_result}")]
    }

def drafting_node(state: AgentState) -> dict:
    """조사된 데이터를 기반으로 발행 초안을 작성하는 노드"""
    prompt = f"다음 데이터를 기반으로 사내 보고서 초안을 작성하라: {state['research_data']}"
    response = llm.invoke([SystemMessage(content="당신은 전문 테크니컬 라이터입니다."), HumanMessage(content=prompt)])
    return {
        "draft_content": response.content,
        "messages": [AIMessage(content="[작성 팀] 초안 작성이 완료되었습니다. 검토가 필요합니다.")]
    }

def publishing_hitl_node(state: AgentState) -> Command[Literal["supervisor", "__end__"]]:
    """Human-in-the-Loop를 통해 승인을 받고 최종 배포를 수행하는 노드"""
    draft = state.get("draft_content", "")
    
    # 그래프 실행을 일시 중단하고 관리자에게 검토 요청 데이터를 전달
    human_decision = interrupt({
        "type": "approval_request",
        "message": "작성된 초안을 사내 채널에 배포하시겠습니까?",
        "draft_to_review": draft
    })
    
    # 관리자의 승인 여부에 따른 분기 처리
    if human_decision.get("approved") is True:
        # 피드백이 반영된 경우 초안을 수정된 내용으로 대체
        final_content = human_decision.get("edited_content", draft)
        # 실제 환경: 사내 메시징 툴 또는 CMS API 호출
        publish_message = f"[배포 완료] 다음 내용이 시스템에 반영되었습니다:\n{final_content}"
        return Command(
            goto="supervisor",
            update={
                "review_status": "APPROVED",
                "draft_content": final_content,
                "messages": [AIMessage(content=publish_message)]
            }
        )
    else:
        reject_reason = human_decision.get("reason", "사유 미기재")
        return Command(
            goto="supervisor",
            update={
                "review_status": f"REJECTED: {reject_reason}",
                "messages": [AIMessage(content=f"[배포 반려] 사유: {reject_reason}")]
            }
        )

# -------------------------------------------------------------
# 3. 최상위 슈퍼바이저 노드 구현
# -------------------------------------------------------------
def supervisor_node(state: AgentState) -> Command[Literal["research_node", "draft_node", "publish_node", "__end__"]]:
    """작업 상태를 평가하여 다음 단계를 지시하는 오케스트레이터"""
    supervisor_llm = llm.with_structured_output(SupervisorRouter)
    system_prompt = (
        "당신은 전체 프로젝트를 총괄하는 슈퍼바이저입니다.\n"
        "작업 상태에 따라 알맞은 노드로 라우팅하십시오:\n"
        "1. 리서치 자료가 없으면 -> 'research_node'\n"
        "2. 리서치는 있으나 초안이 없거나 재작성이 필요하면 -> 'draft_node'\n"
        "3. 초안이 있고 검토가 완료되지 않았으면 -> 'publish_node'\n"
        "4. 검토가 완료(APPROVED/REJECTED)되었으면 -> 'finish'"
    )
    
    decision: SupervisorRouter = supervisor_llm.invoke([
        SystemMessage(content=system_prompt),
        *state["messages"]
    ])
    
    if decision.next_action == "finish":
        return Command(goto=END)
    
    return Command(
        goto=decision.next_action,
        update={"messages": [AIMessage(content=f"[슈퍼바이저] {decision.next_action} 단계로 전환: {decision.instruction}")]}
    )

# -------------------------------------------------------------
# 4. 그래프 빌드 및 Checkpointer 연결
# -------------------------------------------------------------
builder = StateGraph(AgentState)

# 노드 등록
builder.add_node("supervisor", supervisor_node)
builder.add_node("research_node", research_subgraph_node)
builder.add_node("draft_node", drafting_node)
builder.add_node("publish_node", publishing_hitl_node)

# 정적 엣지 연결 (워커 완료 후 다시 슈퍼바이저로 제어권 반환)
builder.add_edge(START, "supervisor")
builder.add_edge("research_node", "supervisor")
builder.add_edge("draft_node", "supervisor")

# 상태 저장을 위한 메모리 기반 체크포인터 (프로덕션 환경에서는 PostgresSaver 권장)
checkpointer = MemorySaver()
graph = builder.compile(checkpointer=checkpointer)

# -------------------------------------------------------------
# 5. 실행 및 Human-in-the-Loop 상호작용 시뮬레이션
# -------------------------------------------------------------
if __name__ == "__main__":
    # 고유 스레드 ID로 상태 분리
    config = {"configurable": {"thread_id": "session-enterprise-task-01"}}
    
    initial_input = {
        "messages": [HumanMessage(content="2027년 엔터프라이즈 AI 에이전트 동향을 조사하여 보고서를 작성해줘.")]
    }
    
    print("=== [1단계] 초기 실행 시작 ===")
    for event in graph.stream(initial_input, config, stream_mode="updates"):
        for node_name, update in event.items():
            print(f">> 노드 [{node_name}] 실행 완료")
    
    # 그래프 상태 확인: publish_node의 interrupt에서 대기 중인지 검증
    state_snapshot = graph.get_state(config)
    print(f"\n현재 그래프 정지 여부(Next Nodes): {state_snapshot.next}")
    print(f"인터럽트 페이로드: {state_snapshot.tasks[0].interrupts[0].value}\n")
    
    print("=== [2단계] 관리자 승인 후 재개 ===")
    from langgraph.types import Command
    for event in graph.stream(Command(resume={"approved": True}), config, stream_mode="updates"):
        for node_name, update in event.items():
            print(f">> 재개 후 노드 [{node_name}] 실행 완료")
```

---

### 4. 프로덕션 도입 시 핵심 권장 사항

1. **서브그래프별 독립 상태 스키마 유지**: 상위 그래프와 하위 그래프가 공유할 키만 명확히 매핑하여 에이전트 간 상태 오염을 방지하세요.
2. **영속 체크포인터 필수 사용**: 실제 운영 환경에서는 `MemorySaver` 대신 `PostgresSaver` 또는 `RedisSaver`를 연결해 서버 재시작 후에도 Human-in-the-loop 승인 대기 상태를 유지해야 합니다.

---

### 5. 결론

**LangGraph의 계층형 서브그래프와 인터럽트 기반 승인 게이트**를 결합하면, 자율성과 안전성이라는 두 마리 토끼를 모두 잡은 엔터프라이즈 멀티에이전트 시스템을 구현할 수 있습니다.