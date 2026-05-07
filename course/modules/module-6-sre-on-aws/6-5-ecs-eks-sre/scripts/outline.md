# Module 6.5: ECS/EKS Deployment SRE Patterns — Content Outline

## Script Configuration
**Template Type**: Integration Workshop Template  
**Duration**: 10–14 minutes  
**Audience**: SREs integrating reliability practices into AWS container deployment pipelines  
**Prerequisites**: Module 5 (SRE in CI/CD) + Lessons 6.1, 6.2  
**Learning Objectives**:
1. Implement blue/green deployments on ECS Fargate using AWS CodeDeploy with SLO-based traffic shifting
2. Configure EKS rolling updates with Argo Rollouts canary strategy tied to CloudWatch metrics
3. Build pre-deployment SLO validation gates that mirror Module 5.2's error budget enforcement
4. Instrument ECS tasks and EKS pods with ADOT sidecar for automatic SLO measurement during deployments
5. Design rollback automation triggered by CloudWatch alarm state changes

---

## Content Structure

### Opening Hook (30 seconds)
**Connection to Module 5**: "In Module 5.2, you built SLO-based deployment gates using GitHub Actions and Prometheus queries. In Module 5.1, you implemented blue/green and canary deployment patterns. We're going to do exactly those things again — but this time on ECS and EKS, using AWS-native deployment tooling. The concepts are identical. The execution is AWS."

---

### Section 1: ECS Blue/Green with AWS CodeDeploy (4 minutes)

**Architecture overview**:
```
ALB
├── Listener Rule → Production Traffic (100%)
└── Test Listener  → Test Traffic (blue/green preview)

CodeDeploy Deployment Group:
  Blue (original): task-definition:42 → ECS Service
  Green (new):     task-definition:43 → ECS Service (new)

Traffic Shift Strategy: LINEAR10PERCENTEVERY1MINUTE
  → 10% of traffic → Green every 1 minute
  → Full rollout in 10 minutes
  → Automatic rollback if CloudWatch alarm fires
```

**CodeDeploy AppSpec for ECS**:
```yaml
version: 0.0
Resources:
  - TargetService:
      Type: AWS::ECS::Service
      Properties:
        TaskDefinition: <TASK_DEFINITION>
        LoadBalancerInfo:
          ContainerName: "checkout-service"
          ContainerPort: 8000

Hooks:
  - BeforeAllowTraffic: "arn:aws:lambda:us-east-1:123456789:function:slo-pre-deploy-check"
  - AfterAllowTraffic: "arn:aws:lambda:us-east-1:123456789:function:slo-post-deploy-validate"
```

**SLO-based deployment hooks**:

`BeforeAllowTraffic` Lambda — error budget gate (mirrors Module 5.2):
```python
import boto3
import json

def lambda_handler(event, context):
    """
    Pre-deployment SLO gate — equivalent to the Prometheus error budget check
    in Module 5.2's GitHub Actions workflow, but as a Lambda hook.
    """
    cloudwatch = boto3.client('cloudwatch')
    
    # Check current error budget state
    response = cloudwatch.get_metric_data(
        MetricDataQueries=[
            {
                'Id': 'error_rate',
                'MetricStat': {
                    'Metric': {
                        'Namespace': 'AWS/ApplicationELB',
                        'MetricName': 'HTTPCode_Target_5XX_Count',
                        'Dimensions': [{'Name': 'TargetGroup', 'Value': os.environ['TARGET_GROUP_ARN']}]
                    },
                    'Period': 3600,
                    'Stat': 'Sum'
                }
            },
            {
                'Id': 'request_count',
                'MetricStat': {
                    'Metric': {
                        'Namespace': 'AWS/ApplicationELB',
                        'MetricName': 'RequestCount',
                        'Dimensions': [{'Name': 'TargetGroup', 'Value': os.environ['TARGET_GROUP_ARN']}]
                    },
                    'Period': 3600,
                    'Stat': 'Sum'
                }
            }
        ],
        StartTime=datetime.utcnow() - timedelta(hours=1),
        EndTime=datetime.utcnow()
    )
    
    errors = sum(p['Value'] for p in response['MetricDataResults'][0]['Values'])
    total = sum(p['Value'] for p in response['MetricDataResults'][1]['Values'])
    
    if total == 0:
        # No traffic — proceed cautiously
        return {'status': 'Succeeded'}
    
    error_rate = errors / total
    slo_target = 0.001  # 99.9% availability target
    
    # Block deployment if current error rate is already 10x over budget
    if error_rate > slo_target * 10:
        raise Exception(
            f"Deployment blocked: current error rate {error_rate:.4%} "
            f"is {error_rate/slo_target:.1f}x the SLO budget. "
            f"Error budget likely exhausted. Fix current issues before deploying."
        )
    
    return {'status': 'Succeeded'}
```

**Rollback trigger** — CloudWatch alarm wired to CodeDeploy:
```bash
# Wire CloudWatch alarm to automatically roll back the deployment
aws deploy continue-deployment \
  --deployment-id $DEPLOYMENT_ID \
  --deployment-wait-type READY_WAIT

# CloudWatch alarm ARN in the deployment group config triggers rollback
# if the alarm fires during the linear traffic shift
```

---

### Section 2: EKS with Argo Rollouts Canary Strategy (3–4 minutes)

**Why Argo Rollouts**: Native Kubernetes `Deployment` rolling updates don't support SLO-based gates. Argo Rollouts adds pause steps, metric analysis, and automatic rollback.

**Argo Rollout resource with CloudWatch metric analysis**:
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: checkout-service
spec:
  replicas: 10
  strategy:
    canary:
      # Traffic shifting via AWS Load Balancer Controller + ALB
      canaryService: checkout-service-canary
      stableService: checkout-service-stable
      trafficRouting:
        alb:
          ingress: checkout-ingress
          servicePort: 8000
      
      steps:
        - setWeight: 10    # 10% to canary
        - pause: {duration: 2m}
        
        # SLO validation gate — equivalent to Module 5.2 deployment gate
        - analysis:
            templates:
              - templateName: slo-validation
            args:
              - name: service-name
                value: checkout-service
        
        - setWeight: 50    # 50% to canary after SLO validation passes
        - pause: {duration: 5m}
        - setWeight: 100   # Full rollout

  selector:
    matchLabels:
      app: checkout-service

---
# AnalysisTemplate — queries CloudWatch via AWS CLI in a Kubernetes Job
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: slo-validation
spec:
  args:
    - name: service-name
  metrics:
    - name: error-rate
      provider:
        job:
          spec:
            template:
              spec:
                containers:
                  - name: slo-checker
                    image: amazon/aws-cli:latest
                    command:
                      - /bin/bash
                      - -c
                      - |
                        # Query ALB error rate via CloudWatch
                        ERROR_RATE=$(aws cloudwatch get-metric-statistics \
                          --namespace AWS/ApplicationELB \
                          --metric-name HTTPCode_Target_5XX_Count \
                          --period 120 \
                          --statistics Sum | jq '.Datapoints[0].Sum // 0')
                        TOTAL=$(aws cloudwatch get-metric-statistics \
                          --namespace AWS/ApplicationELB \
                          --metric-name RequestCount \
                          --period 120 \
                          --statistics Sum | jq '.Datapoints[0].Sum // 1')
                        RATE=$(echo "scale=6; $ERROR_RATE / $TOTAL" | bc)
                        echo $RATE > /tmp/result.txt
                        # Exit 1 if error rate > 1%
                        if (( $(echo "$RATE > 0.01" | bc -l) )); then exit 1; fi
      successCondition: "result(error-rate) < 0.001"
      failureCondition: "result(error-rate) >= 0.01"
      failureLimit: 1
```

---

### Section 3: ADOT Sidecar for Deployment Observability (2 minutes)

**The problem during deployments**: During a canary rollout, you have two task definition versions running simultaneously. How do you know which version is causing the errors you're seeing in ALB metrics?

**Solution**: Add `deployment.version` and `git.commit` as OTEL resource attributes in the ADOT sidecar. These flow through as dimensions in your CloudWatch metrics.

**ECS task definition update**:
```json
{
  "name": "adot-sidecar",
  "image": "public.ecr.aws/aws-observability/aws-otel-collector:latest",
  "environment": [
    {
      "name": "AOT_CONFIG_CONTENT",
      "value": "..."
    }
  ],
  "secrets": [
    {
      "name": "AWS_REGION",
      "valueFrom": "arn:aws:ssm:us-east-1:123456789:parameter/app/region"
    }
  ]
}
```

**Application environment variables that flow to OTEL**:
```json
{
  "name": "OTEL_RESOURCE_ATTRIBUTES",
  "value": "service.name=checkout-service,deployment.environment=production,deployment.version=1.4.2,git.commit=abc123def"
}
```

**Result**: In CloudWatch and Prometheus, every metric has `deployment_version` and `git_commit` labels. During a canary, you can filter to `deployment.version=1.4.2-canary` to see metrics for only the new version.

---

### Section 4: Multi-Stage Pipeline — Full SRE Gate Flow (2 minutes)

**The complete pipeline** (extends Module 5 CI/CD with AWS-native gates):

```
Git Push → GitHub Actions
    │
    ├── Stage 1: Build & Push to ECR
    │     → docker build → push to Amazon ECR
    │
    ├── Stage 2: Pre-Deploy SLO Gate (Lambda hook)
    │     → Query CloudWatch: is error budget > 10%?
    │     → If NO: block deployment, page on-call
    │     → If YES: proceed
    │
    ├── Stage 3: ECS/EKS Canary (10% traffic)
    │     → CodeDeploy LINEAR10PERCENTEVERY1MINUTE or Argo Rollouts
    │     → ADOT sidecar tags metrics with git.commit
    │     → Watch CloudWatch error rate for canary traffic
    │
    ├── Stage 4: Canary SLO Validation (5 min soak)
    │     → CloudWatch alarm on canary error rate
    │     → If alarm ALARM: CodeDeploy auto-rollback
    │     → If alarm OK: proceed to 100%
    │
    └── Stage 5: Post-Deploy Validation (10 min)
          → CloudWatch Synthetics canary runs continuously
          → SLO dashboard reviewed
          → Deployment marked as stable
```

---

## Interactive Tool: AWS Deployment Gate Simulator

**Tool name**: `aws-deployment-gate-simulator.html`  
**Purpose**: Simulate ECS/EKS canary deployments with configurable SLO gates

**Inputs**:
- Deployment type (ECS CodeDeploy Blue/Green / EKS Argo Rollouts)
- Traffic shift profile (LINEAR10PERCENTEVERY1MINUTE / LINEAR10PERCENTEVERY3MINUTES / CANARY10PERCENT5MINUTES)
- Pre-existing error budget remaining (0–100%)
- Canary error injection (simulate the new version having a bug — configurable error rate)
- Rollback threshold (error rate at which gate triggers)

**Simulation outputs**:
- Animated traffic shift timeline with SLO gauge
- Error budget consumed during deployment
- Rollback trigger event (if gate fires)
- Comparison: manual approval vs automatic gate
- Time-to-recovery difference (auto vs manual rollback)

---

## Technical Validation Requirements

1. **CodeDeploy AppSpec version**: Verify `version: 0.0` is correct for ECS AppSpec
2. **Traffic shift strategies**: `LINEAR10PERCENTEVERY1MINUTE`, `CANARY10PERCENT5MINUTES` — verify exact string values
3. **Argo Rollouts API version**: Verify `argoproj.io/v1alpha1` is current stable API version
4. **ALB traffic routing for Argo Rollouts**: Requires AWS Load Balancer Controller — document this prerequisite
5. **OTEL_RESOURCE_ATTRIBUTES format**: Verify comma-separated key=value format is correct
6. **Lambda hook return values**: Verify `{'status': 'Succeeded'}` is correct CodeDeploy lifecycle hook response format
