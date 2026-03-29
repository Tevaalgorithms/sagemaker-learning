# Module 3: Deployment & Optimization (AIP-C01 Domains 2 & 4)

## Deployment Patterns for GenAI (Domain 2)

### Pattern 1: Real-time Inference Endpoints

**Use Case:** Low latency required, predictable request volume, continuous availability

```python
import boto3
import sagemaker
import json
from sagemaker.huggingface import HuggingFaceModel

# Deploy fine-tuned model as endpoint
huggingface_model = HuggingFaceModel(
    model_data='s3://my-bucket/fine-tuned-model.tar.gz',
    role='arn:aws:iam::ACCOUNT:role/SageMakerRole',
    transformers_version='4.26',
    pytorch_version='2.0',
    py_version='py310'
)

# Endpoint configuration with multiple variants
predictor = huggingface_model.deploy(
    initial_instance_count=2,
    instance_type='ml.g4dn.xlarge',
    endpoint_name='llm-endpoint',
    variant_name='ProductionVariant'
)

# Invoke
response = predictor.predict({
    'inputs': 'What is machine learning?'
})
```

**Characteristics:**
- ✅ Sub-second latency
- ✅ Always available
- ❌ Higher cost (always running instances)
- ❌ Requires monitoring for scaling

### Pattern 2: Batch Transform

**Use Case:** Process large datasets offline, lower cost tolerance

```python
from sagemaker.transformer import Transformer

# Create batch transform job
transformer = Transformer(
    model_name='my-model',
    instance_count=1,
    instance_type='ml.m5.xlarge',
    output_path='s3://my-bucket/batch-output'
)

# Process entire dataset
transformer.transform(
    data='s3://my-bucket/batch-input',
    content_type='application/json',
    split_type='Line'
)

# Results written to S3
# s3://my-bucket/batch-output/batch-input.json.out
```

**Characteristics:**
- ✅ Cost-effective (process stops after completion)
- ✅ Handles large datasets
- ❌ Hours-level latency
- ✅ No scaling headaches

**Exam Scenario:** "Process 1 million customer reviews overnight. Which option?"
**Answer:** Batch Transform (cost-effective, no real-time requirement)

### Pattern 3: Asynchronous Inference

**Use Case:** Requests can wait minutes to hours

```python
from sagemaker.async_inference.async_inference_config import AsyncInferenceConfig

# Enable async inference on endpoint
async_config = AsyncInferenceConfig(
    output_path='s3://my-bucket/async-endpoint-outputs',
    notification_config={
        'SuccessTopic': 'arn:aws:sns:us-east-1:ACCOUNT:success',
        'ErrorTopic': 'arn:aws:sns:us-east-1:ACCOUNT:error'
    }
)

predictor = huggingface_model.deploy(
    async_inference_config=async_config
)

# Invoke asynchronously
output_location = predictor.predict_async(
    data='s3://my-bucket/input-data.json'
)
# Returns: s3://my-bucket/async-endpoint-outputs/...json.out

# Client polls or waits for SNS notification
```

**Characteristics:**
- ✅ Cost-effective (shared compute)
- ✅ Scales naturally with queue
- ❌ Higher latency (5-30 minutes)
- ✅ Good for batch + real-time hybrid

---

## Multi-Variant Deployment (Canary & A/B Testing)

### Canary Deployment (Safe Rollout)

```python
# Start with 95% traffic on stable version
endpoint_config = {
    'EndpointConfigName': 'multi-variant-config',
    'ProductionVariants': [
        {
            'VariantName': 'Stable',
            'ModelName': 'model-v1',
            'InitialInstanceCount': 2,
            'InstanceType': 'ml.g4dn.xlarge',
            'InitialVariantWeight': 0.95  # 95% traffic
        },
        {
            'VariantName': 'Canary',
            'ModelName': 'model-v2',
            'InitialInstanceCount': 1,
            'InstanceType': 'ml.g4dn.xlarge',
            'InitialVariantWeight': 0.05  # 5% traffic (canary)
        }
    ]
}

sm = boto3.client('sagemaker')
sm.create_endpoint_config(**endpoint_config)
sm.create_endpoint(
    EndpointName='my-endpoint',
    EndpointConfigName='multi-variant-config'
)
```

**Workflow:**
```
Day 1: v2 gets 5% traffic
├─ Monitor v2 metrics (latency, error rate, quality)
├─ If good → proceed to day 2
└─ If bad → rollback (set weight to 0)

Day 2: Increase to 25% traffic
Day 3: Increase to 50% traffic
Day 4: Full migration (100% to v2)
```

