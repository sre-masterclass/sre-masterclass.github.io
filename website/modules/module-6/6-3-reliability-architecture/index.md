---
layout: lesson
title: "Reliability Architecture Patterns"
description: "Architecture is an SLO commitment. Multi-AZ availability math, ALB health check design, Auto Scaling asymmetry, and Route 53 failover patterns."
module_number: 6
lesson_number: 3
module_id: module-6
lesson_id: 6-3-reliability-architecture
module_title: "SRE on AWS"
module_color: "#f97316"
prev_lesson: /modules/module-6/6-2-slos-on-aws/
next_lesson: /modules/module-6/6-4-chaos-with-fis/
---

## What this lesson covers

Before you write a single line of application code, your architecture either supports or defeats your SLO. This lesson makes that concrete with math.

---

## Availability math — the case for multi-AZ

**Single EC2 instance**: real-world availability ~99.5% → 43.8 hours of downtime per year. This exceeds the entire annual error budget for a 99.9% SLO (4.38 hours/year). A single-AZ deployment mathematically cannot meet most production SLO targets.

**Two independent AZs**, each at 99.5%:
```
Combined unavailability = 0.5% × 0.5% = 0.0025%
Combined availability   = 99.9975%
```

Multi-AZ doesn't just improve availability — it *enables* your SLO. AWS Availability Zones are engineered as independent failure domains (separate power, cooling, networking), making the probability multiplication valid.

---

## ALB health check design

The most impactful configuration decision in ALB isn't the routing algorithm — it's the health check endpoint.

- `/health/live` — "Is the process running?" (liveness)
- `/health/ready` — "Can this instance serve traffic right now?" (readiness — validates DB connection, cache warmth, dependencies)

**Always use `/health/ready` for ALB health checks.** A service that can't reach its database will generate application errors for every request, even if the process is running.

**Threshold math**: `UnhealthyThresholdCount: 3` × `HealthCheckIntervalSeconds: 15` = **45 seconds** to deregister a failed instance. During this window, ~25% of requests to that instance will fail. Factor this into your error budget.

**Deregistration delay**: Reduce from the 300s default to 30–60s for stateless HTTP services. This dramatically reduces the blast radius of failed deployments.

---

## Auto Scaling asymmetry

Scale out fast. Scale in slow.

- False positive on scale-out: costs money for a few minutes
- False negative on scale-out (failure to scale): costs availability

For any system with an SLO, bias toward faster scale-out. Use `ScaleOutCooldown: 60` and `ScaleInCooldown: 300`.

---

## Route 53 failover patterns

| Pattern | RTO | RPO | SLO Target | Cost |
|---------|-----|-----|------------|------|
| Multi-AZ (single region) | Seconds | Near-zero | ≤ 99.9% | Medium |
| Active-Passive (multi-region) | 2–5 min | < 1 min | 99.95% | Medium-High |
| Active-Active (multi-region) | < 1 min | Near-zero | 99.99%+ | High |

Most 99.9% SLOs are satisfied by multi-AZ within a single region. The jump to multi-region is for when you've exhausted single-region reliability improvements.

---

## RDS and the error budget

One planned RDS Multi-AZ failover (~90s) consumes **3.5% of your 99.9% monthly error budget**. This is context for scheduling maintenance windows — don't treat planned failovers as free.

---

## Interactive tool

<a href="/modules/module-6/6-3-interactive/multi-az-reliability-simulator.html" style="display: inline-flex; align-items: center; gap: 8px; padding: 10px 20px; background: rgba(249,115,22,0.1); border: 1px solid #f97316; border-radius: 8px; text-decoration: none; color: #f97316; font-weight: 600; font-size: 0.9rem;">
  🏗️ Multi-AZ Reliability Simulator →
</a>

Configure different architecture patterns, inject AZ failures, and see both the theoretical availability math and the SLO impact in real time.

<div style="margin-top: 28px;">
  <a href="/modules/module-6/6-4-chaos-with-fis/" style="background: linear-gradient(135deg, #f97316, #ea580c); color: white; display: inline-flex; align-items: center; gap: 8px; padding: 10px 22px; border-radius: 9999px; text-decoration: none; font-weight: 600;">
    Next: 6.4 — Chaos Engineering with FIS →
  </a>
</div>
