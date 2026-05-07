# Module 6.3: Reliability Architecture Patterns on AWS — Content Outline

## Script Configuration
**Template Type**: Technical Deep-Dive Template  
**Duration**: 10–14 minutes  
**Audience**: SREs and architects designing reliable AWS systems  
**Prerequisites**: Module 1.5 (Monitoring Architecture Design) + Lesson 6.1  
**Learning Objectives**:
1. Design multi-AZ architectures with explicit availability SLO targets for each failure domain
2. Configure ALB + Auto Scaling Groups with SLO-aligned health check thresholds
3. Implement Route 53 active-passive and active-active failover tied to CloudWatch health checks
4. Apply the reliability hierarchy: redundancy → health-checking → automatic failover → graceful degradation
5. Quantify the availability contribution of each architectural layer (what each AZ adds to your SLO math)

---

## Content Structure

### Opening Hook (45 seconds)
**Connection to Module 1.5**: "In Module 1.5, we designed a monitoring architecture that could survive infrastructure failures. Today we're going to invert that question: instead of 'how do we monitor a reliable system,' we'll ask 'how do we architect a system that achieves a specific SLO.' The architecture choices directly determine whether your 99.9% SLO is achievable — no amount of alerting can compensate for a single-AZ deployment."

**Key framing**: Availability math — what does each architectural layer contribute?

---

### Section 1: Availability Math — Architecture as SLO Determinism (3 minutes)

**The fundamental equation**: Your SLO target constrains your architecture. Architecture isn't decoration — it's a mathematical commitment.

**Single-AZ analysis**:
```
Single EC2 instance availability: ~99.5% (AWS SLA)
Downtime per year: 99.5% → 43.8 hours
Monthly downtime: 3.6 hours

Can you meet a 99.9% SLO (4.38 hr/year budget) with a single EC2? No.
The infrastructure itself consumes more than the entire error budget.
```

**Multi-AZ analysis**:
```
Two independent AZs, each 99.5% available:
Combined unavailability = 0.5% × 0.5% = 0.0025%
Combined availability = 99.9975%

This gives you:
  Monthly downtime budget: ~1.3 minutes
  Annual downtime budget: ~13 minutes

This exceeds 99.99% — more than enough headroom for your application-layer errors.
```

**The lesson**: Before your first line of application code, your architecture either supports or defeats your SLO. Start with the math.

**AWS Availability Zone independence**: AZs within a region are engineered to be independent failure domains — separate power, cooling, networking. They are not geographically adjacent (typically 10–100km apart within a metro area). This independence is what makes the probability multiplication valid.

---

### Section 2: ALB + Auto Scaling — The Availability Backbone (3–4 minutes)

**Application Load Balancer as your first reliability layer**:

**ALB health checks** — the connection between AWS infrastructure and SRE health:

```json
{
  "HealthCheckProtocol": "HTTP",
  "HealthCheckPath": "/health/ready",
  "HealthCheckIntervalSeconds": 15,
  "HealthyThresholdCount": 2,
  "UnhealthyThresholdCount": 3,
  "HealthCheckTimeoutSeconds": 5,
  "Matcher": {"HttpCode": "200"}
}
```

**Critical design decisions**:
1. **`/health/ready` vs `/health/live`**: Use a readiness probe for ALB health checks — not liveness. The readiness probe should validate that the service can serve traffic (database connected, cache warm, dependencies reachable). A liveness probe just confirms the process is running.

2. **Threshold math**: `UnhealthyThresholdCount: 3` + `HealthCheckIntervalSeconds: 15` = 45 seconds to deregister a failed instance. During this window, ~25% of requests to that instance will fail. Factor this into your error budget.

3. **Deregistration delay**: ALB waits `DeregistrationDelay.TimeoutSeconds` (default 300s) before stopping traffic to a deregistering target. Reduce to 30–60s for services with short-lived connections to reduce deployment blast radius.

**Auto Scaling Group integration**:
```yaml
# SLO-aligned Auto Scaling policy
ScalingPolicy:
  PolicyType: TargetTrackingScaling
  TargetTrackingConfiguration:
    # Scale based on ALB request count per target — keep latency in SLO range
    CustomizedMetricSpecification:
      Namespace: AWS/ApplicationELB
      MetricName: RequestCountPerTarget
      Dimensions:
        - Name: TargetGroup
          Value: !GetAtt CheckoutTargetGroup.TargetGroupFullName
      Statistic: Average
    TargetValue: 1000.0  # requests/minute/instance — set based on load testing
    ScaleInCooldown: 300
    ScaleOutCooldown: 60  # Scale out faster than scale in (asymmetric)
```

**The asymmetry principle**: Scale out fast, scale in slow. False positives on scale-out cost money. False negatives on scale-in cost availability. For systems with SLOs, the right callibration is always faster scale-out.

---

### Section 3: Route 53 Health Checks and DNS Failover (3–4 minutes)

**Two patterns** for cross-AZ and cross-region reliability:

#### Pattern 1: Active-Passive (Warm Standby)
```
Primary Region (us-east-1): ALB → ECS Service → RDS Primary
                ↓ (Route 53 health check monitors primary endpoint)
Secondary Region (us-west-2): ALB → ECS Service (minimal capacity) → RDS Read Replica

Failover: If Route 53 health check fails 3 consecutive times (90s),
          DNS record switches from primary to secondary
          TTL: 60 seconds → total failover time: ~2.5 minutes
```

**Route 53 health check configuration**:
```json
{
  "HealthCheckConfig": {
    "IPAddress": "",
    "FullyQualifiedDomainName": "api.checkout.example.com",
    "Type": "HTTPS",
    "ResourcePath": "/health/ready",
    "Port": 443,
    "RequestInterval": 30,
    "FailureThreshold": 3,
    "EnableSNI": true,
    "Regions": ["us-east-1", "us-west-2", "eu-west-1"]
  }
}
```
**Important**: Route 53 health checks are global — they test from multiple AWS regions to avoid false positives from regional network issues.

#### Pattern 2: Active-Active (Multi-Region)
```
Route 53 weighted routing:
  us-east-1: weight 50 → ALB → ECS → RDS Aurora Global (primary)
  us-west-2: weight 50 → ALB → ECS → RDS Aurora Global (replica)

Write operations: Always route to us-east-1 (primary Aurora write endpoint)
Read operations: Route to nearest region (Aurora read replica)
```

**When to use each pattern**:

| Pattern | RTO | RPO | Cost | Complexity | Use When |
|---------|-----|-----|------|-----------|----------|
| Single AZ | Minutes | Minutes | Low | Low | Dev/test only |
| Multi-AZ | Seconds | Near-zero | Medium | Low | Most production SLOs ≤ 99.9% |
| Active-Passive | 2–5 min | < 1 min | Medium-High | Medium | Disaster recovery, 99.95% SLO |
| Active-Active | < 1 min | Near-zero | High | High | 99.99%+ SLO, global customers |

---

### Section 4: RDS Multi-AZ and the Database Reliability Layer (2 minutes)

**The database is almost always the reliability bottleneck** — stateful services can't scale as freely as stateless ones.

**RDS Multi-AZ deployment**:
- Synchronous replication from primary to standby (same region, different AZ)
- Automatic failover in ~60–120 seconds for most instance types
- Aurora reduces this to ~30 seconds with a cluster endpoint

**Aurora Global Database** (for active-active patterns):
- Replication lag: typically < 1 second across regions
- This means your RPO for a regional failure is < 1 second — suitable for financial SLOs
- Write forwarding: reads in replica regions can write transparently (Aurora MySQL 8.0+)

**SLO impact of database failover**:
```
RDS failover window: ~90 seconds
Applications with connection pooling: may see 5xx errors during reconnect
Error budget consumption during failover:
  = 90 seconds / (30 days × 86400 seconds) × 100%
  = 90 / 2,592,000 × 100%
  = 0.0035% of monthly budget consumed per failover event

For a 99.9% SLO (0.1% budget): one RDS failover consumes 3.5% of your monthly error budget
This is important context for deciding when to trigger planned failovers.
```

---

### Key Takeaways

1. **Architecture is an SLO commitment** — multi-AZ isn't a "best practice," it's a mathematical requirement for most SLO targets
2. **Layer your reliability** — ALB health checks → ASG scaling → Route 53 failover → multi-region; each layer handles a different failure class
3. **Health check design matters** — the difference between `/health/ready` and `/health/live` in your ALB target group determines how quickly bad instances drain
4. **Know your RTO/RPO per layer** — write these down; they're inputs to your SLO budget, not just architecture diagrams

---

## Interactive Tool: Multi-AZ Reliability Simulator

**Tool name**: `multi-az-reliability-simulator.html`  
**Purpose**: Students configure an architecture and see both the theoretical availability math and the simulated SLO impact of AZ failures

**Inputs**:
- Architecture pattern (Single-AZ / Multi-AZ / Active-Passive / Active-Active)
- Service type (Stateless HTTP / Stateful with DB / Queue-based)
- Instance count per AZ
- Health check configuration (interval, threshold, timeout)
- RDS configuration (Single-AZ / Multi-AZ / Aurora Global)

**Outputs**:
- Theoretical availability calculation (showing the probability math)
- Monthly error budget consumed by architecture-layer failures
- Failure scenario simulator: "AZ-1 fails" → shows which requests fail and for how long
- CloudFormation snippet for the configured architecture
- SLO achievability assessment (green/yellow/red for common SLO targets)

---

## Technical Validation Requirements

1. **AZ availability math**: Verify independence assumption and multiplication formula is documented correctly
2. **ALB health check parameters**: All JSON field names must match current ALB API
3. **Route 53 health check regions**: Confirm "Regions" field and valid region values
4. **RDS failover times**: 60–120 seconds for Multi-AZ, ~30 seconds for Aurora — verify against current AWS SLAs
5. **Aurora Global replication lag**: Confirm < 1 second typical replication lag claim
6. **ASG policy JSON structure**: Verify TargetTrackingScalingConfiguration field names match current CloudFormation/API

---

## Production Notes
- **Opening visual**: Animate availability math — start with single EC2, watch error budget get consumed by infrastructure failures alone
- **Section 2 demo**: Show the ALB health check tab in console, highlight the readiness endpoint design decision
- **Entropy Engine connection**: Use `network-partition.yml` scenario to demonstrate how single-AZ architectures fail when the network between services is disrupted
- **Cost callout**: Multi-AZ deployments roughly double compute + data transfer costs — mention this explicitly with rough numbers
