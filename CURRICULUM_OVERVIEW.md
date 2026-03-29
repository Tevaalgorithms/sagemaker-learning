# SageMaker Deep-Dive for AWS AIP-C01 (GenAI Professional) Exam

**Complete study guide covering SageMaker's role across all 5 AIP-C01 domains with code examples, real-world scenarios, and practice questions.**

## 📚 Curriculum Overview

| Module | Focus | AIP-C01 Domain | Study Time |
|--------|-------|----------------|-----------|
| **01** | Architecture, Services, Core Concepts | 1, 2, 4 | 3-4 hours |
| **02** | Fine-tuning Strategies (LoRA, QLoRA, Adapters) | 1 | 3-4 hours |
| **03** | Deployment Patterns & Optimization | 2, 4 | 3-4 hours |
| **04** | Security, Compliance, Governance | 3 | 4-5 hours |
| **05** | Practice Q&A & Exam Scenarios | All | 5-6 hours |

**Total Study Time:** 18-24 hours (spread over 4-6 weeks)

---

## 🎯 Module Breakdown

### Module 01: SageMaker Overview & Foundation (3-4 hours)

**What you'll learn:**
- Why SageMaker is essential for GenAI applications
- How SageMaker compares to Bedrock (when to use each)
- Core services: Endpoints, Model Registry, Training, Data Wrangler, Model Monitor
- Instance types for training vs inference
- Cost models and optimization basics

**Key Concepts:**
- Endpoints: Real-time inference, multi-variant deployments, auto-scaling
- Model Registry: Versioning, approval gates, compliance
- Feature Engineering: Data validation with Data Wrangler
- Monitoring: Drift detection, model performance tracking

**Hands-On:**
- Deploy a simple endpoint
- Create a multi-variant configuration
- Register a model in Model Registry

**Exam Focus:**
- Understand SageMaker's role in Domain 1 (Foundation Model Integration)
- Know when to use endpoints vs batch vs serverless
- Cost optimization strategies

---

### Module 02: Fine-tuning Strategies (3-4 hours)

**What you'll learn:**
- Full fine-tuning vs parameter-efficient techniques
- **LoRA:** Low-rank adaptation (0.1-1% trainable params)
- **QLoRA:** 4-bit quantization + LoRA (extreme efficiency)
- Adapter-based fine-tuning
- Data requirements and quality considerations
- Cost comparison: $13k full fine-tune vs $70 QLoRA

**Key Concepts:**
- LoRA reduces 7B model to 1.5M trainable params
- QLoRA enables fine-tuning on single T4 GPU
- Domain-specific adapters can share base model
- Data validation: 500+ examples, no leakage, balanced classes

**Hands-On:**
- Fine-tune Llama-2-7B using QLoRA
- Compare performance vs full fine-tune
- Deploy multiple LoRA adapters

**Exam Focus:**
- CRITICAL: AIP-C01 emphasizes parameter-efficient fine-tuning
- Know LoRA reduces cost 100-1000×
- Understand when fine-tuning beats prompt engineering
- Data preparation and validation

---

### Module 03: Deployment & Optimization (3-4 hours)

**What you'll learn:**
- **Real-time endpoints:** Always-on, low-latency, high cost
- **Batch Transform:** Offline processing, cost-effective
- **Async Inference:** Queue-based, variable latency
- **Canary deployments:** Safe rollout strategy (5% → 100%)
- **Multi-variant endpoints:** A/B testing, traffic splitting
- **Inference optimization:** Quantization, batching, streaming
- **Auto-scaling:** Metrics-based scaling (invocations/instance)

**Key Concepts:**
- Deployment pattern selection based on SLA and budget
- Canary rollout with automated monitoring
- Instance right-sizing (g4dn vs p3 vs m5)
- Cost vs latency trade-offs

**Hands-On:**
- Deploy endpoint with canary (95% stable, 5% new)
- Configure auto-scaling policy
- Monitor metrics and automate rollback

**Exam Focus:**
- Choose deployment based on use case
- Know SLA requirements drive pattern choice
- Cost optimization through instance selection
- Understand canary deployment safety

---

### Module 04: Security, Compliance & Governance (4-5 hours)

**What you'll learn:**
- **Model Cards:** Documentation for explainability and compliance
- **Compliance Frameworks:** HIPAA, PCI-DSS, Fair Lending, EU AI Act
- **Bias Monitoring:** Demographic parity, equal opportunity
- **VPC Isolation:** Network isolation for high-security workloads
- **Encryption:** At-rest (KMS) and in-transit (TLS)
- **Approval Workflows:** Governance gates before deployment
- **Data Drift & Bias Detection:** Automated monitoring with alerts

