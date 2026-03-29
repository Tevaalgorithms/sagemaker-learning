# SageMaker for AIP-C01: Overview & Foundation

## Context: Where SageMaker Fits in AIP-C01

The AWS Certified AI Practitioner (AIP-C01) exam has **5 domains**, and SageMaker appears prominently in domains 1, 2, 3, and 4:

| Domain | Weight | SageMaker Role |
|--------|--------|---|
| **Domain 1: Foundation Model Integration, Data Management, Compliance** | 31% | Model deployment, fine-tuning, Model Registry, versioning, rollback strategies |
| **Domain 2: Implementation & Integration** | 26% | SageMaker endpoints, hybrid deployments, container patterns for LLMs |
| **Domain 3: AI Safety, Security, Governance** | 20% | Model cards, compliance frameworks, model monitoring |
| **Domain 4: Operational Efficiency & Optimization** | 12% | Cost optimization, auto-scaling, inference optimization |
| **Domain 5: Testing, Validation, Troubleshooting** | 11% | Model evaluation, monitoring, debugging |

---

## SageMaker in GenAI Context

### Why SageMaker for GenAI?

SageMaker provides **production-grade infrastructure** for generative AI applications:

1. **Model Hosting** — Deploy LLMs and foundation models at scale
2. **Fine-tuning** — Adapt foundation models to domain-specific tasks
3. **Model Registry** — Version control and governance
4. **Feature Engineering** — Data preparation with Data Wrangler
5. **Monitoring** — Track model performance and drift
6. **Inference Optimization** — Deploy efficiently (quantization, batching)
7. **Security & Compliance** — Encryption, VPC, audit trails

### SageMaker vs Bedrock in AIP-C01

| Aspect | Bedrock | SageMaker |
|--------|---------|-----------|
| **Model Access** | Pre-trained FMs (Claude, Titan) | Deploy any model (custom, OSS, proprietary) |
| **Customization** | Knowledge Bases, Agents | Fine-tuning, domain adaptation |
| **Infrastructure** | Fully managed | More configuration options |
| **Cost Model** | Per-token, request-based | Instance-based, more control |
| **Use Case** | Quick GenAI integration | Custom models, strict control |
| **Exam Emphasis** | Starting point | Production deployments |

**Key Exam Insight:** AIP-C01 expects you to know **when to use each service**:
- Use **Bedrock** when you need quick access to powerful pre-built models
- Use **SageMaker** when you need to fine-tune, customize, or deploy your own models

---

## Core SageMaker Services for GenAI

### 1. SageMaker Endpoints (Inference)

**Purpose:** Host models for real-time or batch predictions

```python
import boto3

sagemaker_client = boto3.client('sagemaker')

# Create an endpoint for LLM
response = sagemaker_client.create_endpoint(
    EndpointName='my-llm-endpoint',
    EndpointConfigName='my-llm-config',
    Tags=[{'Key': 'Environment', 'Value': 'Production'}]
)

# Deploy behind multiple variants for A/B testing
endpoint_config = {
    'EndpointConfigName': 'my-llm-config',
    'ProductionVariants': [
        {
            'VariantName': 'Variant1',
            'ModelName': 'my-model-v1',
            'InitialInstanceCount': 1,
            'InstanceType': 'ml.g4dn.xlarge',  # GPU for LLMs
            'InitialVariantWeight': 0.7  # 70% traffic
        },
        {
            'VariantName': 'Variant2',
            'ModelName': 'my-model-v2',
            'InitialInstanceCount': 1,
            'InstanceType': 'ml.g4dn.xlarge',
            'InitialVariantWeight': 0.3  # 30% traffic (canary deployment)
        }
    ]
}

sagemaker_client.create_endpoint_config(**endpoint_config)
```

**Key Exam Topics:**
- Instance types for LLMs (GPU: g4dn, p3, p4d)
- Auto-scaling endpoints
- Canary deployments for safety
- Endpoint monitoring and cost optimization

### 2. SageMaker Model Registry

**Purpose:** Version control for models with metadata and approval workflows

```python
import boto3

sm = boto3.client('sagemaker')

# Register model version
response = sm.create_model_package(
    ModelPackageName='text-classification-v1',
    ModelPackageDescription='Fine-tuned BERT for product reviews',
    ModelApprovalStatus='PendingManualApproval',  # Governance!
    InferenceSpecification={
        'Containers': [
            {
                'Image': '382416733822.dkr.ecr.us-east-1.amazonaws.com/my-model:latest',
                'ModelDataUrl': 's3://my-bucket/model.tar.gz'
            }
        ],
        'SupportedContentTypes': ['application/json'],
        'SupportedResponseMIMETypes': ['application/json']
    },
    ValidationSpecification={
        'ValidationRole': 'arn:aws:iam::ACCOUNT:role/SageMakerRole',
        'ValidationProfiles': [
            {
                'ProfileName': 'TestProfile',
                'TransformJobDefinition': {...}
            }
        ]
    }
)

# Approve model (governance gate)
sm.update_model_package_group_policy(
    ModelPackageGroupName='reviews-models',
    ResourcePolicy=json.dumps({
        'Action': 'sagemaker:DescribeModelPackage',
        'Effect': 'Allow',
        'Principal': '*'
    })
)
```

