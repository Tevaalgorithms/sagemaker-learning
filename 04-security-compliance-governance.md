# Module 4: Security, Compliance & Governance (AIP-C01 Domain 3)

## Domain 3 Overview

**Weight:** 20% of exam
**Focus:** AI safety, security, and governance for GenAI applications

**Key Skills:**
- Model cards for explainability and compliance
- Compliance frameworks for FM deployments
- Security best practices
- Data privacy and encryption
- Model monitoring for bias and drift

---

## 1. Model Cards & Explainability

### What is a Model Card?

A **model card** documents:
- Model purpose, training data, performance, limitations
- Intended use cases and potential risks
- Bias/fairness evaluation results
- Deployment recommendations

**AIP-C01 Requirement:** Use SageMaker to generate programmatic model cards

### SageMaker Model Cards Implementation

```python
import boto3
import json
from sagemaker import Session

sagemaker_session = Session()
sm = boto3.client('sagemaker')

# Create a model card for governance
model_card = {
    'ModelCardName': 'legal-document-classifier-v1',
    'ModelCardStatus': 'Draft',
    'Content': {
        'ModelOverview': {
            'ModelDescription': 'Fine-tuned BERT for legal document classification',
            'ModelVersion': '1.0.0',
            'ModelOwner': 'Legal AI Team',
            'ModelType': 'Text Classification',
            'ProblemType': ['Multiclass classification'],
            'AlgorithmType': ['Transformer-based'],
            'ModelArtifactS3Url': 's3://bucket/model.tar.gz',
            'SourceAlgorithm': [
                {
                    'ModelSource': 'huggingface/bert-base-uncased',
                    'Algorithm': 'BERT'
                }
            ]
        },
        'IntendedUse': {
            'Purpose': ['Classify legal documents into contract types'],
            'IntendedUsers': ['Legal department', 'Contract review team'],
            'PreTrainingDataDistribution': ['Legal contracts', 'Agreements'],
            'FineTuningEnvironment': {
                'ObjectiveToOptimize': 'F1-score on held-out test set',
                'FactorsAffectingModelEfficiency': [
                    'Document length (longer docs → slower inference)',
                    'Model size (fine-tuning increased capacity)',
                    'Hardware (GPU inference 10× faster than CPU)'
                ]
            },
            'FactorsAffectingModelPerformance': [
                'Quality of training data (domain-specific legal language)',
                'Class imbalance (some contract types rare)',
                'Out-of-domain documents (new contract types)',
                'Model version changes (v1.0 vs v1.1)'
            ],
            'RiskRating': 'Medium',
            'RiskDescription': 'Misclassification could lead to incorrect routing, legal review delays'
        },
        'ModelEvaluation': {
            'EvaluationDetails': [
                {
                    'Name': 'Overall Performance',
                    'EvaluationObservation': 'Achieves 94% accuracy on test set',
                    'EvaluationMetrics': [
                        {'Name': 'F1-score', 'Value': '0.94', 'Notes': 'Weighted average'},
                        {'Name': 'Precision', 'Value': '0.95', 'Notes': 'Low false positives'},
                        {'Name': 'Recall', 'Value': '0.93', 'Notes': 'Catches most contracts'},
                        {'Name': 'Latency', 'Value': '250ms', 'Notes': 'Per document'}
                    ]
                },
                {
                    'Name': 'Bias & Fairness Evaluation',
                    'EvaluationObservation': 'Performance gaps detected across contract types',
                    'EvaluationMetrics': [
                        {'Name': 'Demographic Parity', 'Value': '0.92', 'Notes': 'Gap between contract types'},
                        {'Name': 'Equal Opportunity', 'Value': '0.88', 'Notes': 'Lower for rare types'}
                    ],
                    'RiskDescription': 'Model performs worse on rare contract types; recommend domain expert review'
                }
            ]
        },
        'TrainingDetails': {
            'TrainingEnvironment': {
                'ContainerImage': ['763104330519.dkr.ecr.us-east-1.amazonaws.com/huggingface-pytorch-training:2.0.1-transformers4.26.1-gpu-py310-cu118'],
                'TrainingRepository': {
                    'TrainingImage': 'huggingface-training:latest',
                    'ImageDigest': 'sha256:abc123...'
                }
            },
            'TrainingDataDetails': {
                'TrainingData': 's3://bucket/training-data',
                'TrainingRecords': 10000,
                'TrainingTimeInSeconds': 3600,
                'UserProvidedHyperParameters': [
                    {'Name': 'epochs', 'Value': '3'},
                    {'Name': 'learning_rate', 'Value': '2e-5'},
                    {'Name': 'batch_size', 'Value': '32'}
                ]
            }
        },
        'EthicalConsiderations': {
            'RiskDescription': 'Model trained on historical legal documents may perpetuate biases in contract language',
            'RiskMitigation': [
                'Regular bias evaluation (quarterly)',
                'Human-in-the-loop review for misclassified documents',
                'Retraining with balanced dataset',
                'Explainability features (LIME/SHAP) for transparency'
            ],
            'HumanReviewRecommended': True,
            'ReviewReason': 'High-stakes legal classification; human review essential'
        }
    }
}

# Create model card
response = sm.create_model_card(
    ModelCardName='legal-classifier-v1',
    Content=json.dumps(model_card['Content']),
    ModelCardStatus='Draft'
)

print(f"Model card created: {response['ModelCardArn']}")

# Update status to approved for governance gate
sm.update_model_card(
    ModelCardName='legal-classifier-v1',
    ModelCardStatus='Approved'  # Governance approval
)
```