**Key Concepts:**
- Model card is governance gate, created before approval
- Bias evaluation required for high-risk applications
- SHAP/LIME for explainability
- Least-privilege IAM policies
- Continuous monitoring for safety

**Hands-On:**
- Create a model card (bias results, limitations, risk assessment)
- Set up Model Monitor with bias detection
- Configure CloudWatch alarms for data drift
- Implement approval workflow

**Exam Focus:**
- Domain 3 is heavily tested (20% of exam)
- Model cards required for compliance
- Bias monitoring for fair lending, healthcare applications
- Explainability (SHAP, LIME) for regulatory requirements

---

### Module 05: Practice Q&A & Scenarios (5-6 hours)

**What you'll learn:**
- 20+ practice questions across all 5 domains
- 3 comprehensive scenarios (healthcare, scaling, compliance)
- Quick reference answer key
- Study strategy and timeline
- Exam readiness checklist

**Question Types:**
- Single-choice (with detailed explanations)
- Real-world scenario analysis
- Cost/performance trade-off decisions
- Compliance and governance decisions

**Scenarios:**
1. **Healthcare Startup:** End-to-end workflow from fine-tuning to HIPAA-compliant deployment
2. **Production Scaling:** Managing 100 → 10,000 requests/day
3. **Compliance Remediation:** Fixing audit findings (bias, explainability, governance)

**Hands-On:**
- Work through all scenarios
- Build confidence on time constraints
- Review weak areas

**Exam Focus:**
- Practice exam questions (750/1000 = passing score)
- Time management (85 questions, 180 minutes ≈ 2 min/question)
- Domain balance (31%, 26%, 20%, 12%, 11%)

---

## 📖 How to Use This Guide

### For Fresh Learners (0 AWS/ML experience)

**Week 1-2:** Module 01 (focus on concepts, not all code)
- Read each section slowly
- Don't worry about running code yet
- Focus on understanding "why" not "how"

**Week 3-4:** Module 02 + Hands-on
- Start with LoRA concept
- Run a simple fine-tuning job
- Compare cost vs full fine-tune

**Week 5-6:** Module 03 + Module 04
- Deploy endpoint with monitoring
- Create model card
- Set up bias detection

**Week 7-8:** Module 05 + Practice
- Work through scenarios
- Take practice exams
- Review weak domains

### For Experienced ML Engineers (know AWS, new to GenAI)

**Week 1:** Skim Module 01 (focus on SageMaker-specific)
**Week 2-3:** Module 02 (deep dive into LoRA/QLoRA)
**Week 3-4:** Module 03 + labs
**Week 4-5:** Module 04 (compliance focus)
**Week 5-6:** Module 05 + practice exams

### For AWS Practitioners (know AWS, new to ML)

**Week 1:** Module 01 (architecture focus)
**Week 2:** Module 02 (fine-tuning overview)
**Week 3:** Module 03 (deployment patterns you know)
**Week 4:** Module 04 (governance you understand)
**Week 5:** Module 05 + exam prep

---

## 🔑 Key Exam Insights

### Domain 1 (31%): Foundation Models & Integration
- **LoRA is the answer** — cost-effective, AIP-C01 emphasizes it
- Fine-tuning data: 500+ examples minimum
- Model Registry for governance gates
- When to fine-tune vs prompt engineer

### Domain 2 (26%): Implementation & Integration
- **Canary deployments are standard** — never 100% traffic on v1
- Endpoint pattern choice: real-time vs batch vs async
- Multi-variant for A/B testing and safe rollout
- VPC isolation + encryption

### Domain 3 (20%): AI Safety, Governance & Compliance
- **Model cards are governance gates** — compliance review before deploy
- Bias monitoring required (demographic parity, equal opportunity)
- Explainability (SHAP/LIME) for high-risk applications
- Continuous monitoring for drift + bias

### Domain 4 (12%): Operational Efficiency
- Right-sizing instances (g4dn vs p3 vs m5)
- Auto-scaling based on SageMakerVariantInvocationsPerInstance
- Spot instances for training (with checkpointing)
- Cost optimization

### Domain 5 (11%): Testing & Troubleshooting
- Data drift is root cause of production failures
- SHAP for understanding model errors
- Statistical significance in A/B tests
- Monitoring itself can cause performance degradation

---

## 💻 Hands-On Prerequisites

**Required:**
- AWS Account (free tier covers many labs)
- Python 3.8+
- AWS CLI configured
- Basic SageMaker knowledge