### Automated Canary with Monitoring

```python
from sagemaker.model_monitor import DataCaptureConfig
import time

# Enable monitoring on both variants
data_capture_config = DataCaptureConfig(
    enable_capture=True,
    sampling_percentage=100,
    destination_s3_uri='s3://my-bucket/data-capture'
)

# Get metrics
cloudwatch = boto3.client('cloudwatch')

def check_variant_health(variant_name, hours=1):
    response = cloudwatch.get_metric_statistics(
        Namespace='AWS/SageMaker',
        MetricName='ModelInvocations',
        Dimensions=[
            {'Name': 'EndpointName', 'Value': 'my-endpoint'},
            {'Name': 'VariantName', 'Value': variant_name}
        ],
        StartTime=datetime.now() - timedelta(hours=hours),
        EndTime=datetime.now(),
        Period=300,
        Statistics=['Average', 'Sum']
    )
    return response

# Monitor and auto-scale
while True:
    canary_metrics = check_variant_health('Canary')
    stable_metrics = check_variant_health('Stable')

    canary_error_rate = canary_metrics['Datapoints'][0]['Average'] / 100
    stable_error_rate = stable_metrics['Datapoints'][0]['Average'] / 100

    if canary_error_rate < stable_error_rate:
        # Safe to increase traffic
        print("Canary performing well, increasing traffic")
    else:
        # Rollback
        print("Canary degraded, rolling back")
        sm.update_endpoint_weights_and_capacities(
            EndpointName='my-endpoint',
            DesiredWeightsAndCapacities=[
                {'VariantName': 'Stable', 'DesiredWeight': 1.0},
                {'VariantName': 'Canary', 'DesiredWeight': 0.0}
            ]
        )
        break

    time.sleep(3600)  # Check hourly
```

---

## Inference Optimization Techniques

### 1. Model Quantization

**Before:** 13B model × 4 bytes/param = 52GB
**After:** 13B model quantized to 4-bit = 6.5GB

```python
from transformers import AutoModelForCausalLM, BitsAndBytesConfig
import torch

# 4-bit quantization
quantization_config = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_compute_dtype=torch.float16,
    bnb_4bit_quant_type='nf4',
    bnb_4bit_use_double_quant=True
)

model = AutoModelForCausalLM.from_pretrained(
    'meta-llama/Llama-2-13b',
    quantization_config=quantization_config
)

# Benefits:
# ✅ 75% less memory
# ✅ 2× faster inference
# ❌ Slight quality loss (2-5%)
```

**When to use (Exam):** When memory is constraint but quality acceptable

### 2. Token Batching (Dynamic Batching)

```python
# Without batching: Process 10 requests serially
requests = [
    "Summarize: ...",
    "Translate: ...",
    "Q&A: ..."
]

# Process one-by-one (10 seconds)
for req in requests:
    response = model.generate(req)

# With batching: Process 10 requests in parallel
responses = model.generate(requests, batch_size=10)
# Time: 1 second (10× improvement)
```

**SageMaker Text Generation Inference (TGI):**

```python
from sagemaker.huggingface import HuggingFaceModel

model = HuggingFaceModel(
    image_uri='763104330519.dkr.ecr.us-east-1.amazonaws.com/huggingface-pytorch-tgi-inference:2.1.1-tgi0.9.3-gpu-py310-cu118',
    model_data='s3://my-bucket/model.tar.gz',
    role='...'
)

# TGI automatically batches requests
predictor = model.deploy(
    initial_instance_count=1,
    instance_type='ml.g4dn.xlarge',
    container_startup_health_check_timeout=600
)

# Can handle 10-100s concurrent requests efficiently
```

### 3. Request Streaming

**Traditional:**
```python
# Client waits for entire response
response = model.generate("Tell a story", max_tokens=500)
# Wait 5+ seconds
print(response)  # Returns all at once
```

**Streaming:**
```python
# Client receives tokens as they're generated
for token in model.generate_stream("Tell a story", max_tokens=500):
    print(token, end='', flush=True)  # Print as received
# User sees real-time response
```

**Implementation:**

```python
# Deploy streaming-capable endpoint
model = HuggingFaceModel(...)
predictor = model.deploy(
    initial_instance_count=1,
    instance_type='ml.g4dn.xlarge'
)

# Client code
import requests

response = requests.post(
    'https://endpoint.sagemaker.us-east-1.amazonaws.com/invocations',
    json={'inputs': 'Hello', 'stream': True},
    stream=True
)

for line in response.iter_lines():
    token = json.loads(line)['token']
    print(token, end='')
```

