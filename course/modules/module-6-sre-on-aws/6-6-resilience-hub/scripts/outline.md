# Module 6.6: AWS Resilience Hub & Operational Maturity — Content Outline

## Script Configuration
**Template Type**: Incident Response Scenario Template  
**Duration**: 10–14 minutes  
**Audience**: SREs and platform engineers operationalizing AWS reliability programs  
**Prerequisites**: All previous Module 6 lessons + Module 4.2 (Incident Response Workflows)  
**Learning Objectives**:
1. Use AWS Resilience Hub to assess the RTO/RPO of an existing architecture against defined targets
2. Interpret a Resilience Hub assessment report and prioritize recommendations by SLO impact
3. Build automated runbook documents in AWS Systems Manager that map to the incident response workflows from Module 4.2
4. Configure AWS Systems Manager OpsCenter to aggregate operational issues from CloudWatch, FIS experiments, and application alarms
5. Design the complete "alarm fires → runbook executes → incident resolved" automation chain

---

## Content Structure

### Opening Hook (45 seconds)
**Module 6 synthesis**: "You've now built the full AWS SRE stack. Observability in Lesson 6.1. SLOs in 6.2. Resilient architecture in 6.3. Chaos engineering in 6.4. Reliable deployments in 6.5. This final lesson is about operationalizing all of that — making sure that when something goes wrong, the response is automated, auditable, and consistent. And we'll use AWS Resilience Hub to get an objective assessment of how resilient your architecture actually is."

**Connection to Module 4.2**: The incident response workflows from Module 4.2 — detection, triage, remediation, postmortem — map directly to Systems Manager OpsCenter + Automation runbooks.

---

### Section 1: AWS Resilience Hub Assessment (3–4 minutes)

**What Resilience Hub does**: It analyzes your application's architecture (from CloudFormation stacks, Terraform state, or AppRegistry) and computes the theoretical RTO and RPO across three disruption types:
- Software (application failure, deployment failure)
- Infrastructure (AZ failure, region failure)
- Availability Zone (single AZ unavailability)

**Assessment workflow**:
1. Define application in Resilience Hub (import from CloudFormation or AppRegistry)
2. Set RTO/RPO policy targets (e.g., RTO: 1 hour, RPO: 10 minutes for a "Mission Critical" app)
3. Run assessment → Resilience Hub returns a **Resilience Score (0–100)** and a prioritized recommendation list

**Example assessment output** for a single-AZ deployment:
```
Application: checkout-service
Resilience Score: 42/100

Disruption: Software
  Current RTO: 15 minutes (auto-recovery via ECS task restart)
  Target RTO:  5 minutes
  Status: ❌ Does not meet target

Disruption: Infrastructure (AZ failure)
  Current RTO: No recovery (single AZ)
  Target RTO:  5 minutes
  Status: ❌ Does not meet target

Disruption: Infrastructure (AZ failure) — after fix
  Current RTO: 90 seconds (after implementing Multi-AZ from Lesson 6.3)
  Target RTO:  5 minutes
  Status: ✅ Meets target

Top Recommendations:
  1. Deploy ECS service across multiple AZs [Critical] — Score impact: +35 points
  2. Enable RDS Multi-AZ [High] — Score impact: +12 points
  3. Configure ALB health check timeout < 5s [Medium] — Score impact: +5 points
```

**Teaching moment**: Resilience Hub makes the connection between architecture decisions (from Lesson 6.3) and quantified RTO/RPO outcomes explicit. It answers the question: "If AZ-1 goes down right now, how long before we're serving traffic again?"

**Resilience policies** (maps to your SLO tiers from Module 2.7):
```json
{
  "policyName": "checkout-production-resilience-policy",
  "tier": "Mission Critical",
  "rtoInSecs": 300,
  "rpoInSecs": 60,
  "estimatedCostTier": "HIGH",
  "dataLocationConstraint": "AnyLocation"
}
```

---

### Section 2: Systems Manager OpsCenter for Incident Aggregation (2–3 minutes)

**Connection to Module 4.2**: OpsCenter is the AWS-native implementation of the "centralized incident triage" concept from Module 4.2. It aggregates OpsItems from multiple sources into a single operational dashboard.

**OpsItem sources**:
- CloudWatch Alarms → auto-create OpsItems when SLO alarms fire
- AWS Health → creates OpsItems for service-level events affecting your resources
- Trusted Advisor → creates OpsItems for security, performance, and cost issues
- FIS experiments → creates OpsItems for experiment start/stop events
- Custom sources via EventBridge rules

**Auto-creating OpsItems from CloudWatch alarms**:
```json
{
  "AlarmActions": [
    "arn:aws:ssm:us-east-1:123456789:opsitem:2#CATEGORY=Availability"
  ],
  "Dimensions": {
    "opsItemSeverity": "2",
    "opsItemCategory": "Availability"
  }
}
```

**OpsItem severity mapping** (aligns with Module 4.1's severity classification):

| Severity | CloudWatch Alarm | Module 4.1 Equivalent | Response SLA |
|----------|-----------------|----------------------|-------------|
| Critical (1) | SLO fast burn rate breach | Sev-1 | 15 minutes |
| High (2) | SLO slow burn rate breach | Sev-2 | 1 hour |
| Medium (3) | Warning threshold exceeded | Sev-3 | 4 hours |
| Low (4) | Informational | Sev-4 | Next business day |

---

### Section 3: SSM Automation Runbooks (3 minutes)

**Connection to Module 4.2**: The runbooks you designed in Module 4.2 become executable AWS Systems Manager Automation documents. Instead of a human reading a Confluence runbook, the system executes it automatically.

**Runbook example: Automatic ECS task restart on high error rate**:
```yaml
# SSM Automation document — checkout-high-error-rate-runbook
schemaVersion: '0.3'
description: 'Automated response to checkout service high error rate'
assumeRole: '{{AutomationAssumeRole}}'
parameters:
  ServiceName:
    type: String
    default: 'checkout-service'
  ClusterName:
    type: String
    default: 'production'
  AutomationAssumeRole:
    type: String

mainSteps:
  - name: CheckCurrentErrorRate
    action: aws:executeAwsApi
    inputs:
      Service: cloudwatch
      Api: GetMetricStatistics
      Namespace: AWS/ApplicationELB
      MetricName: HTTPCode_Target_5XX_Count
      Period: 300
      Statistics: ['Sum']
    outputs:
      - Name: ErrorCount
        Selector: $.Datapoints[0].Sum

  - name: DecideAction
    action: aws:branch
    inputs:
      Choices:
        - NextStep: ForceNewDeployment
          Variable: '{{CheckCurrentErrorRate.ErrorCount}}'
          NumericGreater: 100
        - NextStep: PageOnCall
          Variable: '{{CheckCurrentErrorRate.ErrorCount}}'
          NumericGreater: 50
      Default: LogAndExit

  - name: ForceNewDeployment
    action: aws:executeAwsApi
    inputs:
      Service: ecs
      Api: UpdateService
      cluster: '{{ClusterName}}'
      service: '{{ServiceName}}'
      forceNewDeployment: true
    nextStep: NotifySlack

  - name: PageOnCall
    action: aws:executeAwsApi
    inputs:
      Service: sns
      Api: Publish
      TopicArn: '{{OnCallSNSTopic}}'
      Message: 'CHECKOUT SERVICE ERROR RATE ELEVATED — Auto-remediation attempted. Manual investigation required.'
    nextStep: LogAndExit

  - name: NotifySlack
    action: aws:executeAwsApi
    inputs:
      Service: sns
      Api: Publish
      TopicArn: '{{SlackNotificationTopic}}'
      Message: 'Auto-remediation: Forced new ECS deployment for {{ServiceName}} due to high error rate.'

  - name: LogAndExit
    action: aws:executeScript
    inputs:
      Runtime: python3.8
      Handler: script_handler
      Script: |
        def script_handler(events, context):
          print(f"Runbook completed. Error count: {events.get('ErrorCount', 'unknown')}")
          return {'message': 'Runbook execution complete'}
```

**The automation chain**:
```
CloudWatch Alarm (SLO breach)
    → EventBridge Rule (on ALARM state)
    → SSM Automation (start-automation-execution)
    → Runbook steps execute:
        1. Diagnose (CloudWatch Logs Insights query)
        2. Remediate (force new ECS deployment)
        3. Validate (check if alarm cleared)
        4. Notify (SNS → Slack/PagerDuty)
        5. Create postmortem ticket (Jira/GitHub Issue via Lambda)
```

---

### Section 4: Operational Maturity — The AWS Well-Architected Reliability Pillar (2 minutes)

**Closing the loop**: AWS Resilience Hub scores align with the AWS Well-Architected Framework's Reliability Pillar. Use this as your roadmap for continuous improvement.

**Reliability Pillar key practices** (and their Module 6 implementations):

| Practice | AWS Service | Module 6 Implementation |
|----------|------------|------------------------|
| Monitoring and alarming | CloudWatch | Lesson 6.1 + 6.2 |
| Failure management | FIS + ASG + Route 53 | Lesson 6.3 + 6.4 |
| Test recovery | FIS GameDays | Lesson 6.4 |
| Automated recovery | SSM Automation | Lesson 6.6 |
| Change management | CodeDeploy + Argo | Lesson 6.5 |

**The maturity model** (maps to Module 0.1 organizational maturity concepts):

| Level | Characteristics | Resilience Hub Score |
|-------|----------------|---------------------|
| 1 - Reactive | Manual incident response, single-AZ | 0–30 |
| 2 - Proactive | SLOs defined, multi-AZ, basic alerting | 30–60 |
| 3 - Preventive | Chaos engineering, auto-remediation | 60–80 |
| 4 - Adaptive | Continuous resilience testing, ML-assisted detection | 80–100 |

---

### Incident Scenario: Cascading Failure Investigation

**Scenario**: Payment service error rate spikes → checkout SLO fast burn alarm fires → OpsCenter creates OpsItem → SSM runbook auto-executes

**Walk through each step**:
1. CloudWatch Composite Alarm fires: `checkout-slo-error-budget-burn`
2. EventBridge routes alarm event to SSM Automation execution
3. Runbook: queries X-Ray Service Map → finds payment service is the error source
4. Runbook: checks if payment service has a recent deployment (CodeDeploy API)
5. If yes: trigger auto-rollback via CodeDeploy
6. If no: page on-call via SNS with pre-built Slack message including X-Ray trace link
7. Post-resolution: OpsCenter OpsItem linked to postmortem action items

---

## Interactive Tool: Resilience Hub Score Analyzer

**Tool name**: `resilience-hub-score-analyzer.html`  
**Purpose**: Input your architecture components and receive a simulated Resilience Hub assessment

**Inputs**:
- Compute layer (Single EC2 / Multi-AZ EC2 / ECS Fargate Single-AZ / ECS Fargate Multi-AZ / EKS)
- Database layer (No DB / RDS Single-AZ / RDS Multi-AZ / Aurora / Aurora Global)
- Load balancing (None / ALB Single-AZ / ALB Multi-AZ)
- Recovery automation (None / Auto Scaling / SSM Runbooks / Full automation)
- Chaos testing (Never tested / Annual GameDay / Monthly FIS / Continuous pipeline)

**Outputs**:
- Simulated Resilience Score (0–100) with breakdown by disruption type
- Simulated RTO/RPO for software, AZ, and region failure
- Top 5 recommendations ranked by score impact
- Estimated cost to implement each recommendation
- Well-Architected Reliability Pillar alignment percentage

---

## Technical Validation Requirements

1. **Resilience Hub assessment output fields**: Score range, recommendation severity levels
2. **SSM Automation document schema**: Verify `schemaVersion: '0.3'` is current; validate step `action` types
3. **SSM `aws:branch` action**: Verify `NumericGreater` is a valid comparator
4. **OpsCenter severity values**: 1 (Critical) through 4 (Low) — verify these are correct
5. **CloudWatch Alarm OpsCenter integration**: Verify `arn:aws:ssm:...:opsitem:n#CATEGORY=` ARN format
6. **EventBridge → SSM Automation trigger**: Verify event pattern and target configuration format
