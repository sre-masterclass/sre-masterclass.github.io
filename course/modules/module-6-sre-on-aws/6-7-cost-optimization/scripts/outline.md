# Module 6.7: Cloud Cost Optimization for SREs — Content Outline

## Script Configuration
**Template Type**: Technical Deep-Dive Template  
**Duration**: 10–14 minutes  
**Audience**: SREs responsible for AWS production environments  
**Prerequisites**: Module 1.1 (USE methodology), Module 2 (SLO/SLI), Lessons 6.1–6.3  
**Learning Objectives**:
1. Apply the USE methodology to cloud cost analysis — identifying over-provisioned resources using the same utilization signals used for SLO monitoring
2. Configure AWS Cost Anomaly Detection to treat cost spikes as operational incidents
3. Rightsize ECS and EC2 workloads using AWS Compute Optimizer with explicit SLO protection validation
4. Design a Spot instance strategy that preserves SLO compliance using on-demand baseline + Spot surge capacity
5. Implement cost allocation tagging tied to SLO tiers to make the reliability-cost tradeoff explicit and measurable

---

## Content Structure

### Opening Hook (45 seconds)
**The SRE argument for cost ownership**: "Cloud cost overruns are almost never a finance problem — they're an operational problem with a dollar sign. When your bill spikes by 40% in a week, it's usually because an Auto Scaling group is stuck in a loop, a Lambda function is retrying infinitely, or a deployment doubled your task count and never scaled back. Those are SRE problems. Cost optimization isn't FinOps encroaching on SRE territory — it's SRE operating at full scope."

**The utilization paradox**: You can't trust your USE metrics if you're running at 5% CPU utilization. Oversized instances make your monitoring signals useless, your scaling triggers lazy, and your capacity planning estimates wrong. Good cost engineering is prerequisite to good reliability engineering.

---

### Section 1: USE Methodology Applied to Cost (3 minutes)

**The direct mapping from Module 1.1**:

| Resource | CloudWatch Metric | Over-provisioned If | Rightsizing Action |
|----------|------------------|--------------------|--------------------|
| ECS CPU | `CPUUtilization` | p99 < 40% at peak | Reduce task CPU units |
| ECS Memory | `MemoryUtilization` | p99 < 40% at peak | Reduce task memory limit |
| EC2 | `CPUUtilization` | avg < 20% over 30 days | Move to smaller instance type |
| RDS | `CPUUtilization`, `FreeableMemory` | avg < 15% | Downsize instance class |
| Lambda | `Duration` p99 | Consistently < 20% of timeout | Reduce memory allocation |

**The SLO protection rule**:
```
safe_utilization_target = p99_peak_utilization × safety_factor(1.2)

If current_capacity > safe_utilization_target × 2:
  → Service is over-provisioned; rightsizing candidate

Required headroom = peak_traffic_multiplier × 1.2
  where peak_traffic_multiplier = p99_traffic / avg_traffic
```

**AWS Compute Optimizer integration**: After collecting 14 days of CloudWatch metrics, Compute Optimizer generates recommendations with three risk levels:
- **Low risk**: Savings opportunity with high confidence the SLO will be maintained
- **Medium risk**: Savings with recommendation to validate via load test
- **High risk**: Potential SLO impact — validate carefully before applying

---

### Section 2: Cost Anomaly Detection as Incident Alerting (3 minutes)

**Setup**:
```json
{
  "MonitorType": "DIMENSIONAL",
  "MonitorDimension": "SERVICE",
  "MonitorName": "ECS Cost Monitor",
  "Subscriptions": [
    {
      "Address": "arn:aws:sns:us-east-1:account:sre-alerts",
      "Frequency": "IMMEDIATE",
      "MonitorArnList": ["arn:aws:ce::account:anomalymonitor/..."],
      "Subscribers": [{"Address": "arn:aws:sns:us-east-1:account:sre-alerts", "Type": "SNS"}],
      "Threshold": 20,
      "ThresholdExpression": {
        "Dimensions": {"Key": "ANOMALY_TOTAL_IMPACT_ABSOLUTE", "MatchOptions": ["GREATER_THAN_OR_EQUAL"], "Values": ["20"]}
      }
    }
  ]
}
```

**Cost spike → operational root cause mapping**:

| Cost Spike Pattern | Likely Operational Cause | Investigation Path |
|-------------------|--------------------------|-------------------|
| EC2 instances suddenly 2× | Auto Scaling stuck due to failed health check | Check ASG activity, ALB target health |
| Lambda invocations 100× | Infinite retry loop, broken event source | Check Lambda logs, DLQ backlog |
| Data transfer spike | Cross-AZ traffic pattern changed | Check VPC flow logs, endpoint configs |
| ECS task count doubled | Deployment failed, old tasks not drained | Check CodeDeploy deployment status |
| RDS storage sudden increase | Log explosion, missing rotation policy | Check CloudWatch Logs groups for storage |

**Wire to Module 4.2 incident lifecycle**: Cost anomaly alert → OpsCenter OpsItem → triage within SLA → root cause → cost recovery plan.

---

### Section 3: Spot Instances with SLO Protection (2–3 minutes)

**The SLO-safe Spot architecture**:
```
Auto Scaling Group:
  On-demand base capacity: min_capacity_for_slo_target
  Spot instances: additional capacity for traffic spikes

Where:
  min_capacity_for_slo_target = capacity required to handle p95 traffic
                                 at p99 latency ≤ SLO threshold

Spot capacity: handles p95 → p99.9 traffic percentile range

If all Spot is reclaimed:
  → On-demand base capacity still handles 95% of traffic
  → SLO maintained at degraded capacity (scale-out triggers more on-demand)
```

**ECS Fargate Spot**: For stateless services like the checkout API, use `FARGATE_SPOT` capacity provider with `FARGATE` as fallback. Up to 70% cheaper on Spot tasks. Fargate Spot interruptions trigger a 120-second grace period — enough for graceful shutdown.

**Never use Spot for**: Stateful singletons, primary database nodes, services without retry logic in their consumers.

---

### Section 4: Cost Allocation Tagging and FinOps Integration (2 minutes)

**Tagging strategy**:
```
aws:
  tags:
    slo-tier: mission-critical | standard | best-effort
    environment: production | staging | dev
    service: checkout | payment | auth | job-processor
    cost-center: engineering | data | platform
```

**Cost Explorer views by SLO tier**: 
- `mission-critical` services: full multi-AZ, on-demand, rightsized but with generous headroom
- `standard` services: multi-AZ, Savings Plans committed, moderately rightsized
- `best-effort` services: Spot-eligible, aggressively rightsized, auto-shutdown in non-prod

**The cost-reliability tradeoff framework**:
```
cost_per_nine = monthly_cost / (nines_of_availability - 2)

Example:
  Single-AZ service: $500/mo at 99.5% = $1000 per 9
  Multi-AZ service:  $1000/mo at 99.99% = $500 per 9

Multi-AZ is CHEAPER per 9 of availability delivered.
This is the business case for reliability investment.
```

---

### Key Takeaways

1. **USE methodology works on cost** — the same utilization metrics that warn of performance issues also identify over-provisioning
2. **Cost anomalies are operational incidents** — wire Cost Anomaly Detection to your same incident workflow
3. **Spot + on-demand baseline** is the safe pattern — never use Spot below your SLO-required minimum capacity
4. **Tag by SLO tier** — makes the reliability-cost tradeoff quantifiable and governance-able
5. **Cost per nine** is a better metric than absolute cost — it frames cost as a function of delivered reliability value

---

## Interactive Tool: AWS Cost Efficiency Analyzer

**Tool name**: `aws-cost-efficiency-analyzer.html`  
**Purpose**: Analyze workload utilization and generate rightsizing recommendations with SLO protection

**Inputs**:
- Service name
- Current instance type (select from common ECS/EC2 configs)
- Average CPU utilization (%)
- Peak (p99) CPU utilization (%)
- Average memory utilization (%)
- SLO tier (mission-critical / standard / best-effort)
- Current monthly cost ($)

**Outputs**:
- Rightsizing recommendation (specific instance type)
- Projected monthly savings ($)
- Spot eligibility assessment
- Required on-demand baseline for SLO protection
- Risk level (low/medium/high)
- Compute Optimizer equivalent recommendation

---

## Technical Validation Requirements

1. **AWS Compute Optimizer**: Available for EC2, ECS, Lambda, EBS — verify current service coverage
2. **Fargate Spot grace period**: 120-second interruption notice — verify current behavior
3. **Cost Anomaly Detection thresholds**: `ANOMALY_TOTAL_IMPACT_ABSOLUTE` is a valid threshold expression key
4. **Savings Plans types**: Compute Savings Plans (most flexible), EC2 Instance Savings Plans — verify discount percentages
5. **CloudWatch metrics for rightsizing**: `ECSServiceAverageCPUUtilization`, `ECSServiceAverageMemoryUtilization` in `AWS/ECS` namespace — verify exact metric names
