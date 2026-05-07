---
layout: lesson
title: "Chaos Engineering with AWS FIS"
description: "AWS Fault Injection Simulator as the production implementation of the Entropy Engine chaos program — same science, mandatory stop conditions, CloudTrail audit trails."
module_number: 6
lesson_number: 4
module_id: module-6
lesson_id: 6-4-chaos-with-fis
module_title: "SRE on AWS"
module_color: "#f97316"
prev_lesson: /modules/module-6/6-3-reliability-architecture/
next_lesson: /modules/module-6/6-5-ecs-eks-sre/
---

## What this lesson covers

In Module 4.3, you ran chaos experiments against the course environment using the Entropy Engine — cpu-stress, network-partition, memory-exhaustion. In this lesson, you run those same experiments in AWS using Fault Injection Simulator. Same chaos science. Different execution surface. Higher safety guarantee.

---

## Entropy Engine → FIS: The direct mapping

Every entropy scenario has a direct FIS equivalent:

| Entropy Engine Scenario | FIS Action Type |
|------------------------|----------------|
| `cpu-stress.yml` | `aws:ssm:send-command` (AWSFIS-Run-CPU-Stress) |
| `memory-exhaustion.yml` | `aws:ssm:send-command` (AWSFIS-Run-Memory-Stress) |
| `network-partition.yml` | `aws:network:disrupt-connectivity` |
| `deployment-failure.yml` | `aws:ecs:stop-task` |
| `db-connection-exhaustion.yml` | `aws:rds:failover-db-cluster` (Aurora) |
| `cascading-failure.yml` | Multi-action FIS experiment |

The FIS experiment template is the cloud equivalent of an entropy scenario YAML file. Both define a target, an action, a duration, and safety criteria.

---

## The critical difference: stop conditions

FIS makes stop conditions mandatory and automatic.

In the Entropy Engine, stopping a scenario requires the instructor or engineer to click stop manually. In FIS, you wire the experiment to the CloudWatch Composite Alarm you created in Lesson 6.2. If the experiment causes a real SLO violation — not the latency increase you predicted, but an actual customer-impacting breach — FIS automatically halts the experiment.

**The SLO alarm that would page your on-call engineer also acts as the experiment's kill switch.** The system protects itself.

---

## The five-step GameDay methodology

The chaos engineering methodology from Module 4.3 maps directly to FIS:

1. **Hypothesis** — write down the steady state, the action, your prediction, and the abort condition
2. **Baseline** — verify system is healthy before injecting chaos (use CloudWatch)
3. **Run experiment** — `aws fis start-experiment --experiment-template-id EXTabc123`
4. **Observe** — watch CloudWatch SLO dashboard during experiment window
5. **Analyze** — calculate error budget consumed; adjust blast radius for next run

**Error budget is your experiment budget.** Each GameDay consumes some error budget. Decide in advance how much you're willing to spend for the month.

---

## Blast radius control

Start with `PERCENT(10)` or `PERCENT(30)`. Never start with `ALL` in production.

The blast radius is your primary safety parameter after the stop condition. Control it first, then expand based on evidence. If the system handles 30% chaos without SLO impact, expand to 50% in the next experiment.

---

## FIS in CI/CD

The highest-leverage use of FIS isn't quarterly GameDays — it's in your CI/CD pipeline, running experiments in staging before every significant deployment. If staging handles the CPU stress with the same p99 latency profile as the last production GameDay, you have confidence the new code is as resilient as the previous version.

---

## Interactive tool

<a href="/modules/module-6/6-4-interactive/fis-experiment-builder.html" style="display: inline-flex; align-items: center; gap: 8px; padding: 10px 20px; background: rgba(249,115,22,0.1); border: 1px solid #f97316; border-radius: 8px; text-decoration: none; color: #f97316; font-weight: 600; font-size: 0.9rem;">
  🎲 FIS Experiment Builder →
</a>

Select an entropy scenario, configure target and blast radius, and generate the FIS experiment template JSON with the correct stop condition pre-wired.

<div style="margin-top: 28px;">
  <a href="/modules/module-6/6-5-ecs-eks-sre/" style="background: linear-gradient(135deg, #f97316, #ea580c); color: white; display: inline-flex; align-items: center; gap: 8px; padding: 10px 22px; border-radius: 9999px; text-decoration: none; font-weight: 600;">
    Next: 6.5 — ECS/EKS Deployment SRE Patterns →
  </a>
</div>
