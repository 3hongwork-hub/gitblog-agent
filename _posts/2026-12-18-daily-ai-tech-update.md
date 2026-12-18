---
layout: post
title: "Model Context Protocol(MCP)과 FastMCP 기반 엔터프라이즈 에이전트 통합 아키텍처: 사일로화된 도구와 데이터를 연결하는 개방형 표준 인터페이스"
date: 2026-12-18 09:00:00 +0900
categories: [AI Engineering, Architecture]
tags: [MCP, FastMCP, Agent, EnterpriseAI, ToolCalling, JSON-RPC]
---

대규모 언어 모델(LLM)이 복잡한 추론을 수행하고 외부 환경과 상호작용하는 에이전트 패러다임으로 진화함에 따라, 엔지니어링의 병목은 모델 자체의 지능에서 **'외부 시스템 및 데이터와의 연결성(Connectivity)'**으로 이동했습니다. 

과거에는 각 LLM 제공자(OpenAI, Anthropic 등)마다 고유한 함수 호출(Function Calling/Tool Calling) 스키마를 정의해야 했고, 새로운 데이터베이스, 사내 ERP, 모니터링 도구를 추가할 때마다 프롬프트와 래퍼 코드를 재작성하는 N×M 통합 비용이 발생했습니다. 사일로화된 사내 레거시와 분산 클라우드 환경을 LLM 에이전트에 일관되게 주입하는 일은 엔터프라이즈 AI 확장의 가장 큰 장애물이었습니다.

이러한 파편화를 종식시키기 위해 등장한 표준이 바로 **Model Context Protocol(MCP)**입니다. 본 포스트에서는 오픈 스탠다드로 자리잡은 MCP의 내부 프로토콜 스펙을 분석하고, 경량 Python 프레임워크인 **FastMCP**를 통해 엔터프라이즈 환경에서 보안과 트랜잭션을 보장하는 MCP 서버/클라이언트 아키텍처를 프로덕션 레벨로 구축하는 방법을 다룹니다.

---

### 1. Model Context Protocol(MCP)의 본질과 핵심 통신 아키텍처

MCP는 LLM 애플리케이션(Host)과 데이터 소스/외부 도구(Server) 사이의 인터페이스를 USB-C와 같이 범용 표준화하는 개방형 프로토콜입니다. HTTP REST API나 독자적인 gRPC 대신 **JSON-RPC 2.0** 기반의 양방향 통신 계층을 채택하여 에이전트와 도구 간의 결합도를 완전히 분리합니다.

```
+-------------------------------------------------------------+
|                      MCP Host (Claude Desktop, IDE, Agent Core)
|  +--------------------+         +------------------------+  |
|  | Context Management |         | Tool & Resource Router |  |
|  +---------+----------+         +-----------+------------+  |
+------------|--------------------------------|---------------+
             |                                |
   Transport 계층: Stdio / Server-Sent Events (SSE) via HTTP
             |                                |
+------------v--------------------------------v---------------+
|                      MCP Server (FastMCP Pipeline)          |
|  +-------------------+  +-----------------+  +------------+ |
|  | Resources (읽기)  |  | Tools (실행)    |  | Prompts    | |
|  | - DB View, File   |  | - API Trigger   |  | - Template | |
|  +-------------------+  +-----------------+  +------------+ |
+-------------------------------------------------------------+
```

MCP 스펙에서 정의하는 핵심 프리미티브(Primitive)는 다음 세 가지로 구성됩니다:

1. **Resources (리소스)**: 파일, 데이터베이스 레코드, API 응답 등 LLM이 컨텍스트로 읽어들일 수 있는 정적/동적 데이터입니다. 에이전트의 상태를 변경하지 않는 멱등성(Idempotency)을 가집니다.
2. **Tools (도구)**: 모델이 직접 인자를 전달하여 실행할 수 있는 실행 가능한 함수(Executable Actions)입니다. 결제 승인, DB 트랜잭션 커밋, 슬랙 알림 발송 등 시스템 상태를 변화시키는 부수 효과(Side-effect)를 포함합니다.
3. **Prompts (프롬프트 템플릿)**: 서버 측에서 재사용 가능하게 패키징해 둔 프롬프트 파이프라인으로, 일관된 업무 워크플로우를 주입하기 위해 사용됩니다.

