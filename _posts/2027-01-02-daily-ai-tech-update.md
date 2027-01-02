---
layout: post
title: "Contextual Retrieval의 진화: Late Chunking과 BM25 하이브리드 재순위화를 통한 RAG 검색 품질의 극대화"
date: 2027-01-02 09:00:00 +0900
categories: [AI, Engineering]
tags: [RAG, ContextualRetrieval, LateChunking, SearchOptimization, LLMOps]
---

대규모 언어 모델(LLM)을 활용한 서비스 구축에서 가장 큰 병목 구간은 더 이상 모델의 추론 능력이 아니라, 모델에 전달할 '가장 관련성 높은 지식'을 찾아내는 검색(Retrieval) 단계에 있습니다. 기존의 단순한 고정 길이 청킹(Fixed-size Chunking) 방식은 문맥이 끊기거나, 특정 단락이 전체 문서에서 가지는 의미론적 위치를 상실하는 고질적인 문제를 안고 있습니다.

2027년 현재, RAG(Retrieval-Augmented Generation) 아키텍처는 단순한 벡터 검색을 넘어 **Contextual Retrieval**로 진화하고 있습니다. 본 포스트에서는 텍스트 임베딩 과정에서 문맥 손실을 최소화하는 **Late Chunking** 기법과, 정밀한 키워드 매칭을 보완하는 **BM25 기반 하이브리드 재순위화(Re-ranking)** 전략을 결합하여 검색 정확도를 혁신적으로 개선하는 방법을 다룹니다.

### 1. 고정 길이 청킹의 한계와 Late Chunking의 등장 배경

전통적인 RAG 파이프라인에서는 문서를 512자 혹은 1024자 단위로 먼저 자른 뒤(Chunking), 각 조각을 개별적으로 임베딩 모델에 통과시킵니다. 이 방식의 치명적인 단점은 각 청크가 독립적인 벡터 공간에 매핑되면서, 앞뒤 문맥에 대한 정보를 완전히 잃어버린다는 점입니다. 예를 들어, "이 기술은 비용을 30% 절감한다"는 문장이 포함된 청크에서 '이 기술'이 무엇인지 알기 위해서는 이전 청크의 정보가 필요하지만, 개별 임베딩 방식으로는 이를 포착할 수 없습니다.

**Late Chunking**은 이 순서를 뒤집습니다. 전체 문서를 먼저 임베딩 모델(Transformer)에 통과시켜 전체 토큰에 대한 풍부한 어텐션(Attention) 정보를 생성한 뒤, 그 결과물인 토큰 레벨의 임베딩 벡터들을 청크 단위로 풀링(Pooling)하여 최종 벡터를 생성합니다. 이를 통해 각 청크 벡터는 문서 전체의 맥락이 반영된 'Context-aware' 상태가 됩니다.

### 2. 하이브리드 검색과 Cross-Encoder 기반의 재순위화(Re-ranking)

벡터 유사도(Semantic Search)만으로는 전문 용어나 고유 명사에 대한 정확한 매칭이 어려울 때가 많습니다. 이를 해결하기 위해 전통적인 역색인 기반의 **BM25 알고리즘**을 결합한 하이브리드 검색이 필수적입니다. 하지만 단순히 두 검색 결과를 합치는 것만으로는 부족합니다.

진정한 성능 향상은 **Cross-Encoder** 모델을 활용한 재순위화 단계에서 발생합니다. Bi-Encoder(일반적인 임베딩)가 수백만 개의 문서 중 후보군을 빠르게 추려낸다면, Cross-Encoder는 질문(Query)과 검색된 청크를 쌍(Pair)으로 묶어 딥러닝 모델에 직접 입력함으로써 둘 사이의 상관관계를 훨씬 정밀하게 계산합니다. 이는 계산 비용이 높지만, 최종 LLM에 전달되는 상위 K개의 데이터 품질을 비약적으로 높여 할루시네이션(Hallucination)을 억제합니다.

### 3. 실전 구현: Late Chunking 및 하이브리드 파이프라인 구축

아래 코드는 HuggingFace의 `transformers`와 `Sentence-Transformers`를 활용하여 Late Chunking 개념을 구현하고, 검색 결과를 재순위화하는 핵심 로직의 예시입니다.

```python
import torch
from transformers import AutoModel, AutoTokenizer
from sentence_transformers import CrossEncoder

# 1. Late Chunking 임베딩 구현
def get_contextual_embeddings(text, chunk_ranges, model_name="jinaai/jina-embeddings-v3"):
    tokenizer = AutoTokenizer.from_pretrained(model_name)
    model = AutoModel.from_pretrained(model_name, trust_remote_code=True)
    
    # 전체 텍스트 토크나이징 (Context 유지를 위해 전체 입력)
    inputs = tokenizer(text, return_tensors="pt", truncation=True, max_length=8192)
    
    with torch.no_grad():
        model_output = model(**inputs)
        # 마지막 은닉 상태(Last Hidden State) 추출
        token_embeddings = model_output.last_hidden_state[0]
        
    chunk_vectors = []
    for start, end in chunk_ranges:
        # 각 청크 범위에 해당하는 토큰 임베딩들을 평균 풀링(Mean Pooling)
        # 이 과정에서 이미 각 토큰은 전체 문맥에 대한 Attention 정보를 포함하고 있음
        chunk_vector = torch.mean(token_embeddings[start:end], dim=0)
        chunk_vectors.append(chunk_vector.numpy())
        
    return chunk_vectors

# 2. Cross-Encoder를 활용한 Re-ranking 전략
def rerank_results(query, candidates):
    # 성능과 비용의 균형을 맞춘 BGE-Reranker 모델 사용
    reranker = CrossEncoder('BAAI/bge-reranker-v2-m3')
    
    # (질문, 문서) 쌍 구성
    pairs = [[query, cand['text']] for cand in candidates]
    scores = reranker.predict(pairs)
    
    # 점수에 따라 내림차순 정렬
    for i, score in enumerate(scores):
        candidates[i]['rerank_score'] = score
        
    return sorted(candidates, key=lambda x: x['rerank_score'], reverse=True)

# 실전 워크플로우 예시
full_document = "Contextual Retrieval은 2027년 RAG 시스템의 핵심 지표입니다... (중략) ..."
# 청크 범위 정의 (토큰 인덱스 기준)
sample_ranges = [(0, 100), (100, 250), (250, 500)]

# 컨텍스트가 반영된 임베딩 생성
embeddings = get_contextual_embeddings(full_document, sample_ranges)

# (이후 벡터 DB 검색 및 BM25 결과를 결합한 뒤 rerank_results 호출)
```

### 결론: 검색 품질이 곧 LLM의 지능이다

RAG 시스템의 성능은 단순히 더 좋은 LLM을 쓴다고 해결되지 않습니다. "Garbage In, Garbage Out" 원칙에 따라, 검색 단계에서 문맥이 파괴된 정보를 전달하면 아무리 뛰어난 모델이라도 잘못된 답변을 내놓을 수밖에 없습니다.

오늘 살펴본 **Late Chunking**은 임베딩 단계에서 문맥 보존을 극대화하며, **Hybrid Search와 Cross-Encoder 재순위화**는 검색의 정밀도를 보장합니다. 이러한 고도화된 Retrieval 파이프라인을 구축하는 것은 엔터프라이즈급 AI 에이전트의 신뢰성을 결정짓는 가장 중요한 차별화 포인트가 될 것입니다. 지금 운영 중인 RAG 시스템의 검색 정확도가 낮다면, 청킹 전략과 재순위화 로직부터 점검해 보시기 바랍니다.