### Model Card Governance Workflow

```
Data Scientist creates model card (Draft)
    ↓
Compliance review (bias, fairness checks)
    ↓
Ethics review (potential harms, mitigations)
    ↓
Legal review (regulatory alignment)
    ↓
Approved → Deployment allowed
    ↓
Monitored for drift/bias quarterly
```

---

## 2. Compliance Frameworks

### Regulatory Requirements by Domain

**Healthcare (HIPAA):**
```python
# Data encryption in transit & at rest
healthcare_config = {
    'Volume': {
        'Encrypted': True,
        'KmsKeyId': 'arn:aws:kms:region:account:key/id'
    },
    'VPC': {
        'Subnets': ['subnet-12345'],
        'SecurityGroupIds': ['sg-12345'],
        'InterContainerTrafficEncryption': True
    },
    'RootAccess': 'Disabled'  # No sudo for security
}

training_job = sm.create_training_job(
    TrainingJobName='healthcare-model',
    RoleArn='arn:aws:iam::account:role/SageMakerRole',
    VpcConfig=healthcare_config['VPC'],
    OutputDataConfig={
        'S3OutputPath': 's3://encrypted-bucket/output',
        'KmsKeyId': 'arn:aws:kms:region:account:key/id'
    },
    # ... other params
)
```

**Financial Services (PCI-DSS, SOX):**
```python
# Audit logging and access control
financial_config = {
    'CloudTrailLogging': True,
    'S3AccessLogging': True,
    'VPCFlowLogs': True,
    'IAMPolicies': {
        'PrincipalArn': 'arn:aws:iam::account:role/FinanceTeam',
        'Actions': [
            'sagemaker:DescribeModel',
            'sagemaker:InvokeEndpoint'
        ],
        'NotActions': [
            'sagemaker:DeleteModel',
            'sagemaker:DeleteEndpoint'
        ]
    }
}
```

**AI/ML Specific (EU AI Act, upcoming US regulations):**
```python
# Documentation requirements
ai_act_compliance = {
    'HighRiskCategorization': True,
    'RequiredDocumentation': [
        'Model Card (explainability)',
        'Training Data Lineage',
        'Bias/Fairness Evaluation',
        'Intended Use Limitations',
        'Risk Assessment',
        'Human Override Procedures',
        'Monitoring Plan'
    ],
    'HumanOversight': {
        'Required': True,
        'Level': 'Critical decisions require human review',
        'AuditTrail': 'All override decisions logged'
    }
}
```

### Compliance Documentation in SageMaker

```python
import boto3
import datetime

sm = boto3.client('sagemaker')

# Create compliance-focused model package
compliance_config = {
    'ModelPackageName': 'compliant-model-v1',
    'ModelApprovalStatus': 'PendingManualApproval',  # Gate for compliance
    'CustomerMetadataProperties': {
        'ComplianceRequirement': 'HIPAA',
        'DataClassification': 'PHI (Protected Health Information)',
        'RiskLevel': 'High',
        'ApprovalRequired': 'Yes',
        'ApproversTeam': 'compliance-team@company.com',
        'ReviewDueDate': (datetime.datetime.now() + datetime.timedelta(days=7)).isoformat()
    },
    'ModelMetrics': {
        'ModelQuality': {
            'Statistics': {
                'ContentType': 'application/json',
                'S3Uri': 's3://bucket/model-quality-metrics.json'
            }
        },
        'Bias': {
            'Report': {
                'ContentType': 'text/csv',
                'S3Uri': 's3://bucket/bias-report.csv'
            }
        },
        'Explainability': {
            'Report': {
                'ContentType': 'text/html',
                'S3Uri': 's3://bucket/shap-explainability.html'
            }
        }
    }
}

response = sm.create_model_package(**compliance_config)
print(f"Compliance model created, awaiting approval: {response['ModelPackageArn']}")
```

---

## 3. Security Best Practices

### VPC Isolation

```python
from sagemaker.session import Session

# All traffic through VPC, no internet exposure
vpc_config = {
    'Subnets': ['subnet-private-1', 'subnet-private-2'],
    'SecurityGroupIds': ['sg-sagemaker-only'],
    'InterContainerTrafficEncryption': True
}

# Training job
sm.create_training_job(
    TrainingJobName='secure-training',
    VpcConfig=vpc_config,
    EnableNetworkIsolation=True,  # No outbound internet
    # ... other params
)

# Endpoint
sm.create_endpoint_config(
    EndpointConfigName='secure-endpoint',
    ProductionVariants=[{
        'ModelName': 'my-model',
        'VariantName': 'v1',
        'InitialInstanceCount': 1,
        'InstanceType': 'ml.m5.xlarge'
    }],
    VpcConfig=vpc_config
)
```

### Encryption at Rest & in Transit

```python
# Encryption configuration
encryption_config = {
    'S3BucketKmsKeyId': 'arn:aws:kms:region:account:key/id',
    'ModelArtifactKmsKeyId': 'arn:aws:kms:region:account:key/id',
    'OutputDataConfig': {
        'S3OutputPath': 's3://bucket/output',
        'KmsKeyId': 'arn:aws:kms:region:account:key/id'
    },
    'EnableSslConnection': True,  # HTTPS only
    'InterContainerTrafficEncryption': True
}
```

### IAM Least Privilege

```python
import json

# Least privilege policy
least_privilege_policy = {
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "sagemaker:DescribeModel",
                "sagemaker:InvokeEndpoint"
            ],
            "Resource": "arn:aws:sagemaker:region:account:endpoint/prod-endpoint"
        },
        {
            "Effect": "Allow",
            "Action": [
                "s3:GetObject"
            ],
            "Resource": "arn:aws:s3:::bucket/data/*"
        },
        {
            "Effect": "Deny",
            "Action": [
                "sagemaker:DeleteEndpoint",
                "sagemaker:UpdateEndpoint",
                "sagemaker:UpdateEndpointWeightsAndCapacities"
            ],
            "Resource": "*"
        }
    ]
}

# Development team: full access to dev endpoints
# Production team: read-only access to prod endpoints
```

---

## 4. Model Monitoring for Bias & Drift

### Data Drift Detection

```python
from sagemaker.model_monitor import DataCaptureConfig, ModelMonitor
import json

# Enable data capture on endpoint
data_capture_config = DataCaptureConfig(
    enable_capture=True,
    sampling_percentage=100,
    destination_s3_uri='s3://bucket/data-capture'
)

# Create baseline from training data
monitor = ModelMonitor(
    role='arn:aws:iam::account:role/SageMakerRole'
)

baseline_results = monitor.suggest_baseline(
    baseline_dataset='s3://bucket/training-data.csv',
    output_s3_uri='s3://bucket/baseline-output',
    problem_type='Multiclass'
)

# Schedule monitoring
monitor.create_monitoring_schedule(
    monitor_schedule_name='daily-drift-check',
    job_definition_name='DriftCheckJob',
    output_s3_uri='s3://bucket/monitoring-output',
    schedule_expression='cron(0 1 ? * * *)',  # Daily 1 AM UTC
    statistics_s3_uri=baseline_results['BaselineStatisticsUri'],
    constraints_s3_uri=baseline_results['BaselineConstraintsUri'],
    enable_cloudwatch_metrics=True
)
```

### Bias Monitoring

```python
# Monitor for demographic parity
bias_config = {
    'BiasCheckConfig': {
        'BiasMetrics': [
            'Demographic Parity',
            'Equal Opportunity',
            'Predictive Equality'
        ],
        'SensitiveAttributes': [
            'age_group',  # Protected attribute
            'gender'
        ],
        'FacetsConfiguration': {
            'age_group': ['18-30', '31-50', '51+'],
            'gender': ['M', 'F']
        }
    },
    'AlertThresholds': {
        'DemographicParity': 0.9,  # If gap > 10%, alert
        'EqualOpportunity': 0.85
    }
}

# Integrate with monitoring schedule
monitor.create_monitoring_schedule(
    monitor_schedule_name='weekly-bias-check',
    output_s3_uri='s3://bucket/bias-monitoring',
    schedule_expression='cron(0 9 ? * MON *)',  # Weekly Monday 9 AM,
    enable_cloudwatch_metrics=True,
    # Include bias_config in job_definition
)
```

### Automated Alerting

```python
import boto3

cloudwatch = boto3.client('cloudwatch')

# Alert on detected drift
cloudwatch.put_metric_alarm(
    AlarmName='sagemaker-data-drift-detected',
    ComparisonOperator='GreaterThanThreshold',
    EvaluationPeriods=1,
    MetricName='ModelMonitoringDriftIndicator',
    Namespace='AWS/SageMaker',
    Period=3600,
    Statistic='Maximum',
    Threshold=1.0,  # Alert if drift detected
    ActionsEnabled=True,
    AlarmActions=['arn:aws:sns:region:account:alert-topic'],
    AlarmDescription='Alert when data drift detected'
)

# Alert on bias threshold
cloudwatch.put_metric_alarm(
    AlarmName='sagemaker-bias-threshold-exceeded',
    ComparisonOperator='GreaterThanThreshold',
    EvaluationPeriods=1,
    MetricName='DemographicParity',
    Namespace='AWS/SageMaker',
    Period=3600,
    Statistic='Maximum',
    Threshold=0.1,  # Alert if parity gap > 10%
    ActionsEnabled=True,
    AlarmActions=['arn:aws:sns:region:account:compliance-team'],
    AlarmDescription='Bias threshold exceeded - compliance review needed'
)
```

---

## 5. Governance Workflow Example

### End-to-End Compliance Pipeline

```python
from sagemaker.workflow.pipeline import Pipeline
from sagemaker.workflow.steps import TrainingStep, ProcessingStep, QualityCheckStep
from sagemaker.workflow.parameters import ParameterString
import json

# Parameters
model_approval_status = ParameterString(default_value='PendingManualApproval')

# Step 1: Bias evaluation
bias_check_processor = ScriptProcessor(...)
bias_step = ProcessingStep(
    name='BiasEvaluation',
    processor=bias_check_processor,
    code='evaluate_bias.py',
    job_arguments=['--threshold', '0.1']
)

# Step 2: Training
training_step = TrainingStep(
    name='TrainModel',
    estimator=estimator,
    job_arguments=['--epochs', '3']
)

# Step 3: Model quality evaluation
quality_check_processor = ScriptProcessor(...)
quality_step = ProcessingStep(
    name='QualityEvaluation',
    processor=quality_check_processor,
    code='evaluate_quality.py'
)

# Step 4: Create model card
def create_model_card_function(training_job_name):
    # Lambda to create model card with results
    return {
        'ModelCardArn': '...',
        'Status': 'Approved'
    }

# Step 5: Conditional approval based on checks
from sagemaker.workflow.conditions import ConditionGreaterThan
from sagemaker.workflow.control_dependencies import Join

approval_condition = ConditionGreaterThan(
    left=PropertyFile(
        name='QualityMetrics',
        output_name='evaluation',
        path='metrics/f1_score.json'
    ),
    right=0.9  # Only approve if F1 > 0.9
)

# Create pipeline
pipeline = Pipeline(
    name='compliant-model-pipeline',
    parameters=[model_approval_status],
    steps=[bias_step, training_step, quality_step]
)

pipeline.upsert(role_arn='...')
pipeline.start()
```

---

## Compliance Checklist for AIP-C01

- [ ] Create model cards documenting model, training data, performance
- [ ] Implement bias and fairness evaluation (demographic parity, equal opportunity)
- [ ] Conduct risk assessment for high-risk AI applications
- [ ] Implement VPC isolation and encryption (at rest & in transit)
- [ ] Set up model monitoring for data drift and bias
- [ ] Establish approval workflows for model deployment
- [ ] Document intended use and limitations
- [ ] Implement least-privilege IAM policies
- [ ] Enable audit logging (CloudTrail, S3 access logs)
- [ ] Schedule regular compliance reviews
- [ ] Create runbook for handling detected drift/bias

---

## Exam Scenarios: Security & Governance

### Scenario 1: HIPAA-Compliant Model
**Requirements:** Medical diagnostic model, HIPAA compliance mandatory

**Solution:**
- VPC isolation (no internet)
- Encryption at rest (KMS) and in transit (TLS)
- PHI data never leaves VPC
- Model card documenting risk assessment
- Monitoring for bias by demographic
- Human review for all recommendations
- **Cost:** +20% infrastructure overhead for compliance

### Scenario 2: Fair Lending Model
**Requirements:** Loan approval model, must meet Fair Lending Act requirements

**Solution:**
- Bias evaluation by protected attributes (race, gender, age)
- Demographic parity > 0.8 across groups
- Equal Opportunity > 0.85
- Quarterly bias monitoring with alerting
- Human review flagged decisions
- Model card with fairness metrics
- **Regulatory:** Regular audits, documentation for regulators

---

## Next: Module 5 — Practice Exam Questions & Scenarios