### 4. GPU Optimization

```python
# ❌ Bad: Single request at a time on GPU
for request in requests:
    output = gpu_model(request)  # GPU idle waiting for I/O

# ✓ Good: Use CUDA streams for concurrency
import concurrent.futures

with concurrent.futures.ThreadPoolExecutor() as executor:
    futures = [executor.submit(gpu_model, req) for req in requests]
    outputs = [f.result() for f in futures]

# Or use OpenMP for multi-threading
import os
os.environ['OMP_NUM_THREADS'] = '8'
```

---

## Cost Optimization (Domain 4)

### Instance Right-Sizing

```python
# Workload: 100 requests/day

# Option A: ml.p3.2xlarge (overkill)
# Cost: $3.06/hour × 24 = $73.44/day ❌ Wasteful

# Option B: ml.g4dn.xlarge (right-sized)
# Cost: $0.53/hour × 24 = $12.72/day ✓ Good

# Option C: Batch + serverless
# Cost: $0.15/hour × 0.1 hour batch job = $0.015/day ✓ Best (if latency allows)
```

### Auto-Scaling Strategy

```python
# SageMaker auto-scaling
autoscaling = boto3.client('application-autoscaling')

autoscaling.register_scalable_target(
    ServiceNamespace='sagemaker',
    ResourceId='endpoint/my-endpoint/variant/Variant1',
    ScalableDimension='sagemaker:variant:DesiredInstanceCount',
    MinCapacity=1,
    MaxCapacity=10
)

# Scale based on invocations per instance
autoscaling.put_scaling_policy(
    PolicyName='target-tracking-scaling',
    ServiceNamespace='sagemaker',
    ResourceId='endpoint/my-endpoint/variant/Variant1',
    ScalableDimension='sagemaker:variant:DesiredInstanceCount',
    PolicyType='TargetTrackingScaling',
    TargetTrackingScalingPolicyConfiguration={
        'TargetValue': 70.0,  # Keep at 70% utilization
        'PredefinedMetricSpecification': {
            'PredefinedMetricType': 'SageMakerVariantInvocationsPerInstance'
        },
        'ScaleOutCooldown': 60,
        'ScaleInCooldown': 300
    }
)

# Result:
# 10 requests/day → 1 instance
# 100 requests/day → 2 instances
# 1000 requests/day → 5 instances
```

### Reserved Capacity

```python
# For predictable workloads, use reserved capacity

# Provisioned Throughput (Bedrock alternative)
bedrock = boto3.client('bedrock')

bedrock.create_provisioned_model_throughput(
    provisioned_model_name='reserved-claude',
    model_id='anthropic.claude-3-sonnet-20240229-v1:0',
    model_units=100  # 100 request units reserved
)

# Cost: Fixed + pay-as-you-go for overages
# Cheaper if you can predict usage
```

---

## Deployment Checklist

- [ ] Choose deployment pattern: Real-time vs Batch vs Async
- [ ] Set up multi-variant endpoints for canary deployments
- [ ] Enable data capture for monitoring
- [ ] Configure auto-scaling based on metrics
- [ ] Test model before production rollout
- [ ] Set up CloudWatch alarms for latency/error rates
- [ ] Plan rollback strategy
- [ ] Right-size instance types
- [ ] Consider quantization for memory-constrained GPUs
- [ ] Implement streaming for user experience

---

## Exam Scenarios: Deployment & Optimization

### Scenario 1: High-Traffic API
**Requirement:** 10,000 req/sec, <100ms latency, 99.99% uptime

**Solution:**
- Multi-AZ SageMaker endpoints
- Auto-scaling (max 100 instances)
- Load balancing across endpoints
- Instance type: ml.g4dn.12xlarge (throughput)
- Model: Quantized + streaming enabled
- **Cost:** ~$100k/month

### Scenario 2: Cost-Sensitive Batch
**Requirement:** 1M documents/day, can be processed overnight, budget <$100/day

**Solution:**
- Batch Transform
- Instance: ml.m5.xlarge (CPU)
- Model: Quantized
- Process time: 8 hours
- **Cost:** ~$30/day

### Scenario 3: Bursty Workload
**Requirement:** Unpredictable traffic (1-1000 req/sec)

**Solution:**
- Async Inference
- Queue-based scaling
- SNS notifications
- Auto-scale: Min 1, Max 50 instances
- **Cost:** Scales with demand, efficient

---

## Next: Module 4 — Security, Compliance & Governance