**Key Exam Topics:**
- Model versioning and lineage tracking
- Approval workflows (compliance requirement)
- Model package groups
- Integration with AWS Glue for data lineage

### 3. SageMaker Training & Fine-tuning

**Purpose:** Adapt foundation models to specific domains

```python
# Fine-tune a foundation model (e.g., custom BERT variant)
from sagemaker.huggingface import HuggingFace

huggingface_estimator = HuggingFace(
    entry_point='train.py',
    role='arn:aws:iam::ACCOUNT:role/SageMakerRole',
    instance_type='ml.g4dn.xlarge',
    instance_count=4,
    transformers_version='4.26',
    pytorch_version='2.0',
    py_version='py310',
    hyperparameters={
        'epochs': 3,
        'train_batch_size': 32,
        'eval_batch_size': 32,
        'learning_rate': 2e-5,
        'max_seq_length': 512,
    }
)

huggingface_estimator.fit(
    training_data='s3://my-bucket/train',
    validation_data='s3://my-bucket/validation'
)
```

**Key Exam Topics:**
- Built-in algorithms vs custom training
- Distributed training for large models
- Hyperparameter optimization (Bayesian search)
- Checkpointing and resume capability
- Cost-optimized instance types

### 4. Data Wrangler & Feature Engineering

**Purpose:** Prepare data for model training with visual workflows

```python
# Export data from Data Wrangler as a processing job
from sagemaker.processing import DataWranglerProcessor

dw_processor = DataWranglerProcessor(
    role='arn:aws:iam::ACCOUNT:role/SageMakerRole',
    data_wrangler_flow_source='data_wrangler_flow.flow',
    instance_count=1,
    instance_type='ml.m5.xlarge'
)

dw_processor.run(
    inputs=ProcessingInput(
        source='s3://my-bucket/raw-data',
        destination='/opt/ml/processing/input'
    ),
    outputs=ProcessingOutput(
        source='/opt/ml/processing/output',
        destination='s3://my-bucket/processed-data'
    )
)
```

**Key Exam Topics:**
- Data validation workflows
- Handling missing data, outliers
- Feature scaling and normalization
- Data quality monitoring
- Integration with AWS Glue

### 5. SageMaker Model Monitor

**Purpose:** Detect data drift and model performance degradation

```python
from sagemaker.model_monitor import DataCaptureConfig, ModelMonitor

# Enable data capture on endpoint
data_capture_config = DataCaptureConfig(
    enable_capture=True,
    sampling_percentage=100,  # Capture all requests
    destination_s3_uri='s3://my-bucket/data-capture'
)

# Create baseline for drift detection
monitor = ModelMonitor()
monitor.suggest_baseline(
    baseline_dataset='s3://my-bucket/baseline.csv',
    output_s3_uri='s3://my-bucket/baseline-output',
    problem_type='Classification'
)

# Schedule monitoring job
monitor.create_monitoring_schedule(
    monitor_schedule_name='monthly-drift-check',
    statistics_s3_uri='s3://my-bucket/baseline-output/statistics.json',
    constraints_s3_uri='s3://my-bucket/baseline-output/constraints.json',
    schedule_expression='cron(0 1 * * ? *)',  # Daily at 1 AM UTC
    output_s3_uri='s3://my-bucket/monitoring-output'
)
```

**Key Exam Topics:**
- Data drift detection (schema, distribution changes)
- Model performance degradation (accuracy, latency)
- Bias detection and fairness monitoring
- Alerting and remediation workflows
- CloudWatch integration

---

## SageMaker Architecture for GenAI

### Typical GenAI Workflow with SageMaker

```
┌─────────────────────────────────────────────────────────────┐
│                    Application Layer                         │
│              (Flask, FastAPI, Lambda)                       │
└──────────────────┬──────────────────────────────────────────┘
                   │
        ┌──────────▼──────────┐
        │  SageMaker Endpoint │ ◄─── invoke_endpoint()
        │  (Multi-variant)    │
        └──────────┬──────────┘
                   │
    ┌──────────────┼──────────────┐
    │              │              │
┌───▼────┐   ┌────▼────┐   ┌─────▼────┐
│ Model  │   │ Model   │   │ Model    │
│ v1     │   │ v2      │   │ v3       │
│ (70%)  │   │ (20%)   │   │ (10%)    │
└────────┘   └─────────┘   └──────────┘

        Model Registry (versioning)
             │
    ┌────────▼────────┐
    │ ML Compliance   │
    │ - Approval      │
    │ - Audit trail   │
    │ - Model cards   │
    └─────────────────┘

        Model Monitor (Drift Detection)
             │
    ┌────────▼────────────┐
    │ CloudWatch Metrics  │
    │ - Latency           │
    │ - Error rate        │
    │ - Data drift        │
    └─────────────────────┘
```

