# Module 2: Fine-tuning Strategies for Foundation Models (AIP-C01 Domain 1)

## Fine-tuning in AIP-C01 Context

**Exam Weight:** Domain 1 (31%) — "Foundation Model Integration, Data Management, and Compliance"

**Key Skills Tested:**
- Adapter techniques (LoRA, adapters)
- Parameter-efficient fine-tuning
- Data requirements and quality
- Cost vs performance trade-offs
- When to fine-tune vs use pre-trained models

---

## Why Fine-tune?

Foundation models like Claude or Llama are general-purpose. Fine-tuning adapts them to:

1. **Domain Specialization** — Legal documents, medical records, financial data
2. **Task-Specific Behavior** — Question answering vs summarization vs classification
3. **Style/Tone** — Customer service vs technical documentation
4. **Reduced Latency** — Smaller models faster than large foundation models
5. **Cost Reduction** — Use smaller models for simple tasks

**Example Scenario (Exam Question):**
> A company has legal documents they want to classify and summarize. Should they:
> A) Use Bedrock Claude with prompt engineering
> B) Fine-tune a smaller open-source model on SageMaker
> C) Train a custom model from scratch
>
> **Answer:** B - Fine-tuning adapts existing knowledge + saves cost vs A (high token usage) and C (inefficient)

---

## Parameter-Efficient Fine-tuning (PEFT)

### Full Fine-tuning vs PEFT

| Approach | Trainable Params | Memory | Time | Cost | Quality |
|----------|------------------|--------|------|------|---------|
| **Full Fine-tune** | 100% | Very High | Days | High | Best |
| **LoRA** | 0.1-1% | Medium | Hours | Medium | Near full-tune |
| **QLoRA** | 0.1-1% | Low | Hours | Low | Near full-tune |
| **Adapters** | 1-5% | Medium | Hours | Medium | Good |
| **Prefix Tuning** | 0.5-1% | Low | Hours | Low | Okay |
| **Prompt Engineering** | 0% | None | Minutes | None | Limited |

**Exam Insight:** AIP-C01 focuses on **LoRA and adapters** because they're production-ready, efficient, and AWS-supported.

### 1. LoRA (Low-Rank Adaptation)

**Concept:** Instead of updating all 13B parameters of a model, update only ~1M low-rank matrices.

```
Traditional: Weight update W' = W + ΔW  (huge)
LoRA:        W' = W + A × B^T           (tiny! A and B are small)
```

**SageMaker Example:**

```python
from sagemaker.huggingface import HuggingFace
import json

# Training script using LoRA
training_script = """
from transformers import AutoModelForCausalLM, AutoTokenizer
from peft import get_peft_model, LoraConfig, TaskType
import torch

model_id = "meta-llama/Llama-2-7b"
model = AutoModelForCausalLM.from_pretrained(
    model_id,
    torch_dtype=torch.float16,
    device_map="auto"
)
tokenizer = AutoTokenizer.from_pretrained(model_id)

# Define LoRA config
lora_config = LoraConfig(
    r=8,                    # Rank (8 is typical)
    lora_alpha=16,          # Scaling factor
    target_modules=["q_proj", "v_proj"],  # Which layers to adapt
    lora_dropout=0.05,
    bias="none",
    task_type=TaskType.CAUSAL_LM
)

# Apply LoRA
model = get_peft_model(model, lora_config)
print(f"Trainable params: {sum(p.numel() for p in model.parameters() if p.requires_grad) / 1e6}M")
# Output: ~1.5M trainable params out of 7B total!

# Fine-tune...
trainer = Trainer(...)
trainer.train()
"""

# Deploy training job
estimator = HuggingFace(
    entry_point='train.py',
    role='arn:aws:iam::ACCOUNT:role/SageMakerRole',
    instance_type='ml.g4dn.xlarge',  # Single GPU enough!
    instance_count=1,
    transformers_version='4.30',
    pytorch_version='2.0',
    py_version='py310',
    hyperparameters={
        'lora_r': 8,
        'lora_alpha': 16,
        'lora_dropout': 0.05,
        'lr_scheduler_type': 'cosine',
        'learning_rate': 2e-4,  # Slightly higher for LoRA
        'num_train_epochs': 3,
        'per_device_train_batch_size': 32,
        'gradient_accumulation_steps': 1,
    }
)

estimator.fit('s3://my-bucket/training-data')
```

**LoRA Advantages for Exam:**
- ✅ 90% less memory usage
- ✅ 3-4x faster training
- ✅ Can fine-tune on 1× GPU (cost-effective)
- ✅ Multiple LoRA adapters can share base model (deployment flexibility)
- ❌ Slightly lower quality than full fine-tune

**Exam Question Scenario:**
> A team wants to fine-tune Llama-2 for 10 different domains. Full fine-tuning would require $100k. Using LoRA:
> A) Still requires separate model copies ($100k)
> B) One base model + 10 lightweight LoRA adapters (~$10k)
> C) Impossible; requires full fine-tuning
>
> **Answer:** B - This is the power of LoRA in production

### 2. QLoRA (Quantized LoRA)