통신 전송(Transport) 계층은 로컬 환경을 위한 `stdio(표준 입출력)` 파이프와 분산 엔터프라이즈 환경을 위한 `HTTP with SSE(Server-Sent Events)`를 모두 지원합니다. 이를 통해 원격 클라우드에 배치된 마이크로서비스 형태의 MCP 서버와 에이전트 코어가 실시간 스트리밍으로 안전하게 통신할 수 있습니다.

---

### 2. FastMCP를 활용한 프로덕션 MCP 서버 구현: 데이터 조회와 도구 실행

FastMCP는 FastAPI의 영감을 받아 타입 힌트와 데코레이터 패턴을 통해 고성능 MCP 서버를 즉시 구현할 수 있는 Python 라이브러리입니다. Pydantic v2를 통해 런타임 입력 검증을 자동화하고, LLM이 이해하기 쉬운 완벽한 JSON Schema를 자율 생성합니다.

다음은 사내 PostgreSQL 데이터 웨어하우스의 통계를 안전하게 조회(Resource)하고, 이상 징후 감지 시 인시던트를 발동(Tool)하는 프로덕션 레벨의 MCP 서버 예제입니다.

```python
"""
Enterprise Analytics & Incident Management MCP Server
FastMCP를 활용하여 표준화된 JSON-RPC 리소스 및 도구를 외부에 노출합니다.
"""

from typing import Dict, Any, List
from pydantic import BaseModel, Field
from mcp.server.fastmcp import FastMCP, Context
import httpx
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger("EnterpriseMCPServer")

# 1. MCP 서버 인스턴스 초기화 (HTTP SSE 및 Stdio 호환)
mcp = FastMCP(
    name="Enterprise Core Operations",
    dependencies=["httpx", "pydantic"],
    sse_port=8080
)

# 2. Pydantic 모델을 통한 파라미터 스키마 엄격 정의
class IncidentPayload(BaseModel):
    service_name: str = Field(..., description="장애가 감지된 마이크로서비스 명칭 (예: payment-gateway)")
    severity: str = Field(..., pattern="^(LOW|MEDIUM|HIGH|CRITICAL)$", description="심각도 수준")
    reason: str = Field(..., min_length=10, description="에이전트가 분석한 인시던트 발생 원인 상세")
    metadata: Dict[str, Any] = Field(default_factory=dict, description="관련 메트릭 및 로그 컨텍스트")

# 3. Resource 정의: 에이전트가 읽을 수 있는 실시간 서비스 상태 뷰 (URI 기반)
@mcp.resource("system://metrics/live")
async def get_live_system_metrics() -> str:
    """
    사내 핵심 인프라의 실시간 메트릭 스냅샷을 반환하는 MCP 리소스.
    에이전트는 이 데이터를 사전 문맥(Context)으로 주입받아 추론을 시작합니다.
    """
    logger.info("리소스 조회 요청 수신: system://metrics/live")
    # 실제 환경에서는 시계열 DB(Prometheus 등) 연동
    return """
    [2026-12-18T09:00:00Z System Metric Snapshot]
    - auth-service: CPU 24%, Latency p99 45ms, ErrorRate 0.01% (NORMAL)
    - billing-service: CPU 89%, Latency p99 1850ms, ErrorRate 8.42% (DEGRADED)
    - inventory-service: CPU 42%, Latency p99 80ms, ErrorRate 0.00% (NORMAL)
    """

# 4. Tool 정의: 에이전트가 직접 호출하여 상태를 변경하는 인시던트 티켓팅
@mcp.tool()
async def trigger_incident_escalation(payload: IncidentPayload, ctx: Context) -> Dict[str, Any]:
    """
    메트릭 이상치 분석 결과를 바탕으로 사내 PagerDuty 및 Slack에 인시던트를 에스컬레이션합니다.
    """
    # MCP Context를 통한 호스트 UI 로깅 및 프로그레스 보고
    await ctx.report_progress(progress=0.3, total=1.0)
    ctx.info(f"인시던트 승격 파이프라인 가동: {payload.service_name} (심각도: {payload.severity})")

    # 인시던트 발송 로직 시뮬레이션
    incident_id = f"INC-20261218-{hash(payload.service_name) % 10000:04d}"
    
    await ctx.report_progress(progress=0.8, total=1.0)
    
    # 보안 감사 로그 기록
    logger.warning(
        f"[AUDIT] MCP 에이전트에 의한 인시던트 트리거: {incident_id} | "
        f"대상: {payload.service_name} | 사유: {payload.reason}"
    )

    await ctx.report_progress(progress=1.0, total=1.0)
    
    return {
        "status": "SUCCESS",
        "incident_id": incident_id,
        "escalated_to": "Platform-SRE-OnCall",
        "notified_channels": ["#incident-alerts", "PagerDuty-HighPriority"]
    }

if __name__ == "__main__":
    # 엔터프라이즈 마이크로서비스 모드로 실행 (SSE Transport 지원)
    mcp.run(transport="sse")
```

