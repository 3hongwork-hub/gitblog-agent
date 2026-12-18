---
layout: post
title: "OpenTelemetry GenAI Semantic Conventions와 Arize Phoenix를 활용한 프로덕션 LLM 분산 트레이싱 및 옵저버빌리티 구축"
date: 2026-12-04 09:00:00 +0900
categories: [AI, MLOps]
tags: [OpenTelemetry, LLM Observability, Arize Phoenix, Distributed Tracing, GenAI MLOps]
---

대규모 언어 모델(LLM) 기반 애플리케이션이 프로덕션 환경에 진입하면서 기존 소프트웨어 엔지니어링의 전통적인 APM(Application Performance Monitoring) 방식은 근본적인 한계에 직면했습니다. 전통적인 백엔드 시스템에서는 HTTP 응답 코드, CPU 점유율, 데이터베이스 I/O 지연 시간만으로도 시스템 상태를 충분히 진단할 수 있었습니다. 그러나 RAG(검색 증강 생성), 외부 도구 호출(Tool Calling), 멀티스텝 추론 체인이 결합된 복합 AI 파이프라인에서는 "어느 단계에서 환각이 촉발되었는가?", "어떤 임베딩 검색 쿼리가 잘못된 컨텍스트를 주입했는가?", "급증한 토큰 비용의 진원지는 어디인가?"와 같은 문제를 추적하기 어렵습니다.

이러한 문제를 해결하기 위해 클라우드 네이티브 컴퓨팅 재단(CNCF)은 **OpenTelemetry GenAI Semantic Conventions** 표준을 정립하였으며, 이를 기반으로 오픈소스 분산 트레이싱 도구인 **Arize Phoenix**가 엔터프라이즈 환경의 핵심 옵저버빌리티 솔루션으로 자리 잡았습니다. 본 포스트에서는 특정 클라우드 벤더에 종속되지 않는 표준 오픈텔레메트리 파이프라인을 구축하고, RAG 및 에이전트 시스템의 레이턴시 병목과 품질을 밀리초 단위로 추적하는 프로덕션 레벨의 관측성 아키텍처를 상세히 살펴봅니다.

---

### 1. OpenTelemetry GenAI Semantic Conventions: 표준화된 관측성 스키마

과거 LLM 트레이싱 프레임워크들은 각자 독자적인 메트릭 네이밍과 스키마 형식을 사용했기 때문에 툴을 교체하거나 멀티 플랫폼 환경을 통합할 때 막대한 리팩토링 비용이 발생했습니다. CNCF의 OpenTelemetry(OTel) 워킹 그룹은 생성형 AI 시스템의 입출력, 토큰 수치, 모델 메타데이터를 일관되게 규격화한 **GenAI Semantic Conventions**를 정의했습니다.

GenAI OTel 표준은 모델 호출을 단일 연산(Span)으로 캡슐화하며 다음과 같은 핵심 속성(Attributes)을 강제합니다:

- `gen_ai.system`: LLM 공급자 명칭 (예: `openai`, `anthropic`, `mistral`, `aws.bedrock`)
- `gen_ai.request.model`: 클라이언트가 요청한 기본 모델 식별자 (예: `gpt-4o`, `claude-3-5-sonnet`)
- `gen_ai.response.model`: 실제 추론을 수행한 서빙 인스턴스/모델 명칭
- `gen_ai.usage.input_tokens` / `gen_ai.usage.output_tokens`: 프롬프트 및 완성 토큰의 정량적 메트릭
- `gen_ai.request.temperature`, `gen_ai.request.top_p`: 추론 하이퍼파라미터
- `gen_ai.prompt` / `gen_ai.completion`: 입출력 이벤트 페이로드 (보안 정책에 따라 마스킹 가능)

이 표준을 준수하면 벡터 데이터베이스 검색 Span, 리랭커(Re-ranker) 처리 Span, LLM 추론 Span이 단일 분산 트레이스 컨텍스트(`trace_id` 및 `span_id`)로 연결됩니다. 이를 통해 복합적인 멀티에이전트 시스템에서도 특정 에이전트가 호출한 하위 단계의 병목 지점을 수직적으로 분해하여 분석할 수 있습니다.

```
[Trace: User Query Pipeline (trace_id: 4bf92f3577b34da6)]
 │
 ├── [Span: Vector Embeddings (12ms)] -> model: text-embedding-3-small
 ├── [Span: Vector DB Similarity Search (35ms)] -> top_k: 5
 ├── [Span: Cross-Encoder Reranking (48ms)] -> filtered_k: 3
 └── [Span: LLM Generation (850ms)]
      ├── Attributes: gen_ai.system=openai, gen_ai.usage.output_tokens=312
      └── Events: gen_ai.content.prompt, gen_ai.content.completion
```

---

### 2. 셀프호스팅 Arize Phoenix 기반 중앙 집중식 수집 파이프라인

프로덕션 엔터프라이즈 환경에서는 프롬프트에 포함된 민감 정보(PII)나 기업 내부 기밀이 외부 SaaS 관측성 플랫폼으로 무단 유출되는 것을 엄격히 금지합니다. 따라서 자체 인프라 내에 **OpenTelemetry Collector**와 **Arize Phoenix** 서버를 구축하여 OTLP(OpenTelemetry Protocol) 기반으로 데이터를 전송하는 아키텍처가 권장됩니다.

전체 수집 파이프라인은 다음과 같은 구조로 동작합니다:

1. **애플리케이션 계측 레이어**: OpenTelemetry Python SDK 및 OpenInference 자동 계측 모듈이 LLM 및 벡터 검색 호출을 가로채 표준 OTel Span으로 변환합니다.
2. **OTel Collector (Gateway)**: 서비스 파드들로부터 gRPC/HTTP 프로토콜을 통해 OTLP 데이터를 병렬 수신하고, 배치(Batch) 처리 및 민감 정보(정규표현식 기반 PII)를 스크러빙(Scrubbing)합니다.
3. **Arize Phoenix 백엔드**: Collector로부터 정제된 트레이스 데이터를 수신하여 저장소에 적재하고, 실시간 토큰 사용량 차트, 지연 시간 히스토그램, 체인별 시각화 UI를 제공합니다.

이러한 분리형 아키텍처는 관측성 시스템의 장애가 실제 LLM 서빙 백엔드의 성능 저하(Latency Overhead)로 전이되는 현상을 완벽하게 차단합니다.

---

### 3. 실전 구현: OTel Collector 설정 및 FastAPI 비동기 계측 파이프라인

이제 실제 상용 서비스 환경에서 사용할 수 있는 OpenTelemetry 수집기 설정과 비동기 FastAPI 백엔드 연동 코드를 구현해 보겠습니다.

#### (1) OpenTelemetry Collector 구성 (`otel-collector-config.yaml`)

애플리케이션의 트레이스를 gRPC 포트(4317)로 수신하여 Phoenix 서버로 중계하는 Collector 매니페스트입니다.

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:
    timeout: 1s
    send_batch_size: 256
  memory_limiter:
    check_interval: 2s
    limit_percentage: 80
    spike_limit_percentage: 20

exporters:
  otlp/phoenix:
    endpoint: phoenix:4317
    tls:
      insecure: true
  logging:
    verbosity: basic

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp/phoenix, logging]
```

#### (2) 비동기 RAG 파이프라인의 OTel 커스텀 트레이싱 구현 (`main.py`)

다음은 OpenInference 라이브러리를 통해 OpenAI 호출을 자동 계측하고, 사용자 지정 비즈니스 로직(벡터 검색, 토큰 카운팅)에 수동 Span을 주입하는 완성형 백엔드 코드입니다.

```python
import os
import time
from typing import List, Dict, Any
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

# OpenTelemetry 핵심 모듈 임포트
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter
from opentelemetry.sdk.resources import Resource
from opentelemetry.semconv.resource import ResourceAttributes

# OpenInference 기반 OpenAI 자동 계측
from openinference.instrumentation.openai import OpenAIInstrumentation
from openai import AsyncOpenAI

# 1. OpenTelemetry 리소스 및 추적기(Tracer) 초기화
resource = Resource.create(
    attributes={
        ResourceAttributes.SERVICE_NAME: "enterprise-rag-service",
        ResourceAttributes.SERVICE_VERSION: "1.4.0",
        ResourceAttributes.DEPLOYMENT_ENVIRONMENT: "production",
    }
)

provider = TracerProvider(resource=resource)
# OpenTelemetry Collector의 gRPC 수신 엔드포인트 설정
otlp_exporter = OTLPSpanExporter(
    endpoint=os.getenv("OTEL_EXPORTER_OTLP_ENDPOINT", "localhost:4317"),
    insecure=True,
)
provider.add_span_processor(BatchSpanProcessor(otlp_exporter))
trace.set_tracer_provider(provider)

# OpenAI 클라이언트 자동 계측 활성화 (GenAI OTel 규격 준수)
OpenAIInstrumentation().instrument()

tracer = trace.get_tracer(__name__)
client = AsyncOpenAI(api_key=os.getenv("OPENAI_API_KEY", "mock-key"))

app = FastAPI(title="LLM Observability Production Server")

class QueryRequest(BaseModel):
    query: str
    top_k: int = 3

class QueryResponse(BaseModel):
    answer: str
    sources: List[str]
    latency_ms: float

# 가상 벡터 검색 함수 (OTel 커스텀 계측 적용)
async def mock_vector_retrieval(query: str, top_k: int) -> List[Dict[str, Any]]:
    # 부모 트레이스 컨텍스트 하위에 임베딩/검색 전용 Span 생성
    with tracer.start_as_current_span("vector_database_search") as span:
        span.set_attribute("db.system", "qdrant")
        span.set_attribute("db.collection.name", "enterprise_knowledge")
        span.set_attribute("db.operation", "similarity_search")
        span.set_attribute("db.vector.top_k", top_k)

        start_time = time.time()
        # 실제 환경에서는 Vector DB I/O 발생
        await asyncio.sleep(0.045) 
        
        results = [
            {"id": "doc_102", "content": "차세대 LLM 인프라는 분산 트레이싱을 기본으로 채택합니다.", "score": 0.94},
            {"id": "doc_304", "content": "OTel GenAI 스펙은 토큰 사용량과 레이턴시를 표준 메트릭으로 규정합니다.", "score": 0.89},
        ]
        
        span.set_attribute("db.results_count", len(results))
        span.set_attribute("db.search_duration_ms", (time.time() - start_time) * 1000)
        return results

import asyncio

@app.post("/api/v1/generate", response_model=QueryResponse)
async def generate_rag_response(request: QueryRequest):
    pipeline_start = time.time()

    # 전체 트랜잭션을 포괄하는 루트 Span 생성
    with tracer.start_as_current_span("rag_execution_pipeline") as root_span:
        root_span.set_attribute("user.query", request.query)

        try:
            # 1단계: 지식 베이스 검색
            docs = await mock_vector_retrieval(request.query, request.top_k)
            context_text = "\n".join([doc["content"] for doc in docs])
            doc_ids = [doc["id"] for doc in docs]

            # 2단계: 프롬프트 구성 및 LLM 호출 Span
            system_prompt = (
                "당신은 사내 지식 기반 어시스턴트입니다. "
                "제공된 문맥만을 활용하여 질문에 간결하게 답변하십시오."
            )
            
            # OpenAI API 비동기 호출 (OpenAIInstrumentation에 의해 자동으로 Span 생성 및 수집됨)
            response = await client.chat.completions.create(
                model="gpt-4o-mini",
                messages=[
                    {"role": "system", "content": system_prompt},
                    {"role": "user", "content": f"문맥: {context_text}\n질문: {request.query}"}
                ],
                temperature=0.2,
            )

            generated_answer = response.choices[0].message.content

            # 루트 Span에 주요 결과 메타데이터 바인딩
            root_span.set_attribute("rag.retrieved_documents_count", len(docs))
            root_span.set_attribute("rag.retrieved_ids", doc_ids)
            root_span.set_attribute("rag.output_length", len(generated_answer))

            total_latency = (time.time() - pipeline_start) * 1000

            return QueryResponse(
                answer=generated_answer,
                sources=doc_ids,
                latency_ms=round(total_latency, 2)
            )

        except Exception as e:
            # Span에 에러 상태 기록 및 예외 로깅
            root_span.record_exception(e)
            root_span.set_status(trace.StatusCode.ERROR, str(e))
            raise HTTPException(status_code=500, detail="RAG Pipeline Execution Failed")
```

---

### 4. 트레이스 데이터 분석 및 프로덕션 운영 팁

1. **토큰 비용 및 지연 시간 병목 추적**: 각 Span에 `gen_ai.usage.input_tokens`와 `gen_ai.usage.output_tokens`를 기록하면 어떤 검색 단계나 프롬프트에서 비용과 레이턴시가 급증하는지 즉시 대시보드로 파악할 수 있습니다.
2. **평가(Eval) 루프 연동**: Arize Phoenix에 수집된 실제 프로덕션 트레이스를 주기적으로 샘플링하여 환각(Hallucination) 여부와 검색 정확도(Context Relevance)를 자동 채점하세요.
3. **개인정보(PII) 마스킹**: 트레이스 어트리뷰트에 사용자 원본 입력이나 답변을 기록하기 전, 전화번호·이메일 등 민감 정보를 정규식이나 NER 필터로 마스킹하는 파이프라인을 반드시 선행해야 합니다.

---

### 5. 결론

보이지 않는 시스템은 개선할 수 없습니다. **OpenTelemetry GenAI 표준과 Arize Phoenix 기반의 분산 트레이싱**을 도입하여 블랙박스 같던 LLM 파이프라인을 투명하게 관측하고, 데이터에 기반한 지속적 품질 개선 체계를 구축해 보시기 바랍니다.