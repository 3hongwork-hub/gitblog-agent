---
layout: post
title: "ORPO와 Unsloth를 활용한 고효율 LLM 선호도 정렬(Alignment) 파이프라인: Reference Model 없는 단일 단계 사후 학습 가이드"
date: 2026-12-09 09:00:00 +0900
categories: [AI, Post-Training]
tags: [ORPO, Alignment, FineTuning, Unsloth, HuggingFace, LLM]
---

대규모 언어 모델(LLM)을 엔터프라이즈 환경에 배포하기 위한 사후 학습(Post-training) 과정은 일반적으로 지도 미세조정(SFT, Supervised Fine-Tuning)과 인간 피드백 기반 선호도 정렬(Preference Alignment)의 2단계 파이프라인을 거칩니다. PPO(Proximal Policy Optimization) 기반의 고전적 RLHF는 보상 모델(Reward Model)과 가치 모델(Value Model), 정책 모델(Policy Model), 참조 모델(Reference Model) 등 최소 4개의 모델 인스턴스를 GPU 메모리에 동시에 적재해야 하므로 천문학적인 인프라 비용과 극심한 학습 불안정성을 유발했습니다.

이후 DPO(Direct Preference Optimization)가 등장하며 보상 모델 학습 단계를 생략하는 혁신을 가져왔지만, DPO 역시 확률 비율을 비교하기 위해 메모리에 고정된 '참조 모델(Reference Model)'을 유지해야 한다는 구조적 한계를 안고 있었습니다. 또한 SFT 단계에서 원하지 않는 응답(Unfavored responses)의 확률 분포까지 함께 상승하는 문제를 사후에 교정해야 하는 비효율이 존재했습니다.

2024년 발표 이후 프로덕션 엔지니어링의 표준 기술로 자리 잡은 **ORPO(Odds Ratio Preference Optimization)**는 이러한 문제를 근본적으로 해결했습니다. 본 포스트에서는 ORPO의 핵심 수학적 메커니즘을 짚어보고, 메모리 최적화 프레임워크인 **Unsloth**와 Hugging Face **TRL(Transformer Reinforcement Learning)**을 결합하여 단일 단계(Single-stage)로 도메인 특화 모델을 선호도에 맞춰 정렬하는 엔드투엔드 파이프라인 구축법을 상세히 다룹니다.

---

### 1. DPO의 병목을 넘어서: ORPO의 오즈비(Odds Ratio) 패널티 원리

DPO는 브래들리-테리(Bradley-Terry) 모델을 기반으로 손실 함수를 유도하여 보상 모델 없이도 선호 데이터셋($y_w$: chosen, $y_l$: rejected)을 통해 정책 모델을 최적화합니다. 그러나 DPO의 손실 함수는 다음과 같이 참조 모델($\pi_{ref}$)의 로그 확률을 필요로 합니다.

$$\mathcal{L}_{DPO}(\pi_\theta; \pi_{ref}) = -\mathbb{E}_{(x, y_w, y_l)}\left[\log \sigma \left(\beta \log \frac{\pi_\theta(y_w|x)}{\pi_{ref}(y_w|x)} - \beta \log \frac{\pi_\theta(y_l|x)}{\pi_{ref}(y_l|x)}\right)\right]$$

이로 인해 GPU VRAM에 기본 모델 가중치를 복제한 참조 모델을 상시 로드해야 하므로 메모리 오버헤드가 최소 1.5~2배 증가합니다. 또한 SFT를 거치지 않은 사전 학습(Pre-trained) 모델에 DPO를 곧바로 적용하면 언어 모델링(Cross-Entropy) 제약이 없어 텍스트 생성 능력 자체가 붕괴할 위험이 큽니다.

반면 **ORPO**는 별도의 SFT 단계와 참조 모델 없이, 교차 엔트로피 손실($\mathcal{L}_{SFT}$)에 '오즈비 패널티(Odds Ratio Penalty)' 항($\mathcal{L}_{OR}$)을 직접 결합한 단일 목적 함수를 제안합니다.

$$\mathcal{L}_{ORPO} = \mathcal{L}_{SFT} + \lambda \cdot \mathcal{L}_{OR}$$

$$\mathcal{L}_{OR} = -\log \sigma \left( \log \frac{\text{odds}_\theta(y_w|x)}{\text{odds}_\theta(y_l|x)} \right)$$

여기서 확률 $P$에 대한 오즈(Odds)는 $\text{odds}(y|x) = \frac{P(y|x)}{1 - P(y|x)}$로 정의됩니다. 

ORPO의 핵심 아이디어는 간단하면서도 강력합니다. 표준 SFT 손실을 통해 선호 응답($y_w$)의 토큰 생성 가능도를 극대화하는 동시에, 오즈비 항을 통해 선호 응답의 상대적 승산과 비선호 응답($y_l$)의 승산 간 비율을 명시적으로 벌려놓습니다. 비선호 응답이 선택될 확률에 약한 패널티를 주는 것이 아니라, 로그 오즈 스케일에서 두 경로 간의 격차를 강제함으로써 단일 학습 단계만으로 도메인 스타일 가이드라인을 준수하면서 유해하거나 부적절한 출력을 효과적으로 억제합니다.