위 구현에서 주목해야 할 부분은 `Context` 객체를 통한 양방향 상호작용입니다. 장기 실행(Long-running)되는 복합 작업의 경우 `report_progress`를 통해 클라이언트 에이전트에게 실시간 진행률을 알릴 수 있으며, 입력 검증 에러는 JSON-RPC 표준 규격(-32602 Invalid params)에 맞춰 안전하게 호스트로 반환됩니다.

---

### 3. MCP 클라이언트 구현과 에이전트 루프의 런타임 오케스트레이션

MCP 서버가 노출한 메타데이터와 도구 스펙을 수신하여 자율적으로 의사결정을 내리는 엔터프라이즈 에이전트 런타임의 구조입니다. 클라이언트는 기동 시점에 MCP 핸드셰이크를 거쳐 지원 도구 목록(`tools/list`)과 리소스 템플릿을 자동으로 동기화합니다.

```python
"""
Enterprise MCP Client Agent Loop
원격 MCP 서버와 SSE 세션을 수립하고, 반환된 스키마를 모델 함수 호출과 바인딩합니다.
"""

import asyncio
from mcp import ClientSession
from mcp.client.sse import sse_client
from openai import AsyncOpenAI
import json

async def run_enterprise_agent():
    # 엔터프라이즈 환경의 중앙 LLM 게이트웨이 초기화
    llm_client = AsyncOpenAI()

    # 1. MCP 서버로의 비동기 SSE 연결 수립
    async with sse_client("http://localhost:8080/sse") as (read_stream, write_stream):
        async with ClientSession(read_stream, write_stream) as session:
            # 프로토콜 초기화 핸드셰이크 수행
            await session.initialize()
            
            # 2. 동적으로 사용 가능한 리소스 및 도구 목록 검색
            resources = await session.list_resources()
            tools_response = await session.list_tools()
            
            print(f"[Discovery] 감지된 리소스 수: {len(resources.resources)}")
            print(f"[Discovery] 동기화된 도구: {[t.name for t in tools_response.tools]}")

            # 3. 리소스 읽기: 실시간 메트릭 컨텍스트 확보
            metric_data = await session.read_resource("system://metrics/live")
            live_context = metric_data.contents[0].text

            # 4. MCP Tool 스키마를 OpenAI Tool Call 규격으로 인메모리 트랜스파일링
            llm_tools = [
                {
                    "type": "function",
                    "function": {
                        "name": tool.name,
                        "description": tool.description,
                        "parameters": tool.inputSchema
                    }
                }
                for tool in tools_response.tools
            ]

            # 5. 에이전트 추론 실행
            messages = [
                {
                    "role": "system",
                    "content": (
                        "당신은 사내 SRE 자동화 에이전트입니다. 제공된 실시간 시스템 리소스를 분석하고, "
                        "지연율이나 에러율이 임계치를 초과한 서비스가 발견되면 즉시 도구를 호출하여 조치하십시오."
                    )
                },
                {
                    "role": "user",
                    "content": f"시스템 상태를 분석하고 필요시 인시던트를 발동해줘.\n\n[현재 시스템 상태]:\n{live_context}"
                }
            ]

            response = await llm_client.chat.completions.create(
                model="gpt-4o",
                messages=messages,
                tools=llm_tools,
                tool_choice="auto"
            )

            # 6. Tool Call 요청 수신 시 MCP를 통해 격리 실행
            choice = response.choices[0].message
            if choice.tool_calls:
                for tool_call in choice.tool_calls:
                    fn_name = tool_call.function.name
                    fn_args = json.loads(tool_call.function.arguments)
                    
                    print(f"\n[Agent Action] 도구 호출 결정: {fn_name}")
                    print(f"[Payload] {json.dumps(fn_args, indent=2, ensure_ascii=False)}")

                    # MCP Session을 통한 안전한 원격 프로시저 호출
                    tool_result = await session.call_tool(fn_name, arguments=fn_args)
                    
                    # 실행 결과를 컨텍스트에 재주입하여 최종 보고서 생성
                    messages.append(choice)
                    messages.append({
                        "role": "tool",
                        "tool_call_id": tool_call.id,
                        "content": json.dumps(tool_result.content[0].text)
                    })

                final_response = await llm_client.chat.completions.create(
                    model="gpt-4o",
                    messages=messages
                )
                print(f"\n[Final SRE Report]:\n{final_response.choices[0].message.content}")

if __name__ == "__main__":
    asyncio.run(run_enterprise_agent())
```