**Concept:** Combine LoRA with 4-bit quantization for extreme efficiency.

```python
from peft import LoraConfig, get_peft_model, prepare_model_for_kbit_training
from transformers import AutoModelForCausalLM, BitsAndBytesConfig
import torch

# Quantize to 4-bit
quantization_config = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_compute_dtype=torch.float16,
    bnb_4bit_use_double_quant=True,
    bnb_4bit_quant_type="nf4"
)

model = AutoModelForCausalLM.from_pretrained(
    "meta-llama/Llama-2-13b",
    quantization_config=quantization_config,
    device_map="auto"
)

# Apply LoRA on quantized model
model = prepare_model_for_kbit_training(model)

lora_config = LoraConfig(
    r=8,
    lora_alpha=16,
    target_modules=["q_proj", "v_proj"],
    lora_dropout=0.05,
    bias="none",
    task_type=TaskType.CAUSAL_LM
)

model = get_peft_model(model, lora_config)
```

**QLoRA Benefits:**
- Fine-tune 13B model on **single T4 GPU** (ml.g4dn.xlarge)
- 4× less memory than LoRA
- Only 5-10% quality degradation vs full fine-tune

**Exam Context:** When asked about cost-optimized fine-tuning for large models, QLoRA is the answer.

### 3. Adapter-based Fine-tuning

**Concept:** Insert small adapter modules between transformer layers.

```python
from adapter_hub import AutoAdapterModel

model = AutoAdapterModel.from_pretrained("bert-base-uncased")

# Add adapter
model.add_adapter("sentiment_adapter", AdapterType.text_task)

# Set up training
model.set_active_adapters(["sentiment_adapter"])
model.train_adapter(["sentiment_adapter"])

# Train with much fewer parameters
trainer = Trainer(model=model, ...)
```

**Adapter vs LoRA:**
- Adapters: Insert modules (1-5% params)
- LoRA: Modify weights (0.1-1% params)
- **For AIP-C01:** LoRA is more commonly tested, but know adapters exist

---

## Fine-tuning Workflow on SageMaker

### Step 1: Data Preparation

```python
# Requirements for fine-tuning data
required_format = {
    "examples": [
        {
            "input": "Classify this legal document:",
            "output": "Contract Agreement"
        },
        {
            "input": "Summarize: ...",
            "output": "Summary of..."
        }
    ]
}

# Minimum guidelines
quality_checklist = {
    "examples_per_category": 50,  # At least 50 examples per category
    "total_examples": 500,         # Minimum 500 examples
    "output_variation": True,      # Diverse outputs, not just copies
    "balanced_classes": True,      # No class imbalance >2:1
    "no_data_leakage": True       # Test set separate from training
}
```

### Step 2: Launch Training Job

```python
from sagemaker.estimator import Estimator
from sagemaker.tuner import HyperparameterTuner

# Base estimator
estimator = Estimator(
    image_uri='763104330519.dkr.ecr.us-east-1.amazonaws.com/huggingface-pytorch-tgi-inference:2.1.1-tgi0.9.3-gpu-py310-cu118',
    role='arn:aws:iam::ACCOUNT:role/SageMakerRole',
    instance_count=1,
    instance_type='ml.g4dn.xlarge',
    hyperparameters={
        'model_id': 'meta-llama/Llama-2-7b',
        'lora_rank': 8,
        'learning_rate': 2e-4,
        'num_epochs': 3,
        'batch_size': 32,
    }
)

# Hyperparameter tuning for optimal config
tuner = HyperparameterTuner(
    estimator=estimator,
    objective_metric_name='eval_loss',
    hyperparameter_ranges={
        'learning_rate': ContinuousParameter(1e-5, 1e-3),
        'lora_rank': IntegerParameter(4, 16),
        'batch_size': CategoricalParameter([16, 32, 64]),
    },
    max_parallel_jobs=3,
    max_jobs=9,
    metric_definitions=[
        {'Name': 'eval_loss', 'Regex': 'eval_loss: ([0-9\\.]+)'}
    ]
)

tuner.fit('s3://my-bucket/training-data', job_name='llama-tuning-job')
```

### Step 3: Evaluate and Deploy

```python
# Get best training job
best_job = tuner.best_training_job()

# Deploy to endpoint
predictor = estimator.deploy(
    initial_instance_count=1,
    instance_type='ml.g4dn.xlarge',
    endpoint_name='llama-fine-tuned-endpoint'
)

# Test inference
response = predictor.predict({
    'inputs': 'Classify this legal document: ...'
})
```

---

## Fine-tuning vs Full Training vs Prompt Engineering

### Decision Matrix (from AIP-C01 perspective)

```
Scenario 1: Need to classify customer support tickets
├─ Prompt Engineering: ✓ (Simple task, examples in prompt)
├─ Fine-tuning: ✓ (If accuracy critical + many examples)
└─ Full Training: ✗ (Overkill, no need)

Scenario 2: Domain-specific question answering (medical records)
├─ Prompt Engineering: ✓ (Starting point, low cost)
├─ Fine-tuning: ✓ (Better accuracy, moderate cost)
└─ Full Training: ✓ (Max accuracy, very high cost)

Scenario 3: Real-time sentiment analysis at scale
├─ Prompt Engineering: ✗ (Too slow, too expensive)
├─ Fine-tuning: ✓ (Good balance, use smaller model)
└─ Full Training: ✓ (Best performance, not necessary)
```