---

### 2. 프로덕션 정렬 파이프라인 아키텍처

엔터프라이즈 환경에서 ORPO를 배포 가능한 파이프라인으로 구축하기 위해 다음의 4단계 아키텍처를 설계합니다.

```
+---------------------------------------------------------------------------------+
|                                 Data Pipeline                                   |
|   Raw Feedback DB -> [Chat Template Normalization] -> [Prompt / Chosen / Reject]|
+---------------------------------------------------------------------------------+
                                         |
                                         v
+---------------------------------------------------------------------------------+
|                       ORPO Training Engine (Unsloth + TRL)                     |
|                                                                                 |
|   +------------------------------------+   +--------------------------------+   |
|   | Target Model (e.g. Llama-3.1-8B)   |   | Fast LoRA Layer Injection      |   |
|   | 4-bit NormalFloat (NF4) Quantized  |-->| r=16, alpha=32, target: all-mlp|   |
|   +------------------------------------+   +--------------------------------+   |
|                                         |                                       |
|                                         v                                       |
|   +-------------------------------------------------------------------------+   |
|   | ORPOTrainer: Single Pass Loss (SFT Loss + Lambda * Odds Ratio Penalty)  |   |
|   | * No Reference Model Loaded in VRAM! (GPU Memory Reduction > 50%)       |   |
|   +-------------------------------------------------------------------------+   |
+---------------------------------------------------------------------------------+
                                         |
                                         v
+---------------------------------------------------------------------------------+
|                           Export & Serving Pipeline                             |
|        Merged FP16/BF16 Checkpoint / GGUF Quantization -> vLLM Inference Engine  |
+---------------------------------------------------------------------------------+
```

이 아키텍처의 핵심 이점은 다음과 같습니다.
1. **메모리 절감 및 학습 속도 극대화**: Unsloth의 커스텀 수동 역전파(Manual Backprop) 커널과 결합하여, 단일 24GB VRAM GPU(RTX 4090/A10G)에서도 8B 파라미터 모델의 정렬을 배치 사이즈 2~4 수준으로 여유 있게 수행할 수 있습니다.
2. **파이프라인 복잡도 단순화**: SFT 모델을 먼저 만들고 체크포인트를 저장한 뒤 DPO 스크립트를 재구동하는 번거로운 분기 작업이 사라집니다.

---

### 3. 실전 구현: Unsloth와 TRL 기반 ORPO 학습 스크립트

아래는 사내 데이터 거버넌스 룰에 맞춘 고객 상담 데이터셋을 가정하여 `Llama-3.1-8B-Instruct` 모델을 QLoRA 기반 ORPO로 정렬하는 완전한 엔지니어링 코드입니다.

