---
layout: lesson
title: "Defining SLOs on AWS Services"
description: "The Module 2 SLO math in CloudWatch-native syntax — from ALB metrics to Composite Alarms implementing multi-window burn rate alerting."
module_number: 6
lesson_number: 2
module_id: module-6
lesson_id: 6-2-slos-on-aws
module_title: "SRE on AWS"
module_color: "#f97316"
prev_lesson: /modules/module-6/6-1-aws-observability/
next_lesson: /modules/module-6/6-3-reliability-architecture/
---

## What this lesson covers

In Module 2, you defined SLOs and implemented them in Prometheus. The error budget math, burn rate formulas, and multi-window alerting strategy are all identical on AWS. The query language changes. This lesson is the translation guide.

---

## SLI sources on AWS

The four SLI categories from Module 2.3, mapped to AWS-native data sources:

| SLI Category | Module 2 (Prometheus) | AWS Implementation |
|-------------|----------------------|-------------------|
| **Availability** | `rate(errors[5m]) / rate(requests[5m])` | ALB `HTTPCode_Target_5XX_Count / RequestCount` (Metric Math) |
| **Latency** | `histogram_quantile(0.99, ...)` | ALB `TargetResponseTime` with `ExtendedStatistic: p99` |
| **Throughput** | `rate(jobs_processed_total[1m])` | SQS `ApproximateAgeOfOldestMessage` |
| **Freshness** | Custom Prometheus metric | CloudWatch Synthetics canary last-success timestamp |

**ALB p99 latency** is particularly well-suited for AWS SLOs: ALB natively computes percentile statistics, so you don't need to configure histogram buckets or write `histogram_quantile` queries.

---

## CloudWatch Metric Math for availability SLI

```
# Same math as Prometheus, different syntax
availability = (1 - (m2 / m1)) * 100

Where:
  m1 = AWS/ApplicationELB:RequestCount [SUM, 5min]
  m2 = AWS/ApplicationELB:HTTPCode_Target_5XX_Count [SUM, 5min]

Alarm threshold: 99.9 (your SLO target)
ComparisonOperator: LessThanThreshold
```

**Important**: CloudWatch Metric Math returns `null` (not 0) when the denominator is zero (no traffic). Alarms on null metrics enter `INSUFFICIENT_DATA` state — this is correct behavior during zero-traffic periods.

---

## CloudWatch Synthetics — black-box SLIs

CloudWatch Synthetics runs canary scripts inside your VPC on a schedule. This is the managed implementation of the black-box monitoring pattern from Module 1.3.

**Best practice**: Add an `X-Synthetics-Canary: true` header to synthetic requests so you can filter them out of real-user SLI calculations. If you don't do this, synthetic failures pollute your production error rate.

Run every **1 minute** for tight SLO monitoring. At 99.9% availability, your monthly budget is ~43 minutes — a 1-minute canary gives you detection within 1–2 minutes of failure.

---

## Multi-window burn rate alerting in CloudWatch

The burn rate alerting strategy from Module 2.6 maps directly to CloudWatch Composite Alarms:

```json
"AlarmRule": "(ALARM(checkout-fast-burn-1h) AND ALARM(checkout-fast-burn-5m)) OR (ALARM(checkout-slow-burn-6h) AND ALARM(checkout-slow-burn-30m))"
```

**Burn rate thresholds** (for 99.9% SLO):
- Fast burn: **14.4×** — budget exhausted in < 2 hours → page immediately
- Slow burn: **6×** — budget exhausted in < 5 days → ticket + monitor

**Composite Alarm action suppression**: Child alarm actions are suppressed when the Composite Alarm is in ALARM state. Wire your SNS notification to the Composite Alarm only — not to individual child alarms. This prevents alert storms.

---

## Interactive tool

<a href="/modules/module-6/6-2-interactive/cloudwatch-slo-calculator.html" style="display: inline-flex; align-items: center; gap: 8px; padding: 10px 20px; background: rgba(249,115,22,0.1); border: 1px solid #f97316; border-radius: 8px; text-decoration: none; color: #f97316; font-weight: 600; font-size: 0.9rem;">
  🎯 CloudWatch SLO Calculator →
</a>

Enter your SLO target and service type. Get the Metric Math expressions, burn rate alarm thresholds, and Composite Alarm configuration — copy-paste ready.

---

## Key takeaways

1. **Same math, different syntax** — CloudWatch Metric Math is PromQL's equivalent for AWS
2. **ALB p99 is your latency SLI** — no histogram configuration needed
3. **Composite Alarms = multi-window burn rate** — exact Module 2.6 pattern in CloudWatch
4. **Synthetics = black-box SLIs** — runs inside your VPC, tests internal endpoints

<div style="margin-top: 28px; display: flex; gap: 12px;">
  <a href="/modules/module-6/6-3-reliability-architecture/" style="background: linear-gradient(135deg, #f97316, #ea580c); color: white; display: inline-flex; align-items: center; gap: 8px; padding: 10px 22px; border-radius: 9999px; text-decoration: none; font-weight: 600;">
    Next: 6.3 — Reliability Architecture →
  </a>
</div>