### Cost Breakdown Example

```
Task: Fine-tune Llama-2-7B on 1000 legal documents

Full Fine-tuning (8× GPUs, 2 days):
├─ Compute: 8 × ml.p3.2xlarge × 48 hours = $12,800
├─ Storage: $50
└─ Total: ~$13,000

LoRA Fine-tuning (1× GPU, 6 hours):
├─ Compute: ml.g4dn.xlarge × 6 hours = $18
├─ Storage: $50
└─ Total: ~$70

QLoRA Fine-tuning (1× GPU, 8 hours):
├─ Compute: ml.g4dn.xlarge × 8 hours = $24
├─ Storage: $50
└─ Total: ~$75

Prompt Engineering (no training):
├─ API calls: 1000 × $0.01 = $10
├─ Storage: $0
└─ Total: ~$10 (but much lower accuracy)
```

**Exam Insight:** When asked about cost-efficient fine-tuning, recommend LoRA/QLoRA on single GPU instances.

---

## Common Pitfalls (Exam Will Test These)

### 1. Insufficient Data

```python
# ❌ Bad: 50 examples
training_data = [{"input": "...", "output": "..."} for _ in range(50)]

# ✓ Good: 500+ examples with quality variation
training_data = [...]  # 500+ diverse examples
```

**Impact:** Model overfits, poor generalization. **Exam Answer:** "Need more data"

### 2. Data Leakage

```python
# ❌ Bad: Same data in train and test
train_data = dataset[0:800]
test_data = dataset[700:1000]  # Overlap!

# ✓ Good: Strict separation
train_data = dataset[0:800]
test_data = dataset[800:1000]  # No overlap
```

### 3. Not Freezing Base Model

```python
# ❌ Bad: Fine-tune all parameters (wasteful)
for param in model.parameters():
    param.requires_grad = True

# ✓ Good: Fine-tune only adapters
for param in model.parameters():
    param.requires_grad = False
for param in adapter.parameters():
    param.requires_grad = True
```

### 4. Wrong Learning Rate

```python
# ❌ Bad: Learning rate too high (model diverges)
optimizer = AdamW(model.parameters(), lr=1e-2)

# ✓ Good: Appropriate for LoRA
optimizer = AdamW(model.parameters(), lr=2e-4)
```

---

## Integration with SageMaker Pipeline

```python
from sagemaker.workflow.pipeline import Pipeline
from sagemaker.workflow.steps import TrainingStep, ProcessingStep
from sagemaker.workflow.parameters import ParameterString

# Parameters
model_id = ParameterString(name='ModelId', default_value='meta-llama/Llama-2-7b')
learning_rate = ParameterString(name='LearningRate', default_value='2e-4')

# Data validation step
validation_processor = ScriptProcessor(...)
validation_step = ProcessingStep(
    name='DataValidation',
    processor=validation_processor,
    code='validate_training_data.py'
)

# Fine-tuning step
training_step = TrainingStep(
    name='FinetuneLLM',
    estimator=estimator,
    job_arguments=['--model_id', model_id, '--lr', learning_rate]
)

# Create pipeline
pipeline = Pipeline(
    name='llm-finetuning-pipeline',
    parameters=[model_id, learning_rate],
    steps=[validation_step, training_step]
)

pipeline.upsert(role_arn='...')
pipeline.start()
```

---

## Exam Checklist: Fine-tuning

- [ ] Know the difference: Full fine-tuning vs LoRA vs QLoRA vs Adapters
- [ ] LoRA reduces trainable params from 100% to 0.1-1%
- [ ] QLoRA enables fine-tuning on single GPU
- [ ] Data requirements: 500+ examples minimum
- [ ] No data leakage between train/test
- [ ] LoRA suitable for production (multiple domain-specific adapters)
- [ ] Cost: LoRA ~100-1000× cheaper than full fine-tuning
- [ ] Know when to use fine-tuning vs prompt engineering
- [ ] SageMaker hyperparameter tuning for optimal config
- [ ] Integration with Model Registry for governance

---

## Practice Scenario

**Scenario:** A financial services company wants to deploy a custom model for risk assessment. They have:
- 10,000 historical cases (labeled)
- Need to process 1,000 requests/day
- Budget: $5,000/month
- Timeline: 2 weeks

**Question:** What's the optimal approach?

A) Full fine-tune on p3 cluster ($15,000+ cost)
B) Use Bedrock with prompt engineering ($10k+/month recurring)
C) QLoRA on g4dn.xlarge ($500 one-time + $2k/month inference)
D) Train a custom model from scratch (4+ weeks)

**Answer:** C
- One-time training cost: $500 (6 hours on g4dn)
- Monthly inference cost: ~$2,000 (1,000 req/day)
- Total within budget, meets deadline

---

## Next: Module 3 — Deployment & Optimization
