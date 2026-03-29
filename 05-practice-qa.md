# Module 5: Practice Q&A & Exam Scenarios (AIP-C01 Domain Review)

## Quick Reference: SageMaker for AIP-C01

| Service | Domain | Key Feature | Exam Focus |
|---------|--------|-------------|-----------|
| **Endpoints** | 2 | Real-time inference | Multi-variant, canary, auto-scaling |
| **Model Registry** | 1 | Versioning & governance | Approval workflows, lineage tracking |
| **Fine-tuning (LoRA)** | 1 | Parameter-efficient tuning | 90% cost reduction, 1M params |
| **Data Wrangler** | 1 | Data preparation | Quality validation, bias detection |
| **Model Monitor** | 3 | Drift & bias detection | Scheduled monitoring, alerting |
| **Model Cards** | 3 | Documentation & compliance | Explainability, risk assessment |

---

## Practice Questions (Domain-by-Domain)

### DOMAIN 1: Foundation Model Integration, Data Management, Compliance (31%)

#### Q1.1: Model Deployment Choice
**Difficulty:** Easy

You're deploying a foundation model fine-tuned for customer support. You need to version models and enforce approval before deployment. Which SageMaker service should you use?

A) SageMaker Endpoints
B) SageMaker Model Registry
C) SageMaker Training
D) SageMaker Autopilot

**Answer:** B (Model Registry)

**Explanation:**
- Model Registry provides versioning, approval workflows, and governance gates
- Endpoints are for inference, not versioning
- Training is for model creation, not governance
- Autopilot is for automated ML

**Related Concept:** Approval workflows are critical for compliance in Domain 1

---

#### Q1.2: Fine-tuning Cost Optimization
**Difficulty:** Medium

Your company wants to fine-tune Llama-2-70B for 5 different domains. Budget is tight. What's the optimal approach?

A) Full fine-tune on p4d.24xlarge for each domain ($150k total)
B) QLoRA on g4dn.xlarge for each domain, sharing base model ($500 total)
C) Use Bedrock only, no fine-tuning ($10k/month recurring)
D) Train 5 separate models from scratch

**Answer:** B (QLoRA on g4dn)

**Explanation:**
- QLoRA: 70B model compressed to 4-bit, fine-tune on single GPU
- Cost: ~$100 per domain × 5 = ~$500 total
- Each domain gets its own lightweight LoRA adapter
- Base model shared across all adapters
- vs Full fine-tune: 300× cheaper

**Key Exam Insight:** AIP-C01 emphasizes parameter-efficient fine-tuning as production standard

---

#### Q1.3: Data Quality for Fine-tuning
**Difficulty:** Medium

You have 300 examples for fine-tuning a classification model. What's the risk?

A) Not enough examples (minimum 500 recommended)
B) Too many examples, will overfit
C) Irrelevant to model quality
D) Depends on the domain

**Answer:** A (Not enough examples)

**Explanation:**
- Best practice: 500+ examples for robust fine-tuning
- 300 examples → high risk of overfitting
- Rule of thumb: At least 50 examples per class
- More data → better generalization, less bias

---

#### Q1.4: Model Card & Compliance
**Difficulty:** Medium

Which of the following should NOT be in a model card according to AIP-C01?

A) Intended use cases and limitations
B) Bias evaluation results by demographic
C) Raw training data (all 10,000 documents)
D) Risk assessment and mitigation strategies

**Answer:** C (Raw training data)

**Explanation:**
- Model card documents metadata, not raw data
- Includes: Purpose, limitations, bias evaluation, intended use
- Raw training data → privacy/compliance risk
- Reference training data via S3 URI instead

**Compliance Insight:** Model cards are governance documents, not data dumps

---

### DOMAIN 2: Implementation & Integration (26%)

#### Q2.1: Endpoint Pattern Selection
**Difficulty:** Easy

A news organization wants to generate summaries for 1 million articles overnight. Latency doesn't matter; cost is critical. Which deployment pattern?

A) Real-time endpoints
B) Batch Transform
C) Async Inference
D) Lambda + Bedrock

**Answer:** B (Batch Transform)

**Explanation:**
- Batch Transform: Process entire dataset, shutdown when done
- Cost: Only pay for compute duration (~1 hour)
- Real-time endpoints: Always running, 24 hours × cost
- Async: Better than real-time but not as cost-effective as batch

