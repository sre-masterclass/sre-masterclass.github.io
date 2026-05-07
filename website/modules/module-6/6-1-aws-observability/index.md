---
layout: lesson
title: "AWS Observability Stack"
description: "Five-layer observability in AWS mapped to Module 1 taxonomy. ADOT as the bridge that keeps your Prometheus/Grafana stack working unchanged."
module_number: 6
lesson_number: 1
module_id: module-6
lesson_id: 6-1-aws-observability
module_title: "SRE on AWS"
module_color: "#f97316"
prev_lesson: /modules/module-5/5-3-chaos-integration/
next_lesson: /modules/module-6/6-2-slos-on-aws/
---

## What this lesson covers

In Module 1, you built a Prometheus + Grafana + Loki observability stack. Every metric flowed through a `/metrics` scrape endpoint. That model works for services you control. But in AWS, half your infrastructure — RDS, SQS, Lambda, ElastiCache — doesn't expose Prometheus endpoints.

This lesson shows you how to bring those services into your observability framework without replacing anything you've already built.

---

## The five-layer AWS observability stack

AWS observability maps directly to the Module 1 taxonomy:

| Layer | AWS Service | Module 1 Equivalent |
|-------|------------|---------------------|
| **Metrics** | CloudWatch Metrics + Amazon Managed Prometheus | Module 1.1 (RED/USE) |
| **Logs** | CloudWatch Logs + Logs Insights | Module 1.2 (Structured logging) |
| **Traces** | AWS X-Ray + ADOT | Module 1.3 (White-box monitoring) |
| **Synthetics** | CloudWatch Synthetics | Module 1.3 (Black-box monitoring) |
| **Profiling** | Amazon CodeGuru Profiler | Module 1.2 (Deep white-box) |

**Key mental model**: CloudWatch is not a monitoring tool — it's a **telemetry bus**. Data flows in from AWS services. Multiple consumers (alarms, dashboards, Metric Streams) pull from it. Understanding this unlocks the architecture in the next section.

---

## ADOT: The bridge between AWS and your existing stack

AWS Distro for OpenTelemetry (ADOT) receives telemetry from your services in OTLP format and fans it out to multiple backends simultaneously:

- **CloudWatch Metrics** — for AWS-native alarming and auto-scaling triggers
- **Amazon Managed Prometheus** — for your existing PromQL queries and Grafana dashboards
- **AWS X-Ray** — for distributed traces

The critical result: the Grafana dashboards you built in Module 1 continue to work unchanged. The SLO calculation recording rules from Module 2 continue to work unchanged. You're extending the stack, not replacing it.

For AWS-managed services (RDS, SQS, ElastiCache) that don't emit OTLP, **CloudWatch Metric Streams** forwards their metrics to Amazon Managed Prometheus via Kinesis Data Firehose in OpenTelemetry format — bridging the gap completely.

---

## Key RED metrics per AWS service

| Service | Namespace | Rate | Errors | Duration |
|---------|-----------|------|--------|----------|
| ALB | `AWS/ApplicationELB` | `RequestCount` | `HTTPCode_Target_5XX_Count` | `TargetResponseTime` (p99 supported natively) |
| RDS | `AWS/RDS` | `WriteIOPS` | `ReadLatency` | `DatabaseConnections` (saturation) |
| SQS | `AWS/SQS` | `NumberOfMessagesSent` | `NumberOfMessagesSentToDeadLetterQueue` | `ApproximateAgeOfOldestMessage` |
| Lambda | `AWS/Lambda` | `Invocations` | `Errors + Throttles` | `Duration` (p99 supported) |

---

## Interactive tool

<a href="/modules/module-6/6-1-interactive/aws-observability-planner.html" style="display: inline-flex; align-items: center; gap: 8px; padding: 10px 20px; background: rgba(249,115,22,0.1); border: 1px solid #f97316; border-radius: 8px; text-decoration: none; color: #f97316; font-weight: 600; font-size: 0.9rem;">
  🗺️ AWS Observability Architecture Planner →
</a>

Select your AWS services, choose your backends, and generate the complete ADOT collector configuration and Metric Streams setup.

---

## Key takeaways

1. **AWS observability has five layers** — each maps to a Module 1 concept
2. **ADOT is the bridge** — keeps your Prometheus/Grafana investment working
3. **Metric Streams completes the picture** — AWS-managed services join Grafana via AMP remote_write
4. **CloudWatch ≠ Prometheus** — use CloudWatch for AWS-native automation; use Prometheus/Grafana for SLO math

<div style="margin-top: 28px; display: flex; gap: 12px;">
  <a href="/modules/module-6/6-2-slos-on-aws/" style="background: linear-gradient(135deg, #f97316, #ea580c); color: white; display: inline-flex; align-items: center; gap: 8px; padding: 10px 22px; border-radius: 9999px; text-decoration: none; font-weight: 600;">
    Next: 6.2 — Defining SLOs on AWS →
  </a>
</div>
