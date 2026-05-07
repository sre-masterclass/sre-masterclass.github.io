# Module 6.2: Defining SLOs on AWS Services — Video Script

**Template**: Hands-On Implementation  
**Duration**: 10–14 minutes  
**Module**: 6.2 of Module 6: SRE on AWS

---

## [INTRO — 0:00–0:30]

[SCREEN: Split view — Module 2 Prometheus recording rule on left, CloudWatch console on right]

**NARRATOR:**
In Module 2, you defined SLOs collaboratively and implemented them in Prometheus. The error budget math, the burn rate formulas, the multi-window alerting strategy — all of it. The concepts don't change when you move to AWS. The query language does.

This lesson is the translation guide. We'll take every SLO pattern from Module 2 and implement it using CloudWatch Metric Math, CloudWatch Composite Alarms, and CloudWatch Synthetics — the AWS-native toolset that every team running production workloads on AWS needs to know.

---

## [SECTION 1: SLI SOURCES ON AWS — 0:30–4:00]

[SCREEN: The four SLI category table from Module 2.3 — with AWS equivalents added]

**NARRATOR:**
In Module 2.3, we covered the four SLI categories. Let me show you exactly where each one comes from in AWS.

**Availability SLIs** come from your Application Load Balancer. The `AWS/ApplicationELB` namespace gives you `RequestCount` and `HTTPCode_Target_5XX_Count`. Your availability SLI is simply: one minus the ratio of 5xx responses to total requests.

[SCREEN: CloudWatch Metric Math expression building step by step]

In CloudWatch Metric Math syntax:
```
availability = (1 - (m2 / m1)) * 100
```

Where `m1` is RequestCount and `m2` is the 5xx count. This is identical conceptually to the Prometheus expression `1 - rate(errors[5m]) / rate(requests[5m])`. Different syntax, same math.

[SCREEN: ALB alarm JSON]

You create a CloudWatch Alarm on that Metric Math expression with a threshold of your SLO target — say, 99.9. When availability drops below 99.9%, the alarm fires.

**Latency SLIs** are where AWS gives you something particularly nice. ALB natively supports percentile statistics.

[SCREEN: CloudWatch Alarm with ExtendedStatistic p99]

You don't need to configure Prometheus histogram buckets or write `histogram_quantile` queries. You just ask for `p99` of `TargetResponseTime` — the ALB computes it for you. Your threshold is in seconds, so 1000ms = 1.0.

[SCREEN: SQS metrics for throughput]

**Throughput SLIs** for queue-based services — like the Go Background Job Processor from our course environment — map to SQS's `ApproximateAgeOfOldestMessage`. When jobs are sitting in the queue longer than your SLO threshold, you're not meeting your throughput objective. This is a freshness SLI — the age of your oldest unprocessed item.

---

## [SECTION 2: CLOUDWATCH SYNTHETICS — 4:00–7:00]

[SCREEN: CloudWatch Synthetics console — canary list view]

**NARRATOR:**
In Module 1.3, we talked about black-box monitoring — probing your services from the outside the way a user would. CloudWatch Synthetics is the managed implementation of that pattern on AWS.

You write a canary script — either heartbeat monitoring or a full API test — and AWS runs it on a schedule from within your VPC. This is critical: because the canaries run inside AWS, they can test internal endpoints that aren't exposed to the public internet.

[SCREEN: Canary Node.js code]

Here's an API canary for our checkout service. Notice a few design choices.

[HIGHLIGHT: X-Synthetics-Canary header]

First, we add a `X-Synthetics-Canary: true` header to the request. This lets you filter synthetic traffic out of your real-user SLI calculations. If you don't do this, your canary failures get mixed into your business-facing SLO metrics — which can be very confusing.

[HIGHLIGHT: latency measurement]

Second, we explicitly measure latency and assert against the SLO threshold. If the API takes more than 1000ms, the canary fails. This gives you a clear, testable definition of "the canary caught an SLO violation."

[HIGHLIGHT: publishCustomMetric call]

Third, we publish a custom metric for the canary latency. This means you can track synthetic latency trends in the same CloudWatch dashboard as your real-user ALB metrics. You want both — synthetic tells you the system is fundamentally broken; real-user tells you the scale of the impact.

[SCREEN: Canary schedule configuration]

For schedule: run every 1 minute. At a 99.9% availability SLO, your monthly budget is roughly 43 minutes of downtime. A 1-minute canary catches problems within 1–2 minutes of them starting. That leaves you 41 minutes to detect and fix — which is enough time if your runbooks are ready.

---

