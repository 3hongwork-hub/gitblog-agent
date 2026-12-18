---
layout: post
title: "Neo4j와 GraphRAG 패턴을 활용한 계층적 지식 그래프 하이브리드 검색 아키텍처 구축: 벡터 검색의 한계를 넘는 전역 추론 파이프라인"
date: 2026-12-13 09:00:00 +0900
categories: [AI, DataEngineering]
tags: [GraphRAG, Neo4j, KnowledgeGraph, RAG, HybridSearch, LLM]
---

현대 엔터프라이즈 환경에서 기존 벡터 유사도(Dense Vector Retrieval) 기반의 RAG(Retrieval-Augmented Generation) 시스템은 명확한 기술적 한계에 부딪히고 있습니다. "프로젝트 X의 3분기 API 변경 사항은 무엇인가?"와 같은 국소적 팩트 검색(Local Fact Retrieval)에는 뛰어난 성능을 보이지만, "우리 시스템 전체에서 발생한 장애들의 공통 원인은 무엇이며, 어떤 모듈들이 연쇄적으로 취약한가?"와 같은 **전역적 의미 종합(Global Sensemaking)** 및 **다단계 연결 추론(Multi-hop Reasoning)** 질의에서는 심각한 환각(Hallucination)과 컨텍스트 단편화 현상을 드러냅니다.

단순 청크 분할과 코사인 유사도 계산은 문서 내에 존재하는 엔티티 간의 계층적 관계, 인과 구조, 도메인 네트워크 토폴로지를 완전히 소실시키기 때문입니다. 이 문제를 근본적으로 해결하기 위해 2026년 프로덕션 RAG의 새로운 표준으로 자리 잡은 패러다임이 바로 **GraphRAG(Graph-based RAG)**입니다. 

본 포스트에서는 비정형 문서 코퍼스로부터 엔티티 및 관계를 추출하여 지식 그래프를 구성하고, **Leiden 알고리즘 기반 계층적 커뮤니티 탐지(Hierarchical Community Detection)**와 상향식 요약(Bottom-up Summarization)을 결합하여, Neo4j 환경에서 국소 질의(Local Search)와 전역 질의(Global Search)를 완벽히 통합하는 차세대 하이브리드 RAG 파이프라인 구축 기법을 심층적으로 다룹니다.

---

### 1. 비정형 코퍼스 기반 지식 그래프 모델링: 엔티티-관계 자동 추출 파이프라인

GraphRAG 파이프라인의 첫 번째 단계는 텍스트 청크로부터 구조화된 지식 트리플(Subject-Predicate-Object)과 의미적 속성을 도출하는 지식 추출(Knowledge Extraction) 단계입니다. 

단순 정규표현식이나 사전 기반 NER(개체명 인식)은 동음이의어 처리와 문맥 의존적 관계 식별에 취약하므로, 최신 프로덕션 아키텍처에서는 구조화된 스키마 출력(Structured Outputs / Tool Calling)을 강제하는 LLM 프롬프팅 파이프라인을 활용합니다.

```
[원문 텍스트 청크] 
       │
       ▼ (LLM 제약 디코딩: Pydantic Schema)
[엔티티 식별 (Entities) & 관계 매핑 (Relationships)]
       │
       ▼ (Entity Resolution & 임베딩 유사도 결합)
[엔티티 정규화 및 클러스터링]
       │
       ▼ (Graph Database 적재)
[Neo4j 프로퍼티 그래프 (Property Graph)]
```

지식 그래프를 생성할 때 주의할 점은 무분별한 노드 폭증을 방지하기 위한 **엔티티 해소(Entity Resolution / Deduplication)** 과정입니다. 예를 들어 "K8s", "Kubernetes", "쿠버네티스 클러스터"는 동일한 노드 ID로 통합되어야 하며, 이들의 상호작용 속성은 엣지(Edge)의 가중치와 발생 문맥(Contextual Provenance)으로 축적되어야 합니다. 엔티티 임베딩의 코사인 유사도와 Jaro-Winkler 문자열 거리 알고리즘을 융합한 이중 필터링을 통해 그래프의 노이즈를 제어합니다.

---

### 2. Leiden 알고리즘 기반 계층적 커뮤니티 분할과 상향식 요약(Summarization)

그래프 구축만으로는 방대한 전체 데이터셋에 대한 총체적 질문에 답할 수 없습니다. 수천 개의 노드를 매번 프롬프트 컨텍스트에 담는 것은 토큰 비용과 컨텍스트 윈도우 한계상 불가능하기 때문입니다. GraphRAG 아키텍처의 핵심 돌파구는 **계층적 커뮤니티 탐지(Hierarchical Community Detection)** 기법입니다.

1. **그래프 투영 및 가중치 계산**: 노드 간의 동시 출현 빈도와 시맨틱 관계 강도를 기반으로 무방향 가중치 그래프를 생성합니다.
2. **Leiden 커뮤니티 탐지 수행**: Louvain 알고리즘의 결함(연결되지 않은 커뮤니티 생성 문제)을 보완한 Leiden 알고리즘을 실행하여 그래프를 여러 계층(Level 0: 세부 모듈 단위 → Level 1: 서비스 단위 → Level 2: 엔터프라이즈 도메인 단위)으로 재귀적 클러스터링합니다.
3. **상향식 커뮤니티 요약(Bottom-up Summarization)**:
   - 각 리프(Leaf) 커뮤니티에 속한 엔티티와 관계들의 기술적 내용을 LLM을 통해 하나의 구조화된 커뮤니티 리포트(Community Report)로 압축합니다.
   - 상위 레벨 커뮤니티는 하위 커뮤니티의 요약본들을 종합하여 더 넓은 거시적 맥락의 요약 리포트를 생성합니다.

이러한 사전 요약 인덱스를 구축해 두면, 시스템 전반에 걸친 광범위한 질문이 유입되었을 때 원본 청크 수만 개를 탐색할 필요 없이 최상위 레벨의 커뮤니티 리포트들을 직접 맵리듀스(Map-Reduce)하여 즉각적으로 고품질의 전역 답변을 도출할 수 있습니다.

---

### 3. 국소 검색(Local Search)과 전역 검색(Global Search) 하이브리드 쿼리 엔진

구축된 그래프와 커뮤니티 요약 레이어는 사용자의 질의 의도(Query Intent)에 따라 서로 다른 라우팅 경로를 거쳐 추론 엔진으로 전달됩니다.

```
                          [사용자 입력 질의]
                                  │
                   ┌──────────────┴──────────────┐
             (국소적 사실 탐색)              (거시적 추론/주제 탐색)
                   │                             │
                   ▼                             ▼
        [Local Search Engine]          [Global Search Engine]
        - 엔티티 앵커링(Linking)       - 계층적 커뮤니티 리포트 로드
        - k-hop 서브그래프 탐색        - 다중 커뮤니티 중간 응답 생성 (Map)
        - 원본 텍스트 청크 결합        - 중요도 가중 종합 리포팅 (Reduce)
                   │                             │
                   └──────────────┬──────────────┘
                                  ▼
                        [최종 통합 응답 생성]
```

- **Local Search (국소 검색)**: 질의에 특정 엔티티(예: "Auth-Service")가 명시된 경우, 엔티티 노드를 시드(Seed)로 삼아 Neo4j의 Cypher 쿼리를 통해 1-hop, 2-hop 반경의 이웃 노드와 관계를 실시간 추출합니다. 여기에 벡터 인덱스로부터 가져온 고밀도 텍스트 청크를 결합하여 사실 관계의 정확도를 극대화합니다.
- **Global Search (전역 검색)**: 질의가 광범위한 트렌드나 패턴(예: "최근 6개월간 발생한 성능 저하의 주된 아키텍처 패턴은?")을 다룰 경우, 벡터 유사도 탐색 대신 해당 도메인에 매핑된 Leiden 커뮤니티 요약본들을 맵(Map) 단계의 프롬프트 컨텍스트로 공급한 뒤, 최종 리듀스(Reduce) 단계에서 통합 평가 및 가중 답변을 산출합니다.

---

### 4. 실전 구현: Neo4j Cypher 및 GraphRAG 쿼리 엔진 파이프라인

다음은 Python과 `neo4j` 공식 드라이버, 그리고 정형 출력을 활용하여 문서를 그래프로 변환하고 하이브리드 검색을 수행하는 엔드투엔드 파이프라인의 핵심 구현체입니다.

{% raw %}
```python
import os
import json
from typing import List, Dict, Any
from pydantic import BaseModel, Field
from neo4j import GraphDatabase
from openai import OpenAI

# ---------------------------------------------------------
# 1. 엔티티 및 관계 구조화를 위한 Pydantic 스키마 정의
# ---------------------------------------------------------
class Entity(BaseModel):
    name: str = Field(description="정규화된 엔티티 이름 (예: Kafka, OrderService)")
    type: str = Field(description="엔티티 카테고리 (예: Technology, Service, Defect)")
    description: str = Field(description="문맥 내에서의 상세 역할 및 특징")

class Relationship(BaseModel):
    source: str = Field(description="출발지 엔티티 이름")
    target: str = Field(description="도착지 엔티티 이름")
    relation_type: str = Field(description="관계 유형 (예: DEPENDS_ON, CAUSES, IMPLEMENTS)")
    weight: float = Field(default=1.0, description="관계의 연관 강도 (0.0 ~ 1.0)")

class KnowledgeGraphExtraction(BaseModel):
    entities: List[Entity]
    relationships: List[Relationship]

# ---------------------------------------------------------
# 2. Neo4j GraphRAG 인프라 제어 클래스
# ---------------------------------------------------------
class ProductionGraphRAG:
    def __init__(self, uri: str, user: str, password: str, openai_api_key: str):
        self.driver = GraphDatabase.driver(uri, auth=(user, password))
        self.client = OpenAI(api_key=openai_api_key)

    def close(self):
        self.driver.close()

    def extract_graph_elements(self, text_chunk: str) -> KnowledgeGraphExtraction:
        """LLM 구조화된 출력을 활용해 텍스트에서 노드와 엣지 추출"""
        system_prompt = (
            "당신은 엔터프라이즈 시스템 지식 그래프 설계자입니다. "
            "주어진 텍스트로부터 노드(엔티티)와 방향성 있는 엣지(관계)를 엄격히 추출하십시오."
        )
        response = self.client.beta.chat.completions.parse(
            model="gpt-4o-2024-08-06",
            messages=[
                {"role": "system", "content": system_prompt},
                {"role": "user", "content": text_chunk}
            ],
            response_format=KnowledgeGraphExtraction,
            temperature=0.0
        )
        return response.choices[0].message.parsed

    def ingest_to_neo4j(self, extraction: KnowledgeGraphExtraction, chunk_id: str):
        """추출된 메타데이터를 Neo4j 프로퍼티 그래프에 적재"""
        query = """
        // 1. 엔티티 노드 병합 및 업데이트
        UNWIND $entities AS entity
        MERGE (e:Entity {name: toUpper(entity.name)})
        ON CREATE SET 
            e.type = entity.type, 
            e.description = entity.description,
            e.created_at = timestamp()
        ON MATCH SET 
            e.description = e.description + ' | ' + entity.description

        // 2. 청크 출처 노드 연결
        MERGE (c:Chunk {id: $chunk_id})
        MERGE (e)-[:MENTIONED_IN]->(c)

        // 3. 엔티티 간 관계 병합
        WITH c
        UNWIND $relationships AS rel
        MATCH (src:Entity {name: toUpper(rel.source)})
        MATCH (tgt:Entity {name: toUpper(rel.target)})
        MERGE (src)-[r:RELATION {type: toUpper(rel.relation_type)}]->(tgt)
        ON CREATE SET r.weight = rel.weight
        ON MATCH SET r.weight = (r.weight + rel.weight) / 2.0
        """
        entities_data = [e.model_dump() for e in extraction.entities]
        rels_data = [r.model_dump() for r in extraction.relationships]

        with self.driver.session() as session:
            session.run(query, entities=entities_data, relationships=rels_data, chunk_id=chunk_id)

    # ---------------------------------------------------------
    # 3. Local Search: k-hop 서브그래프 기반 심층 질의
    # ---------------------------------------------------------
    def local_search(self, entity_name: str, max_depth: int = 2) -> Dict[str, Any]:
        """주요 엔티티를 기준으로 k-hop 내의 모든 컨텍스트와 원본 청크 추출"""
        query = f"""
        MATCH path = (root:Entity {{name: toUpper($entity_name)}})-[r:RELATION*1..{max_depth}]-(neighbor:Entity)
        OPTIONAL MATCH (neighbor)-[:MENTIONED_IN]->(c:Chunk)
        RETURN 
            root.name AS root,
            [n in nodes(path) | {{name: n.name, type: n.type, desc: n.description}}] AS entities,
            [rel in relationships(path) | {{type: type(rel), rel_type: rel.type, weight: rel.weight}}] AS relationships,
            collect(DISTINCT c.id) AS chunk_references
        LIMIT 50
        """
        with self.driver.session() as session:
            result = session.run(query, entity_name=entity_name)
            subgraph_records = [record.data() for record in result]
            
        return {"entity": entity_name, "subgraph": subgraph_records}
```
{% endraw %}

---

### 4. 결론

**Neo4j 지식 그래프와 벡터 검색을 결합한 GraphRAG 하이브리드 아키텍처**는 단순 의미 유사도 검색이 놓치는 엔티티 간의 다중 홉(Multi-hop) 관계와 전역적 맥락을 완벽하게 포착하여, 엔터프라이즈 RAG의 신뢰도와 추론 깊이를 한 차원 끌어올립니다.