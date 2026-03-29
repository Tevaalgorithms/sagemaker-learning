# SageMaker Learning — Expert Curriculum for ML Engineering & GenAI

**Complete learning path covering SageMaker for machine learning engineering, fine-tuning, deployment, and AWS Certified AI Practitioner (AIP-C01) exam preparation.**

## 📚 Curriculum

This repository contains:

### **AIP-C01 Exam Prep: 5-Module Deep-Dive**
- **Module 01:** SageMaker Architecture, Services & Cost Models
- **Module 02:** Fine-tuning Strategies (LoRA, QLoRA, Adapters)
- **Module 03:** Deployment Patterns & Optimization
- **Module 04:** Security, Compliance & Governance
- **Module 05:** Practice Q&A & Real-World Scenarios

## 🎯 What You'll Learn

### Foundation Models & Fine-tuning
- LoRA (Low-Rank Adaptation): 0.1-1% trainable params, 100-1000× cost savings
- QLoRA: 4-bit quantization + LoRA for single GPU fine-tuning
- Parameter-efficient techniques for production ML
- When to fine-tune vs use prompt engineering

### Deployment & Scaling
- Real-time endpoints, batch transform, async inference patterns
- Canary deployments for safe rollout (5% → 100%)
- Multi-variant endpoints for A/B testing
- Auto-scaling and cost optimization

### ML Governance & Safety
- Model cards for explainability and compliance
- Bias monitoring (demographic parity, equal opportunity)
- Data drift detection and remediation
- HIPAA, PCI-DSS, Fair Lending compliance

### AWS Integration
- SageMaker + Bedrock hybrid deployments
- OpenSearch integration for RAG pipelines
- Lambda, API Gateway for real-world applications
- MLOps with SageMaker Pipelines

## 📖 Study Materials (3,000+ lines)

```
01-sagemaker-overview.md           (~700 lines)
├─ Why SageMaker for GenAI
├─ Core Services (Endpoints, Registry, Training, Monitor)
├─ Instance Types for Training vs Inference
├─ Cost Models & Optimization
└─ Deployment Architecture

02-finetuning-strategies.md        (~750 lines)
├─ Fine-tuning vs Full Training vs Prompt Engineering
├─ LoRA: Concepts, Implementation, Cost Analysis
├─ QLoRA: Extreme Efficiency on Single GPU
├─ Data Preparation & Quality Requirements
├─ SageMaker Training Jobs
└─ Common Pitfalls & Solutions

03-deployment-optimization.md      (~650 lines)
├─ Real-time Endpoints (low latency)
├─ Batch Transform (cost-effective)
├─ Async Inference (queue-based)
├─ Canary & Multi-variant Deployments
├─ Inference Optimization (quantization, batching, streaming)
├─ Auto-scaling Strategies
└─ Cost Optimization by Use Case

04-security-compliance-governance.md (~700 lines)
├─ Model Cards for Documentation
├─ Compliance Frameworks (HIPAA, PCI-DSS, Fair Lending, EU AI Act)
├─ Bias Monitoring & Fairness Evaluation
├─ Data Drift Detection
├─ VPC Isolation & Encryption
├─ IAM Least Privilege
└─ Governance Workflows

05-practice-qa.md                  (~450 lines)
├─ 20+ Practice Questions (Easy to Hard)
├─ Domain-by-Domain Breakdown
├─ 3 Comprehensive Scenarios
├─ Answer Key & Explanations
├─ Study Strategy & Timeline
└─ Exam Success Tips

README.md
└─ Curriculum Overview, Study Plan, Resources
```

## 🎓 Exam Preparation (AIP-C01)

**AWS Certified AI Practitioner (AIP-C01)**

| Metric | Value |
|--------|-------|
| Total Questions | 85 (75 scored + 10 unscored) |
| Time Limit | 180 minutes |
| Passing Score | 750/1000 |
| Study Time | 18-24 hours (4-6 weeks) |
| SageMaker Coverage | ~40% of exam (Domains 1, 2, 3, 4) |

### Exam Domains Covered

- **Domain 1 (31%):** Foundation Model Integration, Data Management, Compliance
- **Domain 2 (26%):** Implementation & Integration
- **Domain 3 (20%):** AI Safety, Security & Governance
- **Domain 4 (12%):** Operational Efficiency & Optimization
- **Domain 5 (11%):** Testing, Validation & Troubleshooting

## 🚀 Quick Start

### For Beginners (0 AWS/ML experience)
1. Read **Module 01** — Architecture & concepts (4 hours)
2. Study **Module 02** — LoRA for cost savings (4 hours)
3. Learn **Module 03** — Deployment patterns (4 hours)
4. Master **Module 04** — Governance & compliance (5 hours)
5. Practice **Module 05** — Q&A & scenarios (6 hours)

**Total:** 23 hours over 4-6 weeks

### For ML Engineers (experienced, new to SageMaker)
1. Skim **Module 01** (2 hours)
2. Deep dive **Module 02** (4 hours)
3. Learn **Module 03** (3 hours)
4. Study **Module 04** (4 hours)
5. Practice **Module 05** (4 hours)

**Total:** 17 hours over 3-4 weeks

## 💡 Key Concepts

### LoRA: Cost-Effective Fine-tuning
```
Full fine-tune: 7B model × 4 bytes = 28GB, 2 days, $15k
LoRA:           7B model + 1.5M adapters, 6 hours, $70
Cost savings:   99% reduction! 🎉
```

### Canary Deployment: Safe Rollout
```
Week 1: Send 5% traffic to new version (v2)
Week 2: Increase to 25% if metrics good
Week 3: Increase to 50%
Week 4: Full migration (100%)
Rollback: Instant (set weight to 0)
```

### Model Cards: Governance Gate
```
Before Deployment
├─ Data scientist creates card (bias, fairness, risks)
├─ Compliance reviews (passes regulation check)
├─ Ethics team reviews (identifies harms)
├─ Legal approves (meets regulatory requirements)
└─ Only then → Deploy to production
```

## 📊 Exam Success Metrics

Pass the AIP-C01 exam when:
- ✅ Module 05 questions: **80%+ correct**
- ✅ Full practice exam: **750+ score**
- ✅ All scenarios: **Can analyze in <5 minutes**
- ✅ Weak domain: **Improved to 75%+ correct**
- ✅ Confidence: **Feel prepared & ready**

## 🛠️ Tech Stack

- **Language:** Python 3.8+
- **ML Framework:** Transformers (Hugging Face), PEFT, PyTorch
- **AWS Services:** SageMaker, Bedrock, Lambda, S3, CloudWatch
- **Monitoring:** Model Monitor, CloudWatch, SageMaker Clarify
- **Infrastructure:** VPC, KMS, IAM

## 📚 Resources

### Official Documentation
- [AWS SageMaker](https://docs.aws.amazon.com/sagemaker/)
- [AIP-C01 Exam Guide](https://docs.aws.amazon.com/aws-certification/latest/examguides/ai-professional-01.html)
- [ML Lens](https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/)

### Research Papers
- [LoRA: Low-Rank Adaptation](https://arxiv.org/abs/2106.09685)
- [Model Cards for Model Reporting](https://arxiv.org/abs/1810.03993)
- [SHAP: Explainability](https://arxiv.org/abs/1705.07874)

### Tools & Libraries
- [PEFT](https://github.com/huggingface/peft) — Parameter-efficient fine-tuning
- [SHAP](https://shap.readthedocs.io/) — Model explainability
- [Transformers](https://huggingface.co/docs/transformers/) — Hugging Face

## 📈 Learning Path Comparison

| Path | Topics | Duration | Best For |
|------|--------|----------|----------|
| **This Repo** | SageMaker + AIP-C01 Prep | 18-24 hrs | Exam prep, production ML |
| [amazon-bedrock-learning](https://github.com/Tevaalgorithms/amazon-bedrock-learning) | Foundation models, agents | 12-16 hrs | GenAI applications |
| [opensearch-learning](https://github.com/Tevaalgorithms/opensearch-learning) | Vector search, RAG | 15-20 hrs | Search & retrieval |
| [claude-code-learning](https://github.com/Tevaalgorithms/claude-code-learning) | Claude API, agents | 10-14 hrs | AI engineering |

## ✨ Highlights

- ✅ **3,000+ lines** of comprehensive study material
- ✅ **5 complete modules** covering all exam domains
- ✅ **20+ practice questions** with detailed explanations
- ✅ **3 real-world scenarios** (healthcare, scaling, compliance)
- ✅ **Code examples** for every concept
- ✅ **Cost analysis** for all deployment patterns
- ✅ **Time management** strategies for exam success

## 🎯 Next Steps

1. Start with [01-sagemaker-overview.md](./01-sagemaker-overview.md)
2. Progress through modules 1-5
3. Practice Q&A in Module 05
4. Take full practice exams
5. Pass AWS AIP-C01! 🚀

## 📝 Updates & Contributions

This is a living document. If you find improvements or want to contribute:
- Found an error? Update the file
- Want to add a scenario? Create a pull request
- Have exam tips? Share them!

---

**Last Updated:** March 2026
**Exam Version:** AWS AIP-C01 (Generative AI Developer Professional)
**Status:** Complete & Ready for Study ✅

## 📞 Connect

- **Portfolio:** [tevaalgorithms.com](https://tevaalgorithms.com)
- **GitHub:** [@Tevaalgorithms](https://github.com/Tevaalgorithms)
- **Medium:** [@teva15](https://medium.com/@teva15)

---

**Good luck on your SageMaker journey! 🚀**