## [SECTION 3: APPLICATION SIGNALS — 7:00–9:30]

[SCREEN: CloudWatch Application Signals service map view]

**NARRATOR:**
If you want RED metrics without writing any instrumentation code, CloudWatch Application Signals is your answer.

Application Signals uses the OpenTelemetry auto-instrumentation agent to automatically capture request rate, error rate, and latency for your services — for Java, Python, Node.js, and .NET — without changing a single line of application code.

[SCREEN: ECS task definition with Application Signals environment variables]

To enable it in ECS, you add four environment variables to your task definition. That's it. The ADOT collector sidecar does the rest.

[SCREEN: Application Signals dashboard — SLO view]

Application Signals has a built-in SLO management view. You can define an SLO directly in the console, point it at the auto-generated RED metrics, and Application Signals tracks your error budget automatically.

[SCREEN: Side-by-side comparison — Application Signals vs manual Prometheus instrumentation]

Now, what's the tradeoff? Application Signals is less flexible than the manual Prometheus instrumentation from Module 1.2. You can't define custom business metrics — like checkout revenue per minute or orders by customer tier — with auto-instrumentation alone. For those, you still need to add custom metrics to your application code. Think of Application Signals as the floor — the baseline you get for free — and manual instrumentation as the ceiling.

---

## [SECTION 4: ERROR BUDGETS IN CLOUDWATCH METRIC MATH — 9:30–12:30]

[SCREEN: CloudWatch console — Metric Math editor]

**NARRATOR:**
Let's implement the burn rate alerting strategy from Module 2.4 and 2.6 — directly in CloudWatch.

[SCREEN: Burn rate formula building up]

The burn rate concept is: how fast are we consuming error budget relative to the allowed rate? For a 99.9% SLO, we're allowed to consume 0.1% of the budget per time window. If our current error rate is 1% — that's 10 times the allowed rate — we're burning budget at 10x the sustainable pace.

In CloudWatch Metric Math:
```
burn_rate = (error_count_1h / request_count_1h) / 0.001
```

The denominator `0.001` is your budget fraction for a 99.9% SLO. Change this for different SLO targets.

[SCREEN: Two alarms — fast burn and slow burn]

Module 2.6 taught us that effective burn rate alerting needs two windows — a short window to catch fast burns quickly, and a long window to catch slow, gradual burns that the short window misses.

In CloudWatch, you create individual alarms for each window:
- Fast burn alarm: 1-hour window, burn rate threshold 14.4
- Slow burn alarm: 6-hour window, burn rate threshold 6

[SCREEN: Composite Alarm JSON]

And then you combine them into a Composite Alarm. This is the CloudWatch implementation of the multi-window alerting strategy from Module 2.6.

```json
"AlarmRule": "(ALARM(fast-burn-1h) AND ALARM(fast-burn-5m)) OR (ALARM(slow-burn-6h) AND ALARM(slow-burn-30m))"
```

[HIGHLIGHT: AND logic]

The `AND` between same-window alarms reduces false positives. The `OR` between different-window pairs ensures you catch both fast and slow burns. This is exactly the logic from Module 2.6, just expressed in CloudWatch syntax instead of Prometheus alerting rules.

---

## [OUTRO — 12:30–13:30]

[SCREEN: SLO dashboard showing all components]

**NARRATOR:**
Let's look at what you've built.

ALB metrics provide your real-user availability and latency SLIs. CloudWatch Synthetics canaries provide your black-box health signals. Application Signals provides automatic RED metrics with zero instrumentation effort. And CloudWatch Metric Math with Composite Alarms implements the multi-window burn rate alerting from Module 2.6.

The SLO math is identical to what you learned in Module 2. The implementation surface is AWS-native.

In Lesson 6.3, we step back from the application layer and look at the architecture layer — because no amount of SLO monitoring can save you if your architecture doesn't support the availability target you've committed to.

The interactive tool for this lesson — the CloudWatch SLO Calculator — generates the Metric Math expressions and alarm configurations for your specific SLO targets. Use it to set up your first AWS SLO before the next lesson.

---

*[END OF SCRIPT]*

---

## Timing Breakdown

| Section | Content | Target Time |
|---------|---------|-------------|
| Intro | Module 2 connection | 0:30 |
| Section 1 | SLI sources: ALB, SQS, Lambda | 3:30 |
| Section 2 | CloudWatch Synthetics canaries | 3:00 |
| Section 3 | Application Signals | 2:30 |
| Section 4 | Error budgets + Composite Alarms | 3:00 |
| Outro | Synthesis + teaser | 1:00 |
| **Total** | | **~13:30** |