이 패턴의 핵심 장점은 **도구의 구현 세부사항과 에이전트 코어가 완벽하게 디커플링**된다는 점입니다. 인프라 팀이 새로운 인시던트 조치 도구나 새로운 데이터베이스 리소스를 FastMCP 서버에 배포하더라도, 에이전트 클라이언트의 코드는 단 한 줄도 수정할 필요 없이 동적으로 신규 역량을 획득하게 됩니다.

---

### 4. 엔터프라이즈 환경에서의 MCP 보안 및 거버넌스 전략

1. **최소 권한 원칙(Least Privilege)과 도구 화이트리스트**: 에이전트의 역할에 따라 접근 가능한 MCP Server의 Resource와 Tool 범위를 엄격히 분리하고, 읽기 전용 도구와 상태 변경 도구를 별도의 권한 토큰으로 격리하세요.
2. **민감 작업 승인 게이트(Human-in-the-Loop)**: 인프라 재시작, DB 스키마 변경, 배포 실행 등 고위험 Tool 호출 시에는 MCP 클라이언트 단에서 반드시 운영자의 명시적 승인을 거치도록 인터셉터를 구현해야 합니다.
3. **중앙 감사 로깅(Audit Logging)**: 모든 JSON-RPC 요청과 도구 실행 파라미터, 반환 결과를 중앙 SIEM 시스템에 기록하여 추적 가능성을 확보하세요.

---

### 5. 결론

사일로화된 레거시 시스템과 최신 AI 에이전트를 가장 안전하고 유연하게 연결하는 표준 열쇠는 **Model Context Protocol(MCP)**입니다. FastMCP를 활용해 조직 내부 도구를 표준화된 인터페이스로 모듈화하고, 확장 가능한 엔터프라이즈 에이전트 생태계를 구축해 보세요.