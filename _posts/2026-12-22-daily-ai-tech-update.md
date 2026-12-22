---
layout: post
title: "Kubernetes 기반 Ray Cluster와 KEDA를 활용한 동적 GPU 오토스케일링 아키텍처: 가변적인 LLM 추론 부하에 대응하는 비용 효율적 인프라 구축"
date: 2026-12-22 09:00:00 +0900
categories: [MLOps, Infrastructure]
tags: [Kubernetes, Ray, KEDA, GPU-Autoscaling, LLM-Inference]
---

최근 LLM(대규모 언어 모델) 기반 서비스가 프로덕션 환경으로 대거 전개되면서, 엔지니어링 팀이 직면한 가장 큰 숙제는 '성능'과 '비용' 사이의 아슬아슬한 줄타기입니다. 고가의 GPU 자원을 무한정 할당해 두기에는 유휴 시간(Idle time)의 비용 부담이 너무 크고, 그렇다고 트래픽이 몰릴 때 즉각적으로 대응하지 못하면 서비스 지연(Latency)이 발생하여 사용자 경험이 급격히 저하됩니다.

특히 LLM 추론은 일반적인 CPU 기반 워크로드와 달리 모델 로딩 시간, KV 캐시 점유, 높은 VRAM 요구량이라는 특수성을 가집니다. 단순히 CPU 사용량 기반의 HPA(Horizontal Pod Autoscaler)만으로는 이러한 복잡한 지표를 반영하기 어렵습니다. 오늘 포스트에서는 분산 컴퓨팅 프레임워크인 **Ray**를 Kubernetes상에서 운영하는 **KubeRay**와, 이벤트 기반 오토스케일러인 **KEDA(Kubernetes Event-driven Autoscaling)**를 결합하여 실시간 추론 요청량에 따라 GPU 노드를 정교하게 스케일링하는 엔터프라이즈급 MLOps 아키텍처를 살펴보겠습니다.

### 1. KubeRay를 통한 분산 GPU 리소스의 추상화와 효율적 관리

LLM 추론 서비스를 단일 거대 Pod로 띄우는 방식은 모델 크기가 커질수록 한계에 봉착합니다. 특히 다중 GPU를 사용하는 모델(Tensor Parallelism)이나 여러 추론 엔진(vLLM, SGLang 등)을 클러스터 단위로 묶어 관리해야 할 때, Ray는 최적의 추상화 레이어를 제공합니다.

Kubernetes 환경에서 Ray를 구동하는 **KubeRay**는 Ray Head 노드와 Worker 노드들의 생명 주기를 관리합니다. 이를 통해 개발자는 물리적인 서버 구성을 고민할 필요 없이, Python 코드 수준에서 `ray.remote`를 통해 리소스를 할당받을 수 있습니다. 추론 엔진 입장에서는 여러 GPU에 분산된 메모리를 하나의 거대한 풀처럼 활용할 수 있게 되며, 이는 모델 서빙 시 처리량(Throughput)을 극대화하는 핵심 기반이 됩니다. 하지만 KubeRay 자체의 자동 확장 기능만으로는 외부 메시지 큐나 세밀한 Prometheus 지표에 즉각적으로 반응하기 어려운 측면이 있습니다.

### 2. KEDA와 Prometheus 지표 기반의 선제적 GPU 스케일링 전략

Kubernetes의 기본 HPA는 보통 15~30초 단위의 메트릭 수집 주기를 가집니다. 그러나 LLM 서비스에서 갑작스러운 트래픽 스파이크가 발생하면, 이 정도의 지연 시간만으로도 요청 큐가 쌓여 타임아웃이 발생합니다. 여기서 **KEDA**가 구원투수로 등장합니다.

KEDA는 외부 이벤트 소스(Prometheus, Kafka, RabbitMQ 등)를 직접 모니터링하며, 조건이 충족되는 즉시 Kubernetes 리소스를 스케일링합니다. 특히 LLM 추론에서는 다음과 같은 커스텀 지표를 활용한 스케일링이 효과적입니다:
- **Pending Requests**: 추론 엔진(vLLM 등)의 큐에 쌓여 있는 요청 수.
- **KV Cache Usage**: 현재 할당된 GPU 메모리 중 KV 캐시가 차지하는 비중.
- **Token Generation Throughput**: 초당 생성되는 토큰 수 대비 가용 리소스.

