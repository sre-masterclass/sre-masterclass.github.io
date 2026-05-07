---
layout: lesson
title: "Cloud Cost Optimization for SREs"
description: "Cost overruns are a reliability problem with a dollar sign. USE methodology applied to cloud spend, rightsizing with SLO protection, and AWS Cost Anomaly Detection as your cost incident alerting system."
module_number: 6
lesson_number: 7
module_id: module-6
lesson_id: 6-7-cost-optimization
module_title: "SRE on AWS"
module_color: "#f97316"
prev_lesson: /modules/module-6/6-6-resilience-hub/
next_lesson: /modules/
---

## What this lesson covers

Cloud cost overruns are one of the most common operational crises in production AWS environments — and yet most SRE programs treat cost as someone else's problem. This lesson makes the case that cost optimization is an SRE responsibility, and gives you the specific AWS tools and practices to own it.

The core argument: **over-provisioned infrastructure is a reliability antipattern**. It means your utilization signals are meaningless (how can USE methodology warn you of saturation if you're running at 5% CPU?), your scaling triggers are miscalibrated, and your cost is 3–10× higher than it needs to be. Good cost engineering and good reliability engineering are the same discipline applied to different constraints.

---

## The USE methodology applied to cost

In Module 1.1, you learned USE — Utilization, Saturation, Errors — as a resource monitoring framework. The same lens applies directly to cost optimization:

| Resource | Utilization Signal | Saturation Signal | Cost Optimization Action |
|----------|-------------------|------------------|--------------------------|
| EC2/ECS CPU | `CPUUtilization` avg < 20% | `CPUUtilization` p95 > 80% | Rightsize instance type |
| EC2/ECS Memory | `MemoryUtilization` avg < 30% | OOM events | Rightsize memory allocation |
| RDS storage | `FreeStorageSpace` > 70% | `StorageFullPercent` | Reduce allocated storage |
| RDS compute | `CPUUtilization` avg < 15% | `DatabaseConnections` near max | Downsize instance class |
| Data transfer | Egress costs dominating | N/A | Move to same-AZ or VPC endpoints |

**The SLO protection rule**: never rightsize below the p99 utilization baseline established during load testing. Your SLO requires headroom — rightsizing to zero headroom is how you trade a cost problem for an availability problem.

---

## AWS Cost Anomaly Detection — cost as an incident

AWS Cost Anomaly Detection applies machine learning to your cost patterns and fires an alert when spend deviates from the expected baseline — the same pattern as SLO burn rate alerting, but for dollars instead of error rates.

**Setup**: Create a monitor in Cost Anomaly Detection for each service or cost allocation tag. Define an alert threshold (e.g., "alert if daily cost exceeds $50 over expected"). Wire alerts to SNS — the same SNS topic that handles operational alerts.

**Why this matters for SREs**: A cost anomaly is almost always a symptom of an operational issue:
- Sudden EC2 cost spike → runaway Auto Scaling due to a stuck health check
- Lambda invocation cost spike → infinite retry loop from a broken event source
- Data transfer cost spike → misconfigured logging writing to cross-AZ endpoints
- ECS task count spike → deployment that failed to roll back, doubling capacity

Treating cost anomalies as incidents — with the same detection → triage → remediation → postmortem cycle from Module 4.2 — catches these patterns before they become budget crises.

---

## Rightsizing with SLO protection

**The rightsizing workflow**:

1. **Establish utilization baseline**: Use CloudWatch metrics over a 30-day window (covering weekend + weekday + end-of-month patterns) to get p50, p90, p99 CPU and memory utilization per service
2. **Calculate headroom requirement**: Your SLO requires the system to handle traffic spikes without degradation. Add headroom = (peak_utilization / avg_utilization) × 1.2 safety factor
3. **Identify rightsizing candidates**: Services where `p99_utilization / instance_capacity < 50%` are over-provisioned
4. **Use AWS Compute Optimizer**: Automatically generates rightsizing recommendations with projected savings and risk assessment
5. **Validate with load test**: Before applying recommendation, run a load test at 2× normal traffic and confirm the new instance type's p99 latency meets your SLO threshold
6. **Apply and monitor**: Change instance type, watch SLO dashboard for 24 hours, validate no regression

**AWS Compute Optimizer** analyzes 14 days of CloudWatch metrics and recommends optimal EC2, ECS, and Lambda configurations. Integrate its findings into your quarterly architecture reviews.

---

## Spot instances, Savings Plans, and SLO compatibility

**Savings Plans**: 1–3 year commit to a compute spend level in exchange for up to 72% discount. No change to your architecture. The SLO risk is low — Savings Plans apply to on-demand instances you're already running. Start here.

**Spot instances**: Up to 90% cheaper than on-demand, but AWS can reclaim them with 2-minute notice. SLO-compatible patterns:

- **Stateless, fault-tolerant workloads**: Background job processors (like the Go service in the course environment) handle Spot interruption naturally — the job just gets retried by another worker
- **ECS Spot capacity providers**: Configure ECS to use Spot for worker capacity with on-demand as fallback. If Spot interruption occurs, tasks migrate to on-demand automatically
- **Never use Spot for**: Primary database instances, singleton stateful services, anything without retry logic

**SLO protection for Spot**: Set your Auto Scaling group's on-demand base capacity to cover your minimum required capacity at your SLO target. Use Spot only for the surge capacity above that baseline.

---

## Cost allocation tagging by SLO tier

The SLO tier framework from Module 2.7 maps directly to cost allocation:

```
Tag: slo-tier = mission-critical   → invest in multi-AZ, on-demand, higher specs
Tag: slo-tier = standard           → multi-AZ but moderate specs, some Savings Plans
Tag: slo-tier = best-effort        → Spot-eligible, aggressive rightsizing
Tag: environment = production      → full cost allocation
Tag: environment = staging         → auto-shutdown schedules, minimal specs
```

With consistent tagging, AWS Cost Explorer shows you exactly how much each SLO tier costs — and where the cost-reliability tradeoff is off balance. If your `best-effort` tier is consuming 60% of your budget, that's a design problem.

---

## AWS Budgets and automated governance

**AWS Budgets** let you define spending thresholds and trigger automated actions:

- `Budget action: Deny IAM policy` — block new resource creation if monthly spend exceeds threshold
- `Budget action: SNS alert` — same as your SLO alerts but for cost burn rate
- `Budget alert: 80% of monthly budget used by day 20` — indicates spend is running hot; investigate early

**The cost burn rate mental model**: A $10,000 monthly budget is like a 10,000-unit error budget. If you've spent $8,000 by day 20, you're burning budget at 1.2× the sustainable rate. The same multi-window burn rate intuition from Module 2.4 applies.

---

## FinOps and SRE: The interface

The FinOps discipline and SRE share the same fundamental question: "Is this resource allocation efficient and sustainable?" The difference is the metric — dollars vs error rate.

**Where they intersect in practice**:
- **Capacity planning** (Module 2.8) is the same as cost forecasting — both require predicting future load
- **SLO tiers** define the reliability investment; FinOps enforces the cost ceiling for each tier
- **Error budgets** and **cost budgets** are both finite resources that require active governance
- **Toil** that drives up operational cost (extra on-call hours, manual scaling operations) is the same toil that SRE programs eliminate

The maturity model: teams that have both SRE and FinOps practices share the same data (utilization metrics, SLO compliance) and make joint decisions about the reliability-cost tradeoff explicitly, rather than reactively.

---

## Interactive tool

<a href="/modules/module-6/6-7-interactive/aws-cost-efficiency-analyzer.html" style="display: inline-flex; align-items: center; gap: 8px; padding: 10px 20px; background: rgba(249,115,22,0.1); border: 1px solid #f97316; border-radius: 8px; text-decoration: none; color: #f97316; font-weight: 600; font-size: 0.9rem;">
  💰 AWS Cost Efficiency Analyzer →
</a>

Input your workload profile — instance types, utilization percentages, SLO tier, and current monthly spend. Get rightsizing recommendations with projected savings, Spot eligibility assessment, and the minimum on-demand baseline required to protect your SLO.

---

## Course complete

You've built the complete SRE engineering discipline.

From Module 0's business case and organizational models, through Module 1's monitoring foundations, Module 2's SLO mathematics, Module 3's advanced monitoring, Module 4's incident response, Module 5's CI/CD integration, to Module 6's AWS production implementation — including the cost engineering that makes reliability sustainable.

The question at the start of this course was: what does it actually take to run software reliably? You now have the full answer — not as theory, but as a working system you've built, tested, broken on purpose, and optimized for cost.

<div style="margin-top: 28px;">
  <a href="/modules/" style="background: linear-gradient(135deg, #f97316, #ea580c); color: white; display: inline-flex; align-items: center; gap: 8px; padding: 10px 22px; border-radius: 9999px; text-decoration: none; font-weight: 600;">
    View All Modules →
  </a>
</div>
