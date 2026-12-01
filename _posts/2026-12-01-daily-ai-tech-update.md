---
layout: post
title: "Kubernetes Ray Cluster와 KEDA 기반 GPU 오토스케일링: 대규모 LLM 분산 학습 및 서빙을 위한 클라우드 네이티브 MLOps 실전 가이드"
date: 2026-12-01 09:00:00 +0900
categories: [AI, Infrastructure]
tags: [Kubernetes, Ray, KEDA, MLOps, GPU-Autoscaling]
---

AI 모델의 규모가 기하급수적으로 커지고 프로덕션 환경에서의 트래픽 변동성이 극심해짐에 따라, 인프라 엔지니어와 MLOps 엔지니어에게는 고성능 GPU 자원을 얼마나 탄력적이고 효율적으로 관리하느냐가 핵심 과제로 자리 잡았습니다. 정적(Static)으로 할당된 GPU 클러스터는 유휴 시간 동안 막대한 비용을 발생시키고, 반대로 트래픽 폭주 시 대응하지 못하면 서비스 장애로 이어집니다.

이번 포스트에서는 **Kubernetes** 기반 위에 **Ray Cluster**와 **KEDA(Kubernetes Event-driven Autoscaling)**를 결합하여, 대규모 LLM(Large Language Model)의 분산 학습과 추론 워크로드를 완벽하게 커버할 수 있는 **클라우드 네이티브 GPU 오토스케일링 아키텍처**를 구축하는 방법을 실전 코드와 함께 상세히 다룹니다.

---

### 1. 클라우드 네이티브 MLOps를 위한 아키텍처 설계: Ray와 KEDA의 시너지

기존의 쿠버네티스 기본 Horizontal Pod Autoscaler(HPA)는 CPU와 메모리 메트릭에 주로 의존하기 때문에, 복잡한 큐 기반 대기열이나 GPU 활용률(GPU Utilization), 메모리 파편화 등이 일어나는 AI 워크로드를 동적으로 제어하기에 한계가 명확합니다. 

이를 해결하기 위해 본 아키텍처는 두 가지 핵심 엔진을 결합합니다.

* **Ray Cluster (KubeRay 오퍼레이터 기반):** 분산 머신러닝 학습 및 대규모 추론 작업을 위한 표준 프레임워크입니다. Head 노드와 다수의 Worker 노드로 구성되며, 작업의 부하에 따라 Ray 자체의 오토스케일러를 통해 파이프라인 내부의 워커를 유연하게 조절합니다.
* **KEDA (Kubernetes Event-driven Autoscaling):** 외부 이벤트 소스(예: Prometheus 메트릭, Kafka 큐, Redis Stream 등)를 모니터링하여 쿠버네티스 디플로이먼트나 팟의 레플리카 수를 0(Scale-to-Zero)에서부터 수십 개까지 실시간으로 확장합니다.

이 둘을 결합하면, 추론 요청이 없을 때는 GPU 노드 리소스를 최소화(또는 0으로) 유지하다가, 대규모 요청이 들어오는 순간 KEDA가 메트릭 기반으로 KubeRay 워커 파드를 스케일아웃하고, Ray 내부에서 태스크를 분산 처리하여 초저지연 응답을 보장할 수 있습니다.

---

### 2. KubeRay Custom Resource 정의 및 배포

먼저, 쿠버네티스 클러스터에 KubeRay 오퍼레이터가 설치되어 있다고 가정하고, 분산 LLM 추론 및 처리를 위한 RayCluster 커스텀 리소스(CR)를 정의합니다. 이 설정은 GPU 리소스 요청과 함께 노드 장애 시 복원력을 갖추도록 설계되었습니다.

```yaml
apiVersion: ray.io/v1
kind: RayCluster
metadata:
  name: llm-ray-cluster
  namespace: mltops-prod
spec:
  rayVersion: '2.42.0'
  headGroupSpec:
    rayStartParams:
      dashboard-host: '0.0.0.0'
    template:
      spec:
        containers:
        - name: ray-head
          image: rayproject/ray:2.42.0-py310
          resources:
            limits:
              cpu: "8"
              memory: 16Gi
            requests:
              cpu: "4"
              memory: 8Gi
          ports:
          - containerPort: 6379
            name: gcs
          - containerPort: 8265
            name: dashboard
          - containerPort: 10001
            name: client
  workerGroupSpecs:
  - groupName: gpu-worker-group
    replicas: 1
    minReplicas: 0
    maxReplicas: 8
    rayStartParams: {}
    template:
      spec:
        tolerations:
        - key: "nvidia.com/gpu"
          operator: "Exists"
          effect: "NoSchedule"
        containers:
        - name: ray-worker
          image: rayproject/ray:2.42.0-py310-gpu
          lifecycle:
            preStop:
              exec:
                command: ["/bin/sh","-c","ray stop"]
          resources:
            limits:
              cpu: "16"
              memory: 64Gi
              nvidia.com/gpu: "1"
            requests:
              cpu: "8"
              memory: 32Gi
              nvidia.com/gpu: "1"
```

위 설정에서 `minReplicas: 0`과 `maxReplicas: 8`을 통해 트래픽이 없는 야간 시간대에는 GPU 노드를 완전히 회수하여 클라우드 비용을 절감할 수 있는 기반을 마련합니다.

