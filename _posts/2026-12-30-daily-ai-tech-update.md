---
layout: post
title: "RLHF의 복잡성을 넘어선 단일 단계 정렬: ORPO를 활용한 고효율 LLM 미세 조정 및 인간 선호도 반영 전략"
date: 2026-12-30 09:00:00 +0900
categories: [AI, MachineLearning]
tags: [ORPO, Alignment, Fine-Tuning, LLM, HuggingFace, TRL]
---

최근 대규모 언어 모델(LLM) 개발의 핵심 트렌드는 모델의 파라미터 크기를 키우는 것에서 벗어나, 모델이 생성하는 답변의 질을 어떻게 인간의 선호도와 일치(Alignment)시킬 것인가로 이동하고 있습니다. 과거에는 이를 위해 RLHF(Reinforcement Learning from Human Feedback)와 PPO(Proximal Policy Optimization)라는 복잡한 파이프라인을 거쳐야 했습니다. 하지만 PPO는 보상 모델(Reward Model)과 참조 모델(Reference Model)을 별도로 유지해야 하며, 이 과정에서 발생하는 높은 메모리 점유율과 학습 불안정성이 고질적인 문제로 지적되어 왔습니다.

이후 등장한 DPO(Direct Preference Optimization)는 보상 모델 없이도 선호도를 학습할 수 있는 길을 열었지만, 여전히 SFT(Supervised Fine-Tuning) 단계를 별도로 거쳐야 하며 학습 중에 참조 모델을 메모리에 올려두어야 한다는 제약이 있었습니다. 오늘 포스트에서는 이러한 모든 번거로움을 해결하고, 단 한 번의 학습 과정으로 SFT와 선호도 정렬을 동시에 수행하는 **ORPO(Odds Ratio Preference Optimization)** 기법의 원리와 실전 구현 방법을 심도 있게 다뤄보겠습니다.

### 1. ORPO: 왜 참조 모델과 SFT 분리가 필요 없는가?

전형적인 LLM 정렬 파이프라인은 `SFT -> Reward Modeling -> PPO` 혹은 `SFT -> DPO`의 단계를 거칩니다. 여기서 SFT는 모델이 언어적 구조를 익히게 하고, 이후 정렬 단계는 긍정적인 답변과 부정적인 답변 사이의 확률 격차를 벌리는 역할을 합니다. 하지만 최근 연구에 따르면, SFT 과정에서도 모델은 이미 바람직하지 않은 답변(Rejected)에 대해 상당한 확률 값을 할당하게 되며, 이는 후속 정렬 과정의 효율을 떨어뜨립니다.

ORPO는 이 문제를 해결하기 위해 **오즈 비(Odds Ratio)**라는 통계적 개념을 손실 함수(Loss Function)에 직접 도입합니다. ORPO의 핵심 아이디어는 "선택된 답변(Chosen)의 생성 확률이 거부된 답변(Rejected)의 생성 확률보다 상대적으로 얼마나 더 높은가"를 직접적으로 최적화하는 것입니다. 이를 통해 별도의 참조 모델(Reference Model) 없이도 모델이 스스로 기준점을 잡고 정렬을 수행할 수 있게 됩니다. 결과적으로 메모리 사용량은 절반 가까이 줄어들면서도 성능은 DPO와 대등하거나 그 이상을 보여줍니다.

### 2. ORPO의 수학적 핵심: Odds Ratio Penalty

ORPO의 손실 함수는 크게 두 부분으로 구성됩니다. 첫 번째는 일반적인 SFT에서 사용되는 NLL(Negative Log-Likelihood) 손실이며, 두 번째는 ORPO만의 독창적인 **Relative Log Odds Ratio 추가 항**입니다.

$$L_{ORPO} = L_{SFT} + \lambda \cdot L_{OR}$$

여기서 $L_{OR}$은 모델이 선택된 답변(Chosen)을 생성할 확률의 오즈(Odds)와 거부된 답변(Rejected)을 생성할 확률의 오즈 사이의 비율을 최대화하도록 유도합니다. 만약 모델이 거부된 답변에 높은 확률을 부여하려고 하면, 이 페널티 항이 강력하게 작용하여 확률 분포를 억제합니다. 