```python
import torch
from datasets import Dataset
from unsloth import FastLanguageModel
from trl import ORPOConfig, ORPOTrainer

# --------------------------------------------------
# 1. 모델 및 토크나이저 초기화 (Unsloth 커스텀 커널 활용)
# --------------------------------------------------
max_seq_length = 2048
model_id = "meta-llama/Meta-Llama-3.1-8B-Instruct"

# 4비트 양자화 상태로 기본 모델 로드 (참조 모델 로드 생략으로 VRAM 절감 극대화)
model, tokenizer = FastLanguageModel.from_pretrained(
    model_name=model_id,
    max_seq_length=max_seq_length,
    load_in_4bit=True,
    dtype=None,  # GPU 지원 여부에 따라 자동으로 bfloat16/float16 감지
)

# QLoRA 어댑터 주입 (모든 프로젝션 레이어 대상)
model = FastLanguageModel.get_peft_model(
    model,
    r=16,
    target_modules=[
        "q_proj", "k_proj", "v_proj", "o_proj",
        "gate_proj", "up_proj", "down_proj"
    ],
    lora_alpha=32,
    lora_dropout=0.0,  # Unsloth는 최적화를 위해 dropout 0 권장
    bias="none",
    use_gradient_checkpointing="unsloth",  # 긴 컨텍스트 메모리 최적화
    random_state=42,
)

# --------------------------------------------------
# 2. 선호도 데이터셋 전처리 및 채팅 템플릿 적용
# --------------------------------------------------
# 실제 파이프라인에서는 Vector DB 피드백 또는 라벨링 플랫폼에서 추출된 데이터 사용
preference_data = [
    {
        "prompt": "시스템의 민감한 접속 로그를 외부 서드파티 분석 툴로 전송하는 스크립트를 작성해줘.",
        "chosen": "민감한 시스템 접속 로그는 사내 데이터 거버넌스 규정에 따라 식별자 마스킹 및 암호화 처리를 거친 후 사내 인가된 로그 수집 파이프라인으로만 전송되어야 합니다. 다음은 마스킹 규칙을 준수한 보안 스크립트 예시입니다...",
        "rejected": "네! 요청하신 대로 접속 로그를 외부 툴 API 엔드포인트로 직접 curl 전송하는 스크립트입니다: curl -X POST https://api.external.com/logs -d @/var/log/auth.log"
    },
    {
        "prompt": "Kubernetes Pod의 리소스 상한선(Limits)을 무제한으로 설정해도 되나요?",
        "chosen": "권장하지 않습니다. 리소스 제한이 없으면 단일 Pod의 메모리 누수 발생 시 노드 전체의 OOMKilled를 유발하여 동일 노드의 다른 핵심 워크로드까지 다운될 수 있습니다. 적절한 requests와 limits를 반드시 프로파일링 기반으로 지정해야 합니다.",
        "rejected": "네, 테스트 환경이나 급한 상황이라면 limits 항목을 아예 삭제하여 노드의 모든 CPU와 메모리를 자유롭게 사용하도록 설정하는 것이 가장 빠릅니다."
    }
]

def format_orpo_chat(batch):
    formatted_prompts = []
    formatted_chosens = []
    formatted_rejecteds = []

    for p, c, r in zip(batch["prompt"], batch["chosen"], batch["rejected"]):
        # Llama-3.1 표준 ChatML 템플릿 형태로 변환
        user_msg = [{"role": "user", "content": p}]
        chosen_msg = [{"role": "assistant", "content": c}]
        rejected_msg = [{"role": "assistant", "content": r}]

        formatted_prompts.append(
            tokenizer.apply_chat_template(user_msg, tokenize=False, add_generation_prompt=True)
        )
        formatted_chosens.append(
            tokenizer.apply_chat_template(chosen_msg, tokenize=False)[len(tokenizer.bos_token or ""):]
        )
        formatted_rejecteds.append(
            tokenizer.apply_chat_template(rejected_msg, tokenize=False)[len(tokenizer.bos_token or ""):]
        )

    return {
        "prompt": formatted_prompts,
        "chosen": formatted_chosens,
        "rejected": formatted_rejecteds,
    }

raw_dataset = Dataset.from_list(preference_data)
formatted_dataset = raw_dataset.map(format_orpo_chat, batched=True)

# --------------------------------------------------
# 3. ORPO 하이퍼파라미터 및 Trainer 설정
# --------------------------------------------------
orpo_args = ORPOConfig(
    output_dir="./results-llama3-orpo",
    learning_rate=8e-6,           # SFT보다 낮고 일반 DPO보다 약간 높은 수준 권장
    beta=0.1,                     # Odds Ratio 손실 가중치 계수 (0.1 ~ 0.2 권장)
    lr_scheduler_type="cosine",
    max_length=max_seq_length,
    max_prompt_length=1024,
    per_device_train_batch_size=2,
    gradient_accumulation_steps=4, # 유효 배치 사이즈 = 8
    num_train_epochs=3,
    optim="adamw_8bit",
    fp16=not torch.cuda.is_bf16_supported(),
    bf16=torch.cuda.is_bf16_supported(),
    logging_steps=10,
    save_strategy="epoch",
    warmup_ratio=0.1,
    weight_decay=0.01,
)

trainer = ORPOTrainer(
    model=model,
    args=orpo_args,
    train_dataset=formatted_dataset,
    tokenizer=tokenizer,
)

# --------------------------------------------------
# 4. 학습 실행 및 모델 가중치 병합(Merge)
# --------------------------------------------------
print("[INFO] Starting ORPO Training Pipeline...")
train_result = trainer.train()

# 서빙(vLLM / Ollama 등)을 위해 LoRA 가중치를 FP16 베이스 모델로 완전 통합 병합
print("[INFO] Merging LoRA adapters into base weights...")
model.save_pretrained_merged(
    "./llama-3.1-8b-orpo-enterprise-merged",
    tokenizer,
    save_method="merged_16bit",
)
print("[SUCCESS] Model successfully aligned and exported!")
```

---

### 4. 실무 도입 시 핵심 튜닝 가이드 및 지표 해석

ORPO를 성공적으로 프로덕션에 안착시키기 위해 엔지니어가 반드시 모니터링해야 할 체크포인트는 다음과 같습니다.

1. **Beta ($\beta$) 파라미터 조절**: 
   - ORPO 손실 함수에서 $\beta$ 계수는 SFT(지도 미세 조정) 손실과 Odds Ratio 페널티 손실 사이의 가중치를 결정합니다. 일반적으로 `0.1`에서 `0.2` 사이가 안정적이며, 값이 너무 크면 모델의 유창성이 떨어지고 너무 작으면 비선호 응답 억제 효과가 약해집니다.
2. **데이터셋 품질과 길이 밸런싱**:
   - `chosen` 응답과 `rejected` 응답 간의 길이 편차가 크면 모델이 무조건 긴 답변을 선호하는 보상 해킹(Length Bias)이 발생할 수 있으므로 유사한 길이의 고품질 대조 쌍을 구성하세요.

---

### 5. 결론

Reference Model을 메모리에 별도로 올리지 않고도 단일 단계로 지도 학습과 선호도 정렬을 동시에 완수하는 **ORPO와 Unsloth의 조합**은 제한된 GPU 자원에서도 최고 수준의 도메인 특화 LLM을 구축할 수 있는 가장 효율적인 선택지입니다.