---

## Instance Types for GenAI Workloads

### Training (GPU-accelerated)

| Instance | GPUs | VRAM | Use Case |
|----------|------|------|----------|
| `ml.p3.2xlarge` | 1× V100 | 16GB | Fine-tuning small models |
| `ml.p3.8xlarge` | 4× V100 | 64GB | Fine-tuning larger models |
| `ml.g4dn.12xlarge` | 4× T4 | 16GB/GPU | Cost-efficient training |
| `ml.p4d.24xlarge` | 8× A100 | 40GB/GPU | Large-scale training |

### Inference (Real-time endpoints)

| Instance | GPUs | VRAM | Latency | Cost |
|----------|------|------|---------|------|
| `ml.g4dn.xlarge` | 1× T4 | 16GB | 100-500ms | ✓ Low cost |
| `ml.g4dn.12xlarge` | 4× T4 | 64GB | 50-200ms | ✓ Good throughput |
| `ml.p3.2xlarge` | 1× V100 | 16GB | 50-150ms | ✗ High cost |
| `ml.inf1.6xlarge` | 2× Inferentia | N/A | 100-300ms | ✓ 40% cheaper |

**Exam Tip:** For GenAI inference, T4s (g4dn) are usually the sweet spot. Inferentia chips are cheaper but have latency trade-offs.

---

## Key Concepts for Exam Success

### 1. Rollback Strategies

When a new model version underperforms:

```python
# Traffic routing for canary deployments
endpoint_config = {
    'ProductionVariants': [
        {
            'VariantName': 'Stable',
            'ModelName': 'model-v1',
            'InitialVariantWeight': 0.95  # Keep stable version
        },
        {
            'VariantName': 'Canary',
            'ModelName': 'model-v2',
            'InitialVariantWeight': 0.05  # Test new version with 5% traffic
        }
    ]
}

# Monitor metrics, if v2 performs poorly, set v2 weight to 0
update_response = sm.update_endpoint_weights_and_capacities(
    EndpointName='my-endpoint',
    DesiredWeightsAndCapacities=[
        {'VariantName': 'Stable', 'DesiredWeight': 1.0},
        {'VariantName': 'Canary', 'DesiredWeight': 0.0}
    ]
)
```

### 2. Lifecycle Management

```python
# Retire old models
sm.delete_endpoint(EndpointName='old-model-endpoint')
sm.delete_model(ModelName='old-model')

# Update Model Registry status
sm.update_model_package_group_policy(
    ModelPackageGroupName='archived-models',
    ResourcePolicy=json.dumps({'Status': 'Archived'})
)
```

### 3. Cost Optimization

```python
# Auto-scaling based on demand
autoscaling = boto3.client('application-autoscaling')

autoscaling.register_scalable_target(
    ServiceNamespace='sagemaker',
    ResourceId=f'endpoint/my-endpoint/variant/Variant1',
    ScalableDimension='sagemaker:variant:DesiredInstanceCount',
    MinCapacity=1,
    MaxCapacity=10
)

autoscaling.put_scaling_policy(
    PolicyName='my-policy',
    ServiceNamespace='sagemaker',
    ResourceId=f'endpoint/my-endpoint/variant/Variant1',
    ScalableDimension='sagemaker:variant:DesiredInstanceCount',
    PolicyType='TargetTrackingScaling',
    TargetTrackingScalingPolicyConfiguration={
        'TargetValue': 70.0,
        'PredefinedMetricSpecification': {
            'PredefinedMetricType': 'SageMakerVariantInvocationsPerInstance'
        },
        'ScaleOutCooldown': 60,
        'ScaleInCooldown': 300
    }
)
```

---

## Exam-Focused Checklist

- [ ] Know the 5 AIP-C01 domains and SageMaker's role in each
- [ ] Understand SageMaker endpoints (multi-variant, auto-scaling)
- [ ] Model Registry for versioning and governance
- [ ] Fine-tuning workflow for foundation models
- [ ] Data validation with Data Wrangler and CloudWatch
- [ ] Model Monitor for drift detection
- [ ] Rollback and canary deployment strategies
- [ ] Instance type selection for training vs inference
- [ ] Cost optimization techniques
- [ ] Compliance and model cards for governance

---

## Next Steps

1. **Module 2:** Fine-tuning strategies for LLMs
2. **Module 3:** Model deployment patterns and optimization
3. **Module 4:** Security, compliance, and governance
4. **Module 5:** Integration with Bedrock and domain-specific architectures
5. **Module 6:** Real exam scenarios and Q&A