이 방식의 가장 큰 장점은 모델이 단순히 정답을 맞히는 것을 넘어, '나쁜 답변'과 '좋은 답변' 사이의 경계선을 학습 초기부터 명확히 긋는다는 점입니다. 이는 특히 도메인 특화 모델을 구축할 때, 데이터셋 내의 미묘한 뉘앙스 차이를 학습시키는 데 매우 효과적입니다.

### 3. 실전 구현: Hugging Face TRL을 활용한 ORPO 파이프라인

이제 Hugging Face의 `trl` 라이브러리와 `ORPOTrainer`를 사용하여 실제 모델을 학습시키는 코드를 살펴보겠습니다. 예시에서는 메모리 효율성을 극대화하기 위해 QLoRA(Quantized LoRA)를 함께 적용합니다.

```python
import torch
from datasets import load_dataset
from transformers import AutoModelForCausalLM, AutoTokenizer, BitsAndBytesConfig
from trl import ORPOConfig, ORPOTrainer, setup_chat_format

# 1. 모델 및 토크나이저 로드 (4-bit 양자화 적용)
model_id = "meta-llama/Llama-3.1-8B"
bnb_config = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_quant_type="nf4",
    bnb_4bit_compute_dtype=torch.bfloat16,
)

model = AutoModelForCausalLM.from_pretrained(
    model_id, 
    quantization_config=bnb_config, 
    device_map="auto"
)
tokenizer = AutoTokenizer.from_pretrained(model_id)

# ORPO를 위한 채팅 포맷 설정 (기본 템플릿 적용)
model, tokenizer = setup_chat_format(model, tokenizer)

# 2. 데이터셋 준비 (선호도 데이터: chosen, rejected 컬럼 필요)
dataset = load_dataset("argilla/ultrafeedback-binarized-preferences-cleaned", split="train")

# 3. ORPO 설정
orpo_args = ORPOConfig(
    learning_rate=8e-6,
    lr_scheduler_type="linear",
    max_length=1024,
    max_prompt_length=512,
    beta=0.1,  # 오즈 비 페널티의 강도 조절 (중요 하이퍼파라미터)
    per_device_train_batch_size=2,
    gradient_accumulation_steps=4,
    optim="paged_adamw_8bit",
    num_train_epochs=1,
    logging_steps=10,
    output_dir="./llama-3-orpo-result",
)

# 4. 트레이너 초기화 및 학습 시작
trainer = ORPOTrainer(
    model=model,
    args=orpo_args,
    train_dataset=dataset,
    tokenizer=tokenizer,
)

# 참조 모델 없이 바로 학습 수행
trainer.train()

# 5. 결과 저장
trainer.save_model("./llama-3-orpo-final")
```

위 코드에서 주목할 점은 `ORPOTrainer`에 `ref_model` 인자가 없다는 것입니다. DPO에서는 기존 모델의 가중치를 복사한 참조 모델이 필수적이었지만, ORPO는 현재 학습 중인 모델의 로짓(Logits) 값만으로 오즈 비를 계산하므로 단일 GPU 환경에서도 훨씬 큰 모델을 정렬할 수 있는 여유를 제공합니다.

### 결론: 정렬(Alignment)의 대중화와 효율성

ORPO의 등장은 리소스가 제한된 엔지니어들에게 축복과도 같습니다. 기존에는 다단계 파이프라인을 관리하기 위해 복잡한 MLOps 인프라가 필요했지만, 이제는 단일 SFT 스크립트에 ORPO 손실 함수만 추가함으로써 고성능의 정렬된 모델을 얻을 수 있게 되었습니다.

특히 2026년 현재, 온디바이스(On-device) AI와 특수 목적 소형 언어 모델(sLLM)의 수요가 폭증하는 상황에서 ORPO는 최소한의 연산 자원으로 모델의 안전성과 답변 품질을 동시에 확보할 수 있는 최적의 솔루션입니다. 만약 여러분이 특정 도메인의 데이터셋을 가지고 모델을 미세 조정할 계획이라면, 이제 단순히 SFT만 진행하지 말고 ORPO를 도입해 보시기 바랍니다. 모델이 '무엇을 말해야 하는지'뿐만 아니라 '무엇을 피해야 하는지'를 동시에 배우게 될 때, 진정한 엔터프라이즈급 성능이 발휘될 것입니다.