**Recommended Tools:**
- SageMaker Studio (notebook environment)
- AWS CLI
- boto3 (AWS SDK for Python)
- Transformers library (Hugging Face)
- PEFT library (for LoRA)

---

## 🎓 Study Timeline

**Ideal Timeline: 4-6 weeks**

| Week | Module(s) | Focus | Deliverable |
|------|-----------|-------|-------------|
| 1 | 01 | Concepts, architecture | Understand SageMaker role |
| 2 | 02 | Fine-tuning | Run QLoRA training job |
| 3 | 03 | Deployment | Deploy with canary |
| 4 | 04 | Compliance | Create model card + monitoring |
| 5 | 05 | Practice | Score 80%+ on questions |
| 6 | Review | Weak domains | Score 750+ on full exam |

---

## 📊 Practice Exam Format

**AIP-C01 Exam Structure:**
- **Total Questions:** 85 (75 scored, 10 unscored)
- **Time Limit:** 180 minutes (2 min/question average)
- **Passing Score:** 750/1000
- **Domains:**
  - Domain 1: 31% (23 questions)
  - Domain 2: 26% (20 questions)
  - Domain 3: 20% (15 questions)
  - Domain 4: 12% (9 questions)
  - Domain 5: 11% (8 questions)

**Ready when:**
- Module 05 questions: 80%+ correct
- Full practice exam: 750+ score
- Scenarios: Can analyze and answer in <5 min

---

## 🚀 Quick Reference: SageMaker Services

```
├─ Endpoints (Real-time inference)
│  ├─ Single-variant
│  ├─ Multi-variant (A/B testing)
│  └─ Auto-scaling
├─ Model Registry (Versioning & governance)
│  ├─ Model packages
│  ├─ Approval workflows
│  └─ Lineage tracking
├─ Training (Fine-tuning & full training)
│  ├─ Built-in algorithms
│  ├─ Custom training scripts
│  └─ Hyperparameter tuning
├─ Batch Transform (Offline processing)
├─ Async Inference (Queue-based)
├─ Model Monitor (Drift & bias detection)
├─ Data Wrangler (Data preparation)
├─ Feature Store (Feature management)
└─ Pipelines (ML workflow orchestration)
```

---

## 📚 Additional Resources

### Official AWS
- [AWS SageMaker Documentation](https://docs.aws.amazon.com/sagemaker/)
- [AIP-C01 Exam Guide](https://docs.aws.amazon.com/aws-certification/latest/examguides/ai-professional-01.html)
- [AWS ML Lens](https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/)

### Research & Theory
- [Model Cards for Model Reporting](https://arxiv.org/abs/1810.03993)
- [SHAP: Explainability](https://shap.readthedocs.io/)
- [LoRA: Low-Rank Adaptation](https://arxiv.org/abs/2106.09685)

### Practical Guides
- [Hugging Face Fine-tuning Guide](https://huggingface.co/docs/peft/)
- [PEFT Library Documentation](https://github.com/huggingface/peft)
- [SageMaker Examples](https://github.com/aws/amazon-sagemaker-examples)

---

## ✅ Exam Readiness Checklist

Before exam day, confirm:

- [ ] Module 01: Understand all SageMaker services
- [ ] Module 02: Can explain LoRA benefits + cost savings
- [ ] Module 03: Know deployment patterns by use case
- [ ] Module 04: Can create model card + bias monitoring
- [ ] Module 05: Scored 80%+ on all question types
- [ ] Scenarios: Can analyze in <5 minutes each
- [ ] Practice exams: Scored 750+ on 3 full tests
- [ ] Weak domains: Identified and retrained
- [ ] Time management: Can answer 85 Q in 180 min
- [ ] Confidence: Ready to pass (feel prepared)

---

## 🎯 Success Rate by Domain

After completing this guide, you should achieve:

| Domain | Study Effort | Expected Score |
|--------|--------------|-----------------|
| 1 (31%) | 4-5 hours | 85-90% |
| 2 (26%) | 3-4 hours | 80-85% |
| 3 (20%) | 5-6 hours | 85-90% |
| 4 (12%) | 2-3 hours | 80-85% |
| 5 (11%) | 2-3 hours | 80-85% |
| **Overall** | **18-24 hours** | **750+ (passing)** |

---

## 📝 How to Submit Feedback

Found an error or unclear section? Please update this guide or create an issue. This is a living document for your exam success.

---

**Good luck on AIP-C01! 🚀**

You've got this. Focus on understanding "why" not "what," practice real scenarios, and you'll pass.
