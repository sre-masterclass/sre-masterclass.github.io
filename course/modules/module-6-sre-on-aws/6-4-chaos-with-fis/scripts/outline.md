# Module 6.4: Chaos Engineering with AWS FIS — Content Outline

## Script Configuration
**Template Type**: Hands-On Implementation Template  
**Duration**: 10–14 minutes  
**Audience**: SREs implementing production chaos engineering programs on AWS  
**Prerequisites**: Module 4.3 (Chaos Engineering Integration) + Entropy Engine familiarity  
**Learning Objectives**:
1. Map existing entropy-engine scenarios to equivalent AWS FIS experiment actions
2. Create FIS experiment templates with CloudWatch stop conditions that mirror the safety boundaries used in the Entropy Engine
3. Design a complete GameDay experiment: hypothesis → steady-state baseline → FIS experiment → SLO impact analysis
4. Understand FIS resource targeting strategies (tags, ASG instance IDs, ECS task families)
5. Integrate FIS experiments into CI/CD pipelines as pre-production validation gates

---

## Content Structure

### Opening Hook (45 seconds)
**Connection to Module 4.3 and Entropy Engine**: "In Module 4.3, you ran chaos experiments against the course environment using the Entropy Engine. You triggered cpu-stress, network-partition, memory-exhaustion. You observed how those scenarios impacted the SLOs you defined in Module 2. Now let's do exactly the same thing — but in AWS, with AWS Fault Injection Simulator. Same chaos science. Same hypothesis-driven methodology. Same SLO impact analysis. Different execution surface."

**Key differentiator**: FIS is not more powerful than the Entropy Engine — it's safer and more auditable for production environments. Every experiment is logged in CloudTrail. Every experiment has mandatory stop conditions. You can't accidentally run an experiment without safeguards.

---

### Section 1: Entropy Engine → FIS Action Mapping (3 minutes)

**Direct mapping from entropy-engine/scenarios/*.yml to FIS action types**:

| Entropy Engine Scenario | Entropy Parameter | FIS Action Type | FIS Resource Type |
|------------------------|------------------|-----------------|------------------|
| `cpu-stress.yml` | CPU burn, 80% utilization | `aws:ssm:send-command` (stress-ng tool) | EC2 instances or ECS task hosts |
| `memory-exhaustion.yml` | Memory leak, gradual allocation | `aws:ssm:send-command` (stress-ng --vm) | EC2 instances |
| `network-partition.yml` | Block traffic between services | `aws:network:disrupt-connectivity` | EC2/ENI |
| `cascading-failure.yml` | Multi-service degradation | FIS multi-action experiment (sequential) | Multiple ECS services |
| `deployment-failure.yml` | Service crash/restart | `aws:ecs:stop-task` | ECS tasks |
| `db-connection-exhaustion.yml` | DB connection pool pressure | `aws:rds:failover-db-cluster` | RDS cluster |
| `5-minute-latency-spike.yml` | Controlled latency injection | `aws:ssm:send-command` (tc netem) | EC2 instances |

**The conceptual continuity**: The FIS experiment template is equivalent to the entropy-engine scenario YAML. Both define a target, an action, a duration, and success/failure criteria. The difference is FIS enforces stop conditions as a first-class concept.

---

### Section 2: FIS Experiment Template Structure (3–4 minutes)

**Anatomy of an FIS experiment template** (maps to entropy engine scenario YAML structure):

```json
{
  "description": "CPU stress on checkout service ECS tasks — mirrors cpu-stress.yml entropy scenario",
  "targets": {
    "checkout-tasks": {
      "resourceType": "aws:ecs:task",
      "resourceTags": {
        "service": "checkout-api",
        "environment": "production"
      },
      "selectionMode": "PERCENT(30)"
    }
  },
  "actions": {
    "cpu-stress": {
      "actionId": "aws:ssm:send-command",
      "description": "Inject 80% CPU stress for 5 minutes — equivalent to cpu-stress.yml CRITICAL level",
      "parameters": {
        "documentArn": "arn:aws:ssm:us-east-1::document/AWSFIS-Run-CPU-Stress",
        "documentParameters": "{\"DurationSeconds\": \"300\", \"CPU\": \"0\", \"InstallDependencies\": \"True\"}",
        "duration": "PT5M"
      },
      "targets": {"Tasks": "checkout-tasks"}
    }
  },
  "stopConditions": [
    {
      "source": "aws:cloudwatch:alarm",
      "value": "arn:aws:cloudwatch:us-east-1:123456789:alarm/checkout-slo-critical-breach"
    }
  ],
  "roleArn": "arn:aws:iam::123456789:role/FISExperimentRole",
  "tags": {
    "GameDay": "2026-05",
    "Module": "6.4-chaos-fis",
    "SafetyLevel": "production-approved"
  }
}
```

**Key structural elements**:

1. **`targets`** — who gets chaos injected. Use `PERCENT(30)` for partial targeting, never `ALL` for initial experiments. This is the blast radius control that Module 4.3 described.

2. **`stopConditions`** — this is the critical difference from the Entropy Engine's manual stop. FIS automatically halts the experiment if the CloudWatch alarm fires. Wire this to your SLO breach alarm — the same alarm you created in Lesson 6.2. If the experiment causes a real SLO violation, FIS stops itself.

3. **`selectionMode`** — controls which targets in the specified resource set receive the chaos injection:
   - `ALL` — inject into every matching resource (dangerous in production)
   - `COUNT(n)` — inject into exactly n resources
   - `PERCENT(n)` — inject into n% of matching resources (recommended)

---

### Section 3: Designing a GameDay Experiment (3 minutes)

**The scientific method applied to chaos** (same framework from Module 4.3):

**Step 1: Define the hypothesis**
```yaml
# FIS experiment hypothesis (comment in template description)
hypothesis:
  steady_state: "Checkout API p99 latency < 500ms, error rate < 0.1%"
  action: "Inject CPU stress at 80% utilization on 30% of checkout service tasks"
  prediction: "ALB error rate increases < 1%, latency p99 increases to 800-1200ms range"
  abort_condition: "Error rate exceeds 5% OR latency p99 exceeds 3000ms"
```

**Step 2: Establish steady-state baseline**
```bash
# Before starting the FIS experiment, verify baseline from CloudWatch
aws cloudwatch get-metric-statistics \
  --namespace AWS/ApplicationELB \
  --metric-name TargetResponseTime \
  --extended-statistics p99 \
  --dimensions Name=TargetGroup,Value=targetgroup/checkout-api/abc123 \
  --start-time $(date -u -d '15 minutes ago' +%Y-%m-%dT%H:%M:%SZ) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%SZ) \
  --period 300

# Baseline must be healthy before starting. If it's not healthy, don't inject chaos.
```

**Step 3: Run the experiment**
```bash
# Start FIS experiment
EXPERIMENT_ID=$(aws fis start-experiment \
  --experiment-template-id EXTabc123 \
  --query 'experiment.id' --output text)

echo "Experiment $EXPERIMENT_ID started"
echo "Watch: https://console.aws.amazon.com/fis/home#/experiments/$EXPERIMENT_ID"
```

**Step 4: Observe and record**
- CloudWatch dashboard shows real-time SLO metrics during experiment
- X-Ray Service Map shows which downstream calls are affected
- Error budget consumption counter tracks how many minutes of budget the experiment used

**Step 5: Analyze results**
```bash
# Get experiment result
aws fis get-experiment --id $EXPERIMENT_ID \
  --query 'experiment.{state: state, stopConditions: stopConditions, startTime: startTime, endTime: endTime}'

# Calculate error budget consumed by the experiment
# (Use CloudWatch Metric Math: sum of 5xx counts during experiment window / total requests)
```

---

### Section 4: FIS in CI/CD Pipeline (2 minutes)

**Connection to Module 5** (SRE in CI/CD): Running FIS experiments in staging as a pre-production gate.

**GitHub Actions integration**:
```yaml
name: Pre-Production Chaos Validation

on:
  workflow_dispatch:
    inputs:
      environment:
        description: 'Target environment (staging only)'
        default: 'staging'

jobs:
  chaos-validation:
    runs-on: ubuntu-latest
    steps:
      - name: Verify steady state before chaos
        run: |
          LATENCY=$(aws cloudwatch get-metric-statistics \
            --namespace AWS/ApplicationELB \
            --metric-name TargetResponseTime \
            --extended-statistics p99 \
            --period 300 --statistics-values \
            | jq '.Datapoints[0].ExtendedStatistics.p99')
          if (( $(echo "$LATENCY > 0.5" | bc -l) )); then
            echo "System not in steady state. Aborting chaos experiment."
            exit 1
          fi

      - name: Run FIS CPU stress experiment (staging)
        id: fis-experiment
        run: |
          EXPERIMENT_ID=$(aws fis start-experiment \
            --experiment-template-id ${{ vars.FIS_CPU_STRESS_TEMPLATE_STAGING }} \
            --query 'experiment.id' --output text)
          echo "experiment_id=$EXPERIMENT_ID" >> $GITHUB_OUTPUT
          
          # Wait for experiment to complete (max 10 minutes)
          aws fis wait experiment-stopped --id $EXPERIMENT_ID

      - name: Validate SLO compliance post-chaos
        run: |
          # Check that error budget wasn't significantly consumed
          ./scripts/validate-slo-compliance.sh \
            --start-time "${{ steps.fis-experiment.outputs.start_time }}" \
            --end-time "${{ steps.fis-experiment.outputs.end_time }}"
```

---

### Key Takeaways

1. **Same chaos science, production safeguards** — FIS adds mandatory stop conditions, CloudTrail audit logging, and IAM-based access control to the chaos methodology from Module 4.3
2. **Stop conditions are non-negotiable** — always wire your FIS experiments to the SLO breach alarms from Lesson 6.2; never run FIS experiments without them
3. **Start with PERCENT(10–30)** — blast radius control is more important than experiment coverage in the first runs
4. **Error budget is your experiment budget** — each GameDay experiment consumes some error budget; plan how much you're willing to spend

---

## Interactive Tool: FIS Experiment Builder

**Tool name**: `fis-experiment-builder.html`  
**Purpose**: Build FIS experiment templates visually, with the entropy engine scenario as the starting point

**Inputs**:
- Source scenario (select from entropy-engine scenario YAMLs)
- Target resource type (ECS / EC2 / RDS / Lambda)
- Blast radius (% of matching resources)
- Duration (1–30 minutes)
- Stop condition alarm (select from SLO alarms created in Lesson 6.2)

**Outputs**:
- FIS experiment template JSON (copy-paste ready for AWS CLI or Terraform)
- Hypothesis statement (pre-filled based on scenario + target)
- Pre-experiment checklist
- Estimated error budget consumption
- AWS CLI command to start the experiment

---

## Technical Validation Requirements

1. **FIS action IDs**: All `actionId` values must match current AWS-provided FIS action library (`AWSFIS-Run-CPU-Stress`, etc.)
2. **SSM document names**: Verify `AWSFIS-Run-CPU-Stress` and other SSM documents exist in the target region
3. **FIS target resource types**: `aws:ecs:task`, `aws:ec2:instance`, `aws:rds:cluster` — verify correct resource type strings
4. **`selectionMode` values**: `ALL`, `COUNT(n)`, `PERCENT(n)` — verify format is correct
5. **FIS IAM role requirements**: The experiment role needs `fis:*`, `ssm:SendCommand`, `ecs:StopTask` — verify minimum required permissions
6. **`aws fis wait` subcommand**: Verify `experiment-stopped` is the correct wait condition name