---

### 3. KEDA ScaledObject를 활용한 Prometheus 기반 GPU 메트릭 연동 오토스케일링

KEDA가 Ray 워커 그룹의 부하를 감지할 수 있도록 Prometheus 메트릭 서버와 연동하는 `ScaledObject`를 구성합니다. 여기서는 Ray 큐에 쌓여 있는 대기 중인 태스크 수(Pending Tasks) 혹은 추론 요청 대기열의 길이를 메트릭으로 활용합니다.

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: ray-worker-autoscaler
  namespace: mltops-prod
spec:
  scaleTargetRef:
    apiVersion: ray.io/v1
    kind: RayCluster
    name: llm-ray-cluster
    # KubeRay 구조에 맞는 커스텀 스케일러 대상 지정
    envSourceContainerName: ray-head
  minReplicaCount: 0
  maxReplicaCount: 8
  cooldownPeriod: 300
  pollingInterval: 15
  advanced:
    horizontalPodAutoscalerConfig:
      behavior:
        scaleUp:
          stabilizationWindowSeconds: 0
          policies:
          - type: Percent
            value: 100
            periodSeconds: 15
        scaleDown:
          stabilizationWindowSeconds: 600
          policies:
          - type: Percent
            value: 10
            periodSeconds: 60
  triggers:
  - type: prometheus
    metadata:
      serverAddress: http://prometheus-k8s.monitoring.svc.cluster.local:9090
      metricName: ray_tasks_state
      # Prometheus 쿼리: Ray 클러스터 내 대기 중인 태스크 평균값 계산
      query: sum(ray_tasks_state{state="PENDING",ray_cluster_name="llm-ray-cluster"})
      threshold: '5'
```

이 KEDA 설정은 프로메테우스의 `ray_tasks_state` 메트릭을 15초 주기로 폴링하며, 대기 중인 태스크가 5개를 초과할 경우 즉각적으로 Ray Worker 파드와 underlying GPU 노드(클라우드 오토스케일러와 연동됨)를 확장합니다. 반대로 트래픽이 줄어들면 10분간의 안정화 윈도우(`stabilizationWindowSeconds`)를 거쳐 점진적으로 스케일다운을 수행합니다.

---

### 4. 실전 파이프라인 검증 및 모니터링 최적화

아키텍처가 구축되었다면 실제 부하 테스트를 통해 오토스케일링 파이프라인이 정상 동작하는지 검증해야 합니다. 아래는 Ray를 통해 비동기 추론 요청을 발생시키는 Python 테스트 스크립트 예시입니다.

```python
import time
import ray

# Ray 클러스터 헤드 노드 주소 연결
ray.init(address="ray://llm-ray-cluster-head-svc.mltops-prod.svc.cluster.local:10001")

@ray.remote(num_gpus=1)
def simulate_heavy_llm_inference(prompt: str) -> str:
    # 실제 프로덕션 환경에서는 vLLM 또는 TensorRT-LLM 추론 엔진 호출
    import time
    time.sleep(10)  # 무거운 추론 작업 시뮬레이션
    return f"Inference completed for: {prompt}"

if __name__ == "__main__":
    print("대규모 동시 추론 요청 발생 중...")
    
    # 0개인 워커 상태에서 한 번에 20개의 무거운 요청 투입 (스케일아웃 유도)
    futures = [
        simulate_heavy_llm_inference.remote(f"Prompt batch {i}") 
        for i in range(20)
    ]
    
    results = ray.get(futures)
    print(f"모든 작업 완료: {len(results)}건 처리됨")
```

#### 프로덕션 운영을 위한 핵심 팁:
1. **클라우드 Provider Node Autoscaler(Cluster Autoscaler / Karpenter)와의 정합성:** KEDA와 KubeRay가 파드를 생성하더라도 실제 퍼블릭 클라우드(AWS EKS, GCP GKE 등)의 GPU 노드가 프로비저닝되는 데 수십 초에서 수 분이 소요될 수 있습니다. 따라서 쿠버네티스의 `Tolerations`와 `NodeSelector`를 정교하게 설정하여 빠른 노드 조인(Join)을 유도해야 합니다.
2. **GPU 파편화 방지:** 작은 모델의 경우 하나의 GPU에 여러 인스턴스를 띄우는 NVIDIA MIG(Multi-Instance GPU) 기술이나 vLLM의 Tensor Parallelism 설정을 Ray 워커 리소스 요청에 정확히 반영해야 자원 낭비를 막을 수 있습니다.

---

### 결론

오늘 살펴본 **Kubernetes Ray Cluster + KEDA** 조합의 GPU 오토스케일링 아키텍처는 엔터프라이즈 환경에서 LLM 인프라 비용을 극적으로 절감하는 동시에 트래픽 폭주 상황에서도 안정적인 분산 처리를 보장하는 가장 강력한 모던 MLOps 솔루션입니다. 

정적 인프라의 한계를 뛰어넘어, 이제 이벤트 기반의 탄력적인 AI 클라우드 네이티브 아키텍처로 여러분의 프로덕션 환경을 업그레이드해 보시길 바랍니다.