**Exam Pattern:** "Process large volume overnight" → Batch Transform

---

#### Q2.2: Multi-Variant Canary Deployment
**Difficulty:** Medium

You're deploying a new model version (v2) to production alongside stable version (v1). What's the safest approach?

A) Deploy v2 with 100% traffic immediately
B) Deploy v2 with 5% traffic, monitor metrics, gradually shift
C) A/B test: 50% v1, 50% v2
D) Fully test offline before any production traffic

**Answer:** B (Canary deployment)

**Explanation:**
- Canary: Gradual rollout with monitoring (5% → 25% → 50% → 100%)
- Immediately detect issues with small blast radius
- Safe rollback if metrics degrade
- A/B test (C) wastes traffic on bad version if it fails

**Production Reality:** All AIP-C01 scenarios involve human safety; canary is standard

---

#### Q2.3: Async Inference SLA
**Difficulty:** Easy

Your application uses Async Inference. What SLA should you expect?

A) <100ms latency (real-time SLA)
B) <30 seconds (quasi-real-time)
C) 5-30 minutes (batch-like SLA)
D) Hours

**Answer:** C (5-30 minutes)

**Explanation:**
- Async: Requests queued, processed when capacity available
- SNS notifications when result ready
- Not suitable for interactive applications
- Good for batch + some real-time hybrid

---

#### Q2.4: VPC Isolation Requirements
**Difficulty:** Medium

You're deploying a model in healthcare. The VPC must allow NO outbound internet. What SageMaker setting enables this?

A) VpcConfig with Subnets only
B) EnableNetworkIsolation=True
C) VpcEndpoints for AWS services
D) Both B and C

**Answer:** D (Both B and C)

**Explanation:**
- EnableNetworkIsolation: Blocks all internet traffic
- VpcEndpoints: Allows AWS service calls (S3, CloudWatch) through VPC
- Together: Complete isolation from internet but AWS connectivity
- Critical for HIPAA, PCI-DSS compliance

---

### DOMAIN 3: AI Safety, Security & Governance (20%)

#### Q3.1: Model Card Governance Gate
**Difficulty:** Easy

At what point in the ML pipeline should model cards be created and reviewed?

A) After deployment to production
B) Before deployment approval (governance gate)
C) Optional, only for public models
D) After training, before inference testing

**Answer:** B (Before deployment)

**Explanation:**
- Model card review is governance gate
- Compliance and ethics teams review before approval
- Catches risks before production
- Prevents deployment of problematic models

**Governance Workflow:** Train → Create Card → Review → Approve → Deploy

---

#### Q3.2: Bias Detection Setup
**Difficulty:** Medium

You're deploying a loan approval model. Which protected attributes must you monitor for bias?

A) Only primary attribute (e.g., age)
B) Primary attribute + interactions (age × gender)
C) All possible correlates (location, zip code, etc.)
D) None; model is only using financial metrics

**Answer:** B (Primary attribute + interactions)

**Explanation:**
- Protected attributes by law: race, gender, age, disability, religion
- But: Protected attributes can interact (intersectionality)
- Location/zip code: Proxy for race → must monitor
- Fair Lending Act requires explicit monitoring of protected classes

**Real Scenario:** Redlining lawsuit example (zip code proxy for race)

---

#### Q3.3: Monitoring Frequency
**Difficulty:** Easy

You deployed a model for medical diagnosis. Data drift was detected. What should happen?

A) Ignore drift, model still works
B) Immediate investigation, potential retraining
C) Schedule retraining in 6 months
D) Delete the model

**Answer:** B (Immediate investigation)

**Explanation:**
- Data drift → model performance degrading
- Medical diagnosis: High-stakes, human safety
- Immediate response: Investigate root cause, consider rollback
- Quarterly monitoring for medical models too slow

**Domain Insight:** AIP-C01 emphasizes rapid response to safety issues

---

#### Q3.4: Explainability Requirement
**Difficulty:** Medium

A financial regulator requires "explainable AI" for your loan approval model. What should you provide?

A) Training data samples
B) SHAP feature importance scores + LIME local explanations
C) Model accuracy metrics
D) Source code

**Answer:** B (SHAP + LIME)

**Explanation:**
- SHAP: Global feature importance (what drives predictions overall)
- LIME: Local explanations (why specific loan was denied)
- Regulators need to understand decision rationale
- Accuracy (C) doesn't explain why decision was made

**Regulatory Requirement:** "Right to explanation" under GDPR and fair lending laws

---

### DOMAIN 4: Operational Efficiency & Optimization (12%)

#### Q4.1: Auto-scaling Metric
**Difficulty:** Easy

You want to auto-scale your endpoint to optimize cost while maintaining latency. Which metric should you track?

A) CPU Utilization (generic)
B) SageMakerVariantInvocationsPerInstance (SageMaker-specific)
C) Network throughput
D) Memory utilization

**Answer:** B (SageMakerVariantInvocationsPerInstance)

**Explanation:**
- SageMaker provides built-in metric: invocations per instance
- Directly related to throughput and latency
- Scales with actual traffic to your endpoint
- CPU (A) is generic and less predictive for LLMs

---

#### Q4.2: Cost vs Latency Trade-off
**Difficulty:** Medium

Compare these instance types for LLM inference:

| Instance | Cost/hour | Latency |
|----------|-----------|---------|
| ml.g4dn.xlarge | $0.53 | 250ms |
| ml.p3.2xlarge | $3.06 | 150ms |
| ml.m5.xlarge | $0.20 | 2500ms |

Your SLA is 500ms latency, budget $50/day. Which is best?

A) ml.g4dn.xlarge (both SLA and budget met)
B) ml.p3.2xlarge (fastest)
C) ml.m5.xlarge (cheapest)
D) Need more information

**Answer:** A (ml.g4dn.xlarge)

**Explanation:**
- ml.g4dn.xlarge: 250ms < 500ms SLA ✓
- Cost: $0.53 × 24 = $12.72/day < $50 budget ✓
- ml.p3.2xlarge: $73/day exceeds budget ✗
- ml.m5.xlarge: 2500ms exceeds latency SLA ✗

**Optimization Lesson:** Right-sizing considers both SLA and budget

---

#### Q4.3: Spot Instances for Fine-tuning
**Difficulty:** Medium

You're fine-tuning a model and expect 4-hour job. Should you use Spot instances?

A) No, Spot instances interrupt, would lose all progress
B) Yes, with checkpointing every 30 minutes (safe)
C) Yes, Spot is always safe for training
D) No, Spot not available for SageMaker Training

**Answer:** B (Yes, with checkpointing)

**Explanation:**
- Spot instances: 70% cheaper, but can be interrupted
- SageMaker Training supports automatic checkpointing
- If interrupted: Resume from last checkpoint
- 4-hour job with checkpoints: High probability of success
- Cost savings: 70% off → $10 instead of $33 for ml.p3.2xlarge

**Optimization Lesson:** Spot is safe for training if checkpoints enabled

---

### DOMAIN 5: Testing, Validation & Troubleshooting (11%)

#### Q5.1: Model Quality Evaluation
**Difficulty:** Easy

You deployed a model that looks good locally but underperforms in production. What's the most likely cause?

A) Server configuration is wrong
B) Data distribution changed (data drift)
C) Wrong hyperparameters
D) Bug in inference code

**Answer:** B (Data drift)

**Explanation:**
- Local test data ≠ production data distribution
- Model trained on specific data distribution
- Production data different: Model underperforms
- This is core concept of Model Monitor

**Real Scenario:** COVID-19 changed customer behavior; models trained pre-2020 failed

---

#### Q5.2: Latency Diagnosis
**Difficulty:** Medium

Your endpoint latency suddenly increased from 200ms to 3000ms. What should you check first?

A) GPU memory exhausted, need larger instance
B) Data capture enabled → slowing down inference
C) Model size increased → slower inference
D) Auto-scaling created scaling group, redistributing traffic

**Answer:** B (Data capture enabled)

**Explanation:**
- Data capture: Saves every input/output to S3
- S3 writes synchronous by default → blocks inference
- Solution: Enable asynchronous S3 writes or disable capture on prod
- 200ms → 3000ms suggests I/O blockage, not model change

**Troubleshooting Lesson:** Monitoring itself can cause performance degradation

---

#### Q5.3: A/B Testing Interpretation
**Difficulty:** Medium

You're A/B testing two model versions:
- v1: 1000 samples, 92% accuracy
- v2: 1000 samples, 94% accuracy

Is the difference statistically significant?

A) Yes, clearly v2 is better
B) No, could be random variation (need statistical test)
C) Depends on model complexity
D) Always significant with 1000 samples

**Answer:** B (Need statistical test)

**Explanation:**
- 92% vs 94%: Looks good, but difference is ~20 correct predictions
- With 1000 samples, standard error ≈ 1%
- Difference (2%) is within 2× standard error
- Need chi-square or binomial test to confirm significance
- Rule of thumb: 95% confidence requires ~2000+ samples for 2% difference

**Statistical Lesson:** Always validate significance; don't rely on visual difference

---

#### Q5.4: Model Debugging with SHAP
**Difficulty:** Medium

A model correctly predicts 95% of cases but 5% are high-impact errors. How would you debug?

A) Increase model capacity (more parameters)
B) Use SHAP to identify which features drive errors
C) Collect more data
D) Change the model completely

**Answer:** B (Use SHAP)

**Explanation:**
- SHAP: Identifies feature importance for each prediction
- For error cases: Which features led to wrong prediction?
- Example: Loan denial model flagged wrong feature (zip code = proxy for race)
- Solution: Remove problematic feature or retrain with better data

**Explainability Lesson:** SHAP helps understand and fix biased predictions

---

## Comprehensive Exam Scenarios

### Scenario A: Complete Workflow (Domain 1 + 2)

**Context:** A healthcare startup wants to deploy a model for early cancer detection. They have:
- 50,000 labeled medical images
- Team of 5 ML engineers
- Budget: $10k
- Timeline: 8 weeks
- Regulatory: HIPAA compliance required

**Questions:**

**A1.** What's the optimal fine-tuning approach?
- Choice: QLoRA on g4dn.xlarge (not full fine-tune)
- Reasoning: Cost-effective, fast, HIPAA-compatible

**A2.** What SageMaker service ensures governance?
- Choice: Model Registry with approval gates
- Reasoning: Compliance gate before deployment

**A3.** How should you test the model safely?
- Choice: Canary deployment (5% → 25% → 100%)
- Reasoning: High-stakes medical application, gradual rollout

**A4.** What infrastructure ensures HIPAA compliance?
- Choice: VPC isolation + encryption (KMS) + EnableNetworkIsolation
- Reasoning: No internet exposure, PHI encrypted

**A5.** What monitoring is required?
- Choice: Data drift (medical imaging changes) + Bias (demographic parity)
- Reasoning: Domain 3 compliance

**Total Cost Estimate:**
- Fine-tuning: $500 (QLoRA, 6 hours)
- Endpoint: $0.53/hour × 24 × 30 = $381/month
- Model Monitor: $100/month
- **Total: ~$1k/month (well within budget)**

---

### Scenario B: Production Scaling (Domain 4)

**Context:** Your model is scaling from 100 to 10,000 requests/day. Current setup:
- Single ml.g4dn.xlarge instance ($0.53/hour)
- No auto-scaling
- Latency: 250ms → 5000ms (unacceptable)

**Questions:**

**B1.** What's the root cause of latency increase?
- Answer: Single instance is bottleneck
- Solution: Enable auto-scaling

**B2.** Configure auto-scaling for 1000 req/day with 500ms SLA
```
Min instances: 2 (baseline capacity)
Max instances: 10 (peak capacity)
Target metric: 70% invocations per instance
Scaling cooldown: 60s (scale out), 300s (scale in)
```

**B3.** Estimate cost with auto-scaling
- Baseline: 2 instances × $0.53 × 24 = $25.44/day
- Peak: 5-6 instances average × $0.53 × 24 = $63.6/day
- **Daily cost: ~$35-40 (still efficient)**

**B4.** What monitoring alerts should you set?
- Latency > 500ms → page on-call
- Error rate > 2% → page on-call
- Data drift detected → investigation required
- Cost > $100/day → review scaling policy

---

### Scenario C: Compliance & Governance (Domain 3)

**Context:** Regulatory audit found issues with your loan approval model:
- No documented bias evaluation
- 15% performance gap between demographic groups
- No explainability for denied loans
- Model deployed without approval

**Questions:**

**C1.** Create model card addressing gaps
- Include: Bias evaluation results, demographic parity scores, intended use limitations
- Risk: "Model has 15% performance gap; not ready for high-stakes decisions"

**C2.** Implement fairness monitoring
```
Protected attributes: age, gender, race (from zip code)
Metrics: Demographic parity, equal opportunity
Threshold: Alert if parity < 0.9
Frequency: Daily
```

**C3.** Add explainability layer
- Use SHAP for global feature importance
- Use LIME for loan-specific explanations
- Provide loan applicants "right to explanation"

**C4.** Establish approval workflow
- Data scientist creates model
- Compliance team reviews (1 week)
- Ethics team reviews (1 week)
- Legal team approves (final gate)
- Only then: Deploy to production

**Timeline:** 4 weeks to remediate

---

## Quick Answer Key

| Question | Answer | Domain | Difficulty |
|----------|--------|--------|-----------|
| Q1.1 | B | 1 | Easy |
| Q1.2 | B | 1 | Medium |
| Q1.3 | A | 1 | Medium |
| Q1.4 | C | 1 | Medium |
| Q2.1 | B | 2 | Easy |
| Q2.2 | B | 2 | Medium |
| Q2.3 | C | 2 | Easy |
| Q2.4 | D | 2 | Medium |
| Q3.1 | B | 3 | Easy |
| Q3.2 | B | 3 | Medium |
| Q3.3 | B | 3 | Easy |
| Q3.4 | B | 3 | Medium |
| Q4.1 | B | 4 | Easy |
| Q4.2 | A | 4 | Medium |
| Q4.3 | B | 4 | Medium |
| Q5.1 | B | 5 | Easy |
| Q5.2 | B | 5 | Medium |
| Q5.3 | B | 5 | Medium |
| Q5.4 | B | 5 | Medium |

---

## Study Strategy for AIP-C01 (SageMaker Focus)

### Week 1-2: Foundations
- [ ] Read Module 01 (Overview & Architecture)
- [ ] Practice Q1.1 - Q1.4 (Domain 1 basics)
- [ ] Create a SageMaker endpoint with your own fine-tuned model

### Week 3-4: Fine-tuning & Deployment
- [ ] Read Module 02 (Fine-tuning strategies)
- [ ] Read Module 03 (Deployment & Optimization)
- [ ] Practice Q2.1 - Q2.4 and Q4.1 - Q4.3
- [ ] Hands-on: Deploy model with canary (5% → 100%)

### Week 5-6: Security & Compliance
- [ ] Read Module 04 (Security & Governance)
- [ ] Practice Q3.1 - Q3.4
- [ ] Create a model card for a practice model
- [ ] Set up Model Monitor with bias detection

### Week 7: Testing & Validation
- [ ] Read Module 05 (Practice QA)
- [ ] Practice Q5.1 - Q5.4
- [ ] Work through Scenario A, B, C
- [ ] Hands-on: Debug a failing model with SHAP

### Week 8: Full Practice Exams
- [ ] 3-4 practice exams (look for AWS official practice tests)
- [ ] Review weak areas
- [ ] Retake scenarios until confident

---

## Key Takeaways for Exam Success

1. **LoRA is the answer for fine-tuning** — It's cost-effective and AIP-C01 emphasizes it
2. **Canary deployments are standard** — Never deploy with 100% traffic on v1
3. **Model cards are governance gates** — Compliance review before deployment
4. **Monitoring is continuous** — Drift detection, bias checks, alerting
5. **Cost optimization matters** — Right-sizing instances, auto-scaling, Spot instances
6. **Least privilege security** — VPC isolation, encryption, IAM restrictions
7. **Domain 3 (Compliance) is heavily tested** — Know bias metrics, explainability, governance
8. **Real-world scenarios dominate** — Not just "what service," but "when to use and why"

---

## Resources for Further Study

- AWS SageMaker Documentation: https://docs.aws.amazon.com/sagemaker/
- AIP-C01 Exam Guide: https://docs.aws.amazon.com/aws-certification/latest/examguides/ai-professional-01.html
- Model Cards for Model Reporting: https://arxiv.org/abs/1810.03993
- SHAP Documentation: https://shap.readthedocs.io/
- AWS Well-Architected ML Lens: https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/

---

## Next Steps

1. **Complete all modules** (1 + 2 + 3 + 4 + 5)
2. **Hands-on labs:** Deploy real models, create model cards, set up monitoring
3. **Practice exam questions:** Score 80%+ on all domains
4. **Full practice tests:** AWS official or reputable third-party
5. **Review weak domains:** Focus study on lowest-scoring area
6. **Exam day:** You're ready when you consistently score 750+ on practice exams

Good luck! 🚀
