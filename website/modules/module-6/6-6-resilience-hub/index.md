---
layout: lesson
title: "AWS Resilience Hub & Operational Maturity"
description: "Score your architecture against RTO/RPO targets, aggregate incidents in OpsCenter, and make your Module 4.2 runbooks executable with SSM Automation."
module_number: 6
lesson_number: 6
module_id: module-6
lesson_id: 6-6-resilience-hub
module_title: "SRE on AWS"
module_color: "#f97316"
prev_lesson: /modules/module-6/6-5-ecs-eks-sre/
next_lesson: /modules/
---

## What this lesson covers

This is the final lesson in Module 6 and in the SRE Masterclass. It closes the operational loop: assess your architecture's actual resilience, aggregate incidents centrally, and automate the incident response workflows you designed in Module 4.2.

---

## AWS Resilience Hub

AWS Resilience Hub analyzes your application's architecture and computes the RTO and RPO it can actually deliver across three disruption types:

- **Software** — application failure, deployment failure
- **Infrastructure (AZ)** — single availability zone unavailability
- **Infrastructure (Regional)** — region-level event

The output: a **Resilience Score (0–100)** and a prioritized recommendation list sorted by score impact.

A single-AZ checkout service typically scores around 40/100. After implementing the multi-AZ architecture from Lesson 6.3, the same application scores around 78/100. The delta isn't decoration — it represents real RTO improvements: from "no recovery" to 90-second AZ failover.

**Resilience policies** link Resilience Hub to your SLO tiers from Module 2.7:
- Mission-critical services: RTO 5 min, RPO 1 min
- Standard services: RTO 30 min, RPO 15 min

---

## SSM OpsCenter — centralized incident triage

OpsCenter is the AWS implementation of the "centralized triage" step from Module 4.2. It aggregates OpsItems from:

- CloudWatch Alarms (SLO breaches)
- AWS Health events (service events affecting your resources)
- Trusted Advisor findings
- Custom EventBridge rules (FIS experiment events, deployment events)

Wire your SLO Composite Alarm to OpsCenter: `AlarmActions: arn:aws:ssm:us-east-1:account:opsitem:2` creates a severity-2 OpsItem automatically when the alarm fires. Severity 1 = 15-minute response SLA (Sev-1). Severity 2 = 1-hour SLA (Sev-2). Same tiered response structure you defined in Module 4.1.

---

## SSM Automation runbooks

In Module 4.2, you designed runbooks — documented procedures for incident response. SSM Automation documents make those runbooks executable.

A runbook for high checkout error rate:
1. `aws:executeAwsApi` — query CloudWatch for current error count (confirms alarm is still valid)
2. `aws:branch` — if errors > 100: force new ECS deployment; if 50–100: page on-call; otherwise: log and exit
3. `aws:executeAwsApi` — `ecs.UpdateService(forceNewDeployment=true)` restarts all tasks (resolves memory leaks, connection pool exhaustion, corrupted state)
4. `aws:executeAwsApi` — SNS notification to Slack with automation result

**The chain**: CloudWatch Composite Alarm → EventBridge → SSM Automation → diagnose + remediate + notify. Module 4.2's incident lifecycle — detect, triage, remediate, notify — fully automated for the class of incidents where automated remediation is safe.

---

## The Well-Architected Reliability Pillar

AWS Resilience Hub scores align with the AWS Well-Architected Reliability Pillar. Module 6's lessons map directly:

| Practice | AWS Service | Module 6 Lesson |
|----------|------------|-----------------|
| Monitoring and alarming | CloudWatch | 6.1 + 6.2 |
| Failure management | FIS + ASG + Route 53 | 6.3 + 6.4 |
| Test recovery | FIS GameDays | 6.4 |
| Automated recovery | SSM Automation | 6.6 |
| Change management | CodeDeploy + Argo | 6.5 |

A Resilience Hub score ≥ 70 indicates readiness for production SLO commitments. Use the score as your reliability roadmap — each recommendation maps to a specific Module 6 lesson.

---

## Interactive tool

<a href="/modules/module-6/6-6-interactive/resilience-hub-score-analyzer.html" style="display: inline-flex; align-items: center; gap: 8px; padding: 10px 20px; background: rgba(249,115,22,0.1); border: 1px solid #f97316; border-radius: 8px; text-decoration: none; color: #f97316; font-weight: 600; font-size: 0.9rem;">
  🏆 Resilience Hub Score Analyzer →
</a>

Input your current architecture components and get a simulated Resilience Hub score with RTO/RPO estimates and prioritized recommendations — each linked back to the Module 6 lesson that addresses it.

---

## Course complete

You've built the complete SRE engineering discipline.

From Module 0's business case and organizational models, through Module 1's monitoring foundations, Module 2's SLO mathematics, Module 3's advanced monitoring, Module 4's incident response, Module 5's CI/CD integration, to Module 6's AWS production implementation.

The question at the start of this course was: what does it actually take to run software reliably? You now have the full answer — not as theory, but as a working system you've built, tested, and broken on purpose.

<div style="margin-top: 28px;">
  <a href="/modules/" style="background: linear-gradient(135deg, #f97316, #ea580c); color: white; display: inline-flex; align-items: center; gap: 8px; padding: 10px 22px; border-radius: 9999px; text-decoration: none; font-weight: 600;">
    View All Modules →
  </a>
</div>