KEDA는 이러한 지표가 특정 임계치를 넘는 순간, KubeRay의 Worker 그룹 크기를 즉시 확장하도록 명령을 내립니다. 이는 단순 사용량 기반보다 훨씬 선제적이며, GPU 노드가 프로비저닝되는 시간을 고려하여 'Buffer'를 두는 방식의 스케일링도 가능하게 합니다.

### 3. 실전 아키텍처 구현: RayService와 KEDA ScaledObject 설정

실제 환경에서 이를 구현하기 위해서는 `RayService` 커스텀 리소스와 KEDA의 `ScaledObject`를 연동해야 합니다. 아래는 Prometheus에서 수집한 vLLM의 실시간 큐 크기를 기반으로 Ray Worker 노드(GPU 노드)를 자동 확장하는 설정 예시입니다.

```yaml
# 1. KubeRay - RayService 설정 (vLLM 추론 서버 예시)
apiVersion: ray.io/v1
kind: RayService
metadata:
  name: llm-inference-service
spec:
  rayClusterConfig:
    rayVersion: "2.35.0"
    headGroupSpec:
      rayStartParams: { "dashboard-host": "0.0.0.0" }
      template:
        spec:
          containers:
            - name: ray-head
              image: rayproject/ray-ml:latest-gpu
    workerGroupSpecs:
      - replicas: 1 # 최소 복제본
        minReplicas: 1
        maxReplicas: 10 # 최대 10개 GPU 노드까지 확장
        groupName: gpu-worker-group
        rayStartParams: {}
        template:
          spec:
            containers:
              - name: ray-worker
                image: rayproject/ray-ml:latest-gpu
                resources:
                  limits: { nvidia.com/gpu: 1 } # GPU 할당
---
# 2. KEDA - ScaledObject 설정 (Prometheus 지표 기반)
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: ray-worker-autoscaler
spec:
  scaleTargetRef:
    apiVersion: ray.io/v1
    kind: RayCluster # RayCluster의 WorkerGroup을 타겟팅
    name: llm-inference-service-cluster
  minReplicaCount: 1
  maxReplicaCount: 10
  triggers:
    - type: prometheus
      metadata:
        serverAddress: http://prometheus-server.monitoring.svc.cluster.local:9090
        # vLLM의 대기 중인 요청 수를 쿼리
        query: sum(vllm:num_requests_waiting)
        threshold: "5" # 대기 요청이 5개 이상이면 스케일 아웃 시작
        activationThreshold: "1"
```

위 설정에서 KEDA는 Prometheus를 5초마다 체크하며, `vllm:num_requests_waiting` 지표가 5를 넘어서는 순간 Ray Worker 노드를 증설합니다. 또한, 요청이 없어지면 `minReplicaCount`로 다시 축소하여 비용을 절감합니다. 이때 **Cluster Autoscaler**와 결합하면, Kubernetes 노드 자체가 부족할 때 클라우드(AWS, GCP 등)로부터 실제 GPU 인스턴스를 추가로 할당받는 전체 자동화 파이프라인이 완성됩니다.

### 결론: 지속 가능한 AI 인프라를 향하여

GPU 자원은 현대 IT 인프라에서 가장 비싼 자원 중 하나입니다. 단순히 "많이 띄워두는 것"은 기술적 해결책이 될 수 없습니다. KubeRay를 통해 분산 추론 환경을 표준화하고, KEDA와 Prometheus를 결합하여 실제 워크로드의 '호흡'에 맞춰 리소스를 유동적으로 조절하는 아키텍처는 이제 선택이 아닌 필수입니다.

이러한 동적 오토스케일링 전략은 특히 사용자 유입이 불규칙한 B2C AI 서비스나, 다수의 모델을 동시에 운영해야 하는 엔터프라이즈 AI 플랫폼에서 빛을 발합니다. 인프라의 유연성을 확보함으로써 엔지니어는 인프라 관리의 늪에서 벗어나, 모델의 정확도와 사용자 경험 고도화라는 본연의 가치에 더 집중할 수 있게 될 것입니다. 여러분의 클러스터에도 지금 바로 KEDA를 도입하여 '똑똑한' GPU 관리를 시작해 보시기 바랍니다.