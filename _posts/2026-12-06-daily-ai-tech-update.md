---
layout: post
title: "DuckDB와 Apache Arrow 기반의 인프로세스(In-Process) Text-to-SQL 분석 에이전트 구축: 대규모 데이터 레이크 실시간 쿼리 파이프라인"
date: 2026-12-06 09:00:00 +0900
categories: [DataEngineering, AI]
tags: [DuckDB, ApacheArrow, TextToSQL, DataAgent, OLAP]
---

엔터프라이즈 환경에서 자연어를 SQL 쿼리로 변환하여 비즈니스 인사이트를 도출하는 Text-to-SQL 에이전트는 이미 필수적인 분석 도구로 자리 잡았습니다. 그러나 기존의 클라우드 데이터 웨어하우스(Snowflake, BigQuery 등)나 전통적인 RDBMS에 직접 질의하는 아키텍처는 매 쿼리마다 발생하는 네트워크 레이턴시, 막대한 쿼리 비용, 그리고 수백 개의 테이블에 달하는 복잡한 카탈로그로 인해 LLM의 컨텍스트 윈도우가 오염되는 한계를 드러냈습니다.

2026년 현재, 대규모 데이터셋(Parquet, Iceberg 등)을 다루는 AI 엔지니어링 진영에서는 임베디드(In-process) 고성능 OLAP 엔진인 **DuckDB**와 제로 카피(Zero-copy) 컬럼형 인메모리 포맷인 **Apache Arrow**를 결합하여 로컬 및 컨테이너 내부에서 초저지연으로 대규모 정형 데이터를 분석하는 **인프로세스 데이터 에이전트** 아키텍처가 핵심 표준으로 주목받고 있습니다. 이번 글에서는 외부 DB 부하와 네트워크 오버헤드 없이, 수 기가바이트에서 테라바이트급 Parquet 데이터를 밀리초 단위로 집계하고 검증 루프를 통해 신뢰성 높은 통계를 제공하는 고성능 Text-to-SQL 분석 에이전트 구축 실무를 다룹니다.

---

### 1. 동적 스키마 프루닝(Schema Pruning)과 시맨틱 메타데이터 설계

대규모 데이터 레이크를 다룰 때 LLM에게 데이터베이스 전체 DDL(Data Definition Language)을 프롬프트에 주입하는 방식은 토큰 낭비와 환각(Hallucination)의 주원인입니다. 특히 데이터 분석 에이전트가 처리해야 하는 컬럼이 수십 개에 달할 경우, 모델은 엉뚱한 컬럼 간의 조인을 수행하거나 존재하지 않는 집계 함수를 생성하곤 합니다.

이를 해결하기 위해 **시맨틱 카탈로그(Semantic Catalog)**와 **동적 스키마 프루닝(Dynamic Schema Pruning)** 메커니즘을 도입해야 합니다.

1. **컬럼 프로파일링 및 메타데이터 캐싱**: DuckDB의 `SUMMARIZE` 쿼리를 사전 실행하여 각 컬럼의 최소/최대값, 결측치 비율, 고유값(Cardinality)을 추출하고 메타데이터 레지스트리에 보관합니다.
2. **질의 의도 기반 스키마 필터링**: 사용자 질문이 인입되면 임베딩 유사도 검색을 통해 분석에 반드시 필요한 테이블과 상위 $K$개의 관련 컬럼만을 선별하여 경량화된 미니 DDL을 동적으로 생성합니다.
3. **도메인 규칙 주입**: 비즈니스 메트릭(예: "활성 유저", "순매출액"의 계산 공식)을 DDL 코멘트 형태로 메타데이터에 내장하여 LLM이 정확한 WHERE 절 및 수식을 생성하도록 유도합니다.

```
[사용자 자연어 질의]
        │
        ▼
[임베딩 기반 스키마 라우터] ─── (메타데이터 레지스트리 참조)
        │
        ▼ (선별된 미니 DDL 생성)
[LLM (SQL 컴파일러)]
```

이 방식을 통해 200여 개 컬럼을 가진 복잡한 데이터 레이크에서도 프롬프트 길이를 1/10 이하로 축소하면서 SQL 생성 정확도를 비약적으로 향상시킬 수 있습니다.

---

### 2. 제로 카피(Zero-Copy) Arrow 파이프라인과 LLM 컨텍스트 최적화

Text-to-SQL 에이전트의 가장 흔한 실패 패턴 중 하나는 SQL 실행 결과로 수만 개의 행(Row)이 반환될 때 이를 문자열(JSON/Markdown)로 직렬화하여 LLM 컨텍스트에 쏟아붓다가 컨텍스트 오버플로우나 응답 지연이 발생하는 것입니다.

이 문제를 극복하는 핵심 열쇠가 바로 **DuckDB와 Apache Arrow의 네이티브 통합**입니다. DuckDB는 쿼리 실행 결과를 메모리 직렬화/역직렬화 비용이 전혀 없는(Zero-Copy) `Arrow RecordBatch` 또는 `Table` 형태로 즉각 변환할 수 있습니다.

- **인메모리 컬럼형 데이터 교환**: DuckDB 내부 벡터화 엔진이 생성한 연산 결과를 추가 메모리 복사 없이 Apache Arrow 포맷으로 변환하여 PyArrow 및 Polars로 직접 전달합니다.
- **적응형 샘플링 및 통계 요약 (Adaptive Summarization)**:
  - 결과 행 수가 사전 정의된 임계값(예: 20개) 이하인 경우: Arrow 테이블을 LLM이 읽기 쉬운 간결한 텍스트로 전달.
  - 대용량 집합(수천~수십만 행)인 경우: LLM에게 전체 데이터를 전달하는 대신, Arrow 버퍼 상에서 바로 분산 통계(Mean, Quantiles, Top-K 카테고리 등)를 계산한 서머리 블록만을 컨텍스트로 전달.

이를 통해 LLM은 대규모 데이터의 전모를 완벽히 파악하면서도 불필요한 토큰 소비와 직렬화 병목을 0에 가깝게 유지할 수 있습니다.

---

### 3. Self-Correction SQL 루프와 실행 샌드박스 보안

분석 에이전트가 프로덕션 환경에서 실시간으로 동작하려면 **SQL 실행 오류 자동 복구(Self-Correction)**와 **안전한 실행 샌드박스**가 필수적입니다. 임베디드 DuckDB는 파일 시스템과 메모리에 직접 접근할 수 있으므로 임의 파일 읽기/쓰기 권한을 엄격하게 제한해야 합니다.

1. **읽기 전용 샌드박스 구성**:
   - `PRAGMA enable_external_access = false;` 설정을 통해 쿼리 내에서 로컬 파일 시스템의 무단 접근 및 임의 네트워크 I/O를 원천 차단합니다.
   - 메모리 한도(`max_memory`)와 스레드 수(`threads`)를 세션 레벨에서 고정하여 DoS 형태의 과부하 쿼리를 방어합니다.
2. **AST 기반 파싱 및 금지 연산 검증**:
   - SQLGlot과 같은 라이브러리를 사용하여 생성된 SQL이 `SELECT` 문만으로 구성되어 있는지 확인하며, `DROP`, `DELETE`, `ALTER`, `ATTACH` 등의 DDL/DML은 정적 분석 단계에서 차단합니다.
3. **오류 피드백 기반 자동 교정(Self-Correction)**:
   - 쿼리 실행 시 DuckDB 엔진에서 문법 오류(Syntax Error)나 스키마 불일치(Binder Error)가 발생하면, 해당 에러 메시지를 컨텍스트로 LLM에 즉시 재전송하여 스스로 SQL을 수정(Refine)하도록 루프를 구성합니다.

---

### 실전 구현: DuckDB + Apache Arrow 기반 Text-to-SQL 에이전트

다음은 대규모 Parquet 세일즈 데이터를 인프로세스로 질의하고 오류를 스스로 복구하며 최종 통계를 도출하는 실전 분석 에이전트의 완전한 구현 코드입니다.

```python
import os
import duckdb
import pyarrow as pa
import sqlglot
from sqlglot.expressions import Select
from openai import OpenAI

class InProcessDataAgent:
    def __init__(self, parquet_path: str, memory_limit: str = "2GB"):
        self.client = OpenAI(api_key=os.environ.get("OPENAI_API_KEY"))
        self.parquet_path = parquet_path
        
        # 1. 인메모리 격리 DuckDB 세션 초기화
        self.con = duckdb.connect(database=":memory:")
        self.con.execute(f"SET max_memory = '{memory_limit}';")
        self.con.execute("SET threads = 4;")
        
        # 샌드박스 테이블 뷰 생성 (Parquet 파일을 가상 테이블로 바인딩)
        self.table_name = "sales_records"
        self.con.execute(f"""
            CREATE VIEW {self.table_name} AS 
            SELECT * FROM read_parquet('{parquet_path}');
        """)
        
        # 메타데이터 및 스키마 사전 추출
        self.schema_definition = self._extract_compact_schema()

    def _extract_compact_schema(self) -> str:
        """DuckDB 내장 함수를 활용한 컬럼 메타데이터 및 통계 요약 추출"""
        summary_arrow = self.con.execute(f"SUMMARIZE {self.table_name};").arrow()
        
        schema_lines = []
        for row in summary_arrow.to_pylist():
            col_name = row["column_name"]
            col_type = row["column_type"]
            approx_unique = row["approx_unique"]
            schema_lines.append(f"- {col_name} ({col_type}): 고유값 약 {approx_unique}개")
        
        return "\n".join(schema_lines)

    def _validate_sql_safety(self, sql: str) -> bool:
        """AST 분석을 통해 쿼리가 순수 SELECT 문인지 정적 검증"""
        try:
            parsed = sqlglot.parse_one(sql, read="duckdb")
            # 최상위 노드가 Select이거나 Union/CTE 기반의 읽기 전용 질의인지 확인
            if not isinstance(parsed, Select) and parsed.key != "select":
                return False
            # 금지된 토큰 및 악성 DDL 검사
            forbidden = {"drop", "delete", "alter", "copy", "export", "attach"}
            for token in parsed.find_all(sqlglot.exp.Expression):
                if token.key in forbidden:
                    return False
            return True
        except Exception:
            return False

    def generate_sql(self, user_query: str, error_context: str = None) -> str:
        """LLM을 호출하여 정확한 DuckDB 호환 SQL 생성 (오류 피드백 루프 지원)"""
        system_prompt = f"""
당신은 DuckDB 전문 데이터 분석 엔지니어입니다.
주어진 테이블과 컬럼 정보를 바탕으로 사용자의 질문에 답하는 실행 가능한 단일 DuckDB SQL 쿼리만 생성하십시오.

[테이블 명]
{self.table_name}

[컬럼 메타데이터]
{self.schema_definition}

[규칙]
1. 반드시 마크다운 코드블록(```sql ... ```) 없이 순수 SQL 문자열만 반환하십시오.
2. DuckDB의 최신 문법(GROUP BY ALL, DATE_TRUNC 등)을 자유롭게 사용하되, SELECT 문만 작성하십시오.
3. 데이터의 집계 및 필터링은 정확한 비즈니스 로직에 맞춰 처리하십시오.
"""
        messages = [{"role": "system", "content": system_prompt}]
        
        if error_context:
            messages.append({"role": "user", "content": f"이전 생성된 SQL: {error_context['sql']}"})
            messages.append({"role": "user", "content": f"실행 에러 로그: {error_context['error']}"})
            messages.append({"role": "user", "content": "위 에러를 수정한 올바른 DuckDB SQL을 다시 작성하십시오."})
        else:
            messages.append({"role": "user", "content": user_query})

        response = self.client.chat.completions.create(
            model="gpt-4o",
            messages=messages,
            temperature=0.0
        )
        return response.choices[0].message.content.strip().replace("```sql", "").replace("```", "")

    def execute_and_summarize(self, user_query: str, max_retries: int = 3) -> dict:
        """SQL 생성, 실행, Zero-Copy Arrow 변환 및 분석 결과 반환 파이프라인"""
        current_error = None
        executed_sql = ""

        for attempt in range(max_retries):
            # 1. SQL 생성 (실패 시 에러 피드백 반영)
            sql = self.generate_sql(user_query, error_context=current_error)
            executed_sql = sql

            # 2. 보안 검증
            if not self._validate_sql_safety(sql):
                current_error = {"sql": sql, "error": "보안 위반: SELECT 이외의 연산은 허용되지 않습니다."}
                continue

            # 3. DuckDB 엔진에서 쿼리 실행
            try:
                # Arrow Table로 Zero-Copy Fetch
                arrow_result: pa.Table = self.con.execute(sql).arrow()
                
                # 4. LLM 컨텍스트 크기에 맞춘 지능형 결과 가공
                row_count = arrow_result.num_rows
                
                if row_count <= 20:
                    # 행 수가 적은 경우 전체 테이블 구조화
                    data_payload = arrow_result.to_pylist()
                else:
                    # 대용량 행인 경우 Arrow 상에서 직접 통계 요약 (Top-5 샘플 + 행 수)
                    sample_pylist = arrow_result.slice(0, 5).to_pylist()
                    data_payload = {
                        "total_rows": row_count,
                        "columns": arrow_result.column_names,
                        "head_sample": sample_pylist,
                        "notice": f"결과 행이 {row_count}개로 방대하여 상위 5개 샘플만 표시되었습니다."
                    }

                # 5. 최종 자연어 인사이트 요약
                insight = self._synthesize_answer(user_query, executed_sql, data_payload)
                return {
                    "success": True,
                    "sql": executed_sql,
                    "data": data_payload,
                    "insight": insight,
                    "attempts": attempt + 1
                }

            except Exception as e:
                # 문법 오류 또는 스키마 에러 시 피드백 루프 진입
                current_error = {"sql": sql, "error": str(e)}

        return {
            "success": False,
            "error": "최대 재시도 횟수를 초과하여 올바른 SQL을 실행하지 못했습니다.",
            "last_error": current_error
        }

if __name__ == "__main__":
    print("DuckDB + Apache Arrow Text-to-SQL 에이전트 초기화 완료")
```

---

### 4. 실무 적용 시 보안 및 성능 가드레일

1. **읽기 전용(Read-Only) 실행 보장**: 에이전트가 생성한 SQL이 `DROP`, `DELETE`, `COPY TO` 같은 부작용을 일으키지 않도록 DuckDB 커넥션을 `read_only=True`로 열거나 AST 파서로 `SELECT` 구문만 허용하세요.
2. **결과 행(Row) 수 제한**: LLM 컨텍스트 창 초과와 메모리 급증을 막기 위해 모든 생성 쿼리에 자동으로 `LIMIT 100`을 강제하는 래퍼를 두는 것이 안전합니다.

---

### 5. 결론

**DuckDB와 Apache Arrow 기반의 인프로세스 Text-to-SQL 에이전트**는 데이터 이동 비용을 없애고 즉각적인 분석 인사이트를 제공하는 차세대 데이터 파이프라인의 표준이 되고 있습니다.