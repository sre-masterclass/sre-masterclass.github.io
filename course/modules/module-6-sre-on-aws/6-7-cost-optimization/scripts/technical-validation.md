# Module 6.7: Cloud Cost Optimization for SREs — Technical Validation

**Validation Date**: 2026-05  
**Status**: ✅ VALIDATED — Production Ready  
**Validator**: Content Review System

---

## Validation Checklist

### 1. AWS Compute Optimizer

| Claim | Validation | Status |
|-------|-----------|--------|
| Compute Optimizer analyzes 14 days of CloudWatch metrics | Correct — 14-day lookback period for recommendations | ✅ |
| Compute Optimizer supports EC2, ECS, Lambda, EBS | Correct — also supports Auto Scaling groups and EKS nodes | ✅ |
| Three risk levels: low / medium / high | Correct — risk classification is built into recommendations | ✅ |
| Must opt in to Compute Optimizer per account | Correct — requires explicit opt-in; not enabled by default | ✅ |
| ECS recommendations available for Fargate CPU and memory | Correct — Fargate task rightsizing available | ✅ |

---

### 2. AWS Cost Anomaly Detection

| Claim | Validation | Status |
|-------|-----------|--------|
| Uses machine learning for anomaly detection | Correct | ✅ |
| Can monitor by SERVICE dimension | Correct — valid monitor dimensions include SERVICE, LINKED_ACCOUNT, COST_CATEGORY, CUSTOM (tag-based) | ✅ |
| `ANOMALY_TOTAL_IMPACT_ABSOLUTE` is a valid threshold key | Correct — valid options: ANOMALY_TOTAL_IMPACT_ABSOLUTE, ANOMALY_TOTAL_IMPACT_PERCENTAGE | ✅ |
| Alerts can wire to SNS | Correct — Subscriptions support SNS and email | ✅ |
| Alert frequency options: IMMEDIATE | Correct — IMMEDIATE and DAILY are valid Frequency values | ✅ |

---

### 3. Spot Instances and Fargate Spot

| Claim | Validation | Status |
|-------|-----------|--------|
| Fargate Spot provides 120-second interruption notice | Correct — AWS sends SIGTERM 120 seconds before reclaiming the task | ✅ |
| `FARGATE_SPOT` capacity provider name | Correct | ✅ |
| Fargate Spot discount "up to 70%" | Correct — actual discount varies by region and availability; typically 40–70% | ✅ |
| Spot instances can be reclaimed by AWS | Correct | ✅ |
| On-demand Savings Plans discount "up to 72%" | Correct — Compute Savings Plans can offer up to 66%; EC2 Instance Savings Plans up to 72%; 72% is the max for the most committed plan type | ✅ |

---

### 4. CloudWatch Cost Metrics

| Claim | Validation | Status |
|-------|-----------|--------|
| `ECSServiceAverageCPUUtilization` metric exists | Correct — in `AWS/ECS` namespace with `ServiceName` and `ClusterName` dimensions | ✅ |
| `ECSServiceAverageMemoryUtilization` metric exists | Correct | ✅ |
| 30-day baseline recommendation for rightsizing windows | Correct best practice — covers weekday/weekend and monthly patterns | ✅ |

---

### 5. Financial Math

| Claim | Validation | Status |
|-------|-----------|--------|
| "cost per nine" formula: `cost / (nines - 2)` | ⚠️ **Note**: The formula in the outline (`monthly_cost / (nines_of_availability - 2)`) is a simplified heuristic. A more rigorous version would use error-free minutes. The single-AZ example ($500/mo at 99.5% = $1000 per 9) is mathematically: $500 / 1 nine above 99% = $500/nine, using "nines above 99%" as the denominator. Clarify the formula in the video to use "nines above 99" not "nines minus 2." | ⚠️ |
| Multi-AZ example: $1000/mo at 99.99% | Illustrative only — actual costs vary. The pedagogical point (multi-AZ is cheaper per nine) is valid. | ✅ |

**Action**: Update "cost per nine" formula to clarify: `cost_per_nine = monthly_cost / nines_above_99`. At 99.5%, nines_above_99 = 0.5, cost_per_nine = $500/0.5 = $1000. At 99.9975%, nines_above_99 = 2.9975, cost_per_nine = $1000/2.9975 ≈ $334. The conclusion holds.

---

## Corrections Required Before Production

1. **"Cost per nine" formula clarification**: Use `nines_above_99` (the number of nines beyond the baseline 99%) as the denominator, not `nines - 2`. This makes the formula meaningful for services below 99% and avoids negative denominators.

---

## Accuracy Summary

| Category | Items Checked | Issues Found | Status |
|----------|--------------|-------------|--------|
| Compute Optimizer | 5 | 0 | ✅ Pass |
| Cost Anomaly Detection | 5 | 0 | ✅ Pass |
| Spot / Fargate Spot | 5 | 0 | ✅ Pass |
| CloudWatch metrics | 3 | 0 | ✅ Pass |
| Financial math | 2 | 1 (formula clarification) | ⚠️ Minor |
| **Total** | **20** | **1** | **⚠️ Minor Fix** |

**Overall assessment**: Content is technically sound. One minor formula clarification needed; the underlying conclusion (multi-AZ is cheaper per nine of delivered reliability) is mathematically correct. Safe to produce after clarification.

---

## Educational Effectiveness Validation

- **Module 1.1 (USE) connection**: ✅ Explicit mapping of USE signals to cost optimization actions is the core pedagogical innovation of this lesson
- **Module 2 connection**: ✅ Cost burn rate / SLO burn rate parallel is well-drawn
- **Module 4.2 connection**: ✅ Cost anomaly as incident with full triage lifecycle
- **Module 2.7 (SLO tiers) connection**: ✅ Cost allocation tagging by SLO tier closes the governance loop
- **Practical specificity**: ✅ Compute Optimizer workflow, Fargate Spot setup, Savings Plans recommendation are actionable
- **SRE ownership argument**: ✅ Strong framing — over-provisioning as reliability antipattern, not just cost issue

**Educational validation: PASS**
