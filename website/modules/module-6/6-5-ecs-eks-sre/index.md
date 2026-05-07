---
layout: lesson
title: "ECS/EKS Deployment SRE Patterns"
description: "Module 5's SLO-gated deployment gates on AWS — CodeDeploy blue/green with Lambda hooks, Argo Rollouts canary with CloudWatch analysis, and ADOT deployment versioning."
module_number: 6
lesson_number: 5
module_id: module-6
lesson_id: 6-5-ecs-eks-sre
module_title: "SRE on AWS"
module_color: "#f97316"
prev_lesson: /modules/module-6/6-4-chaos-with-fis/
next_lesson: /modules/module-6/6-6-resilience-hub/
---

## What this lesson covers

In Module 5, you built SLO-based deployment gates in GitHub Actions using Prometheus queries to check error budgets. In this lesson, you implement the same deployment gate logic on AWS using CodeDeploy Lambda hooks and CloudWatch alarms — and add Argo Rollouts for EKS.

The concept is identical. The execution is AWS.

---

## ECS CodeDeploy blue/green

AWS CodeDeploy manages blue/green deployments for ECS with configurable traffic shift strategies:

- `LINEAR10PERCENTEVERY1MINUTE` — 10% to new version every minute, full rollout in 10 minutes
- `CANARY10PERCENT5MINUTES` — 10% for 5 minutes, then 100% if no alarms fire

**Two lifecycle hooks enable SLO gates**:

- `BeforeAllowTraffic` — Lambda runs before any traffic goes to the new version. This is your pre-deployment error budget gate: query CloudWatch, check if budget > 10%, raise an exception if not. CodeDeploy treats Lambda exceptions as hook failures and blocks the deployment automatically.

- `AfterAllowTraffic` — Lambda validates availability after 100% traffic shift.

**Rollback trigger**: Wire the CloudWatch Composite Alarm from Lesson 6.2 to the CodeDeploy deployment group. If the alarm fires during the traffic shift, CodeDeploy automatically stops and rolls back — no human intervention required.

---

## EKS with Argo Rollouts

Native Kubernetes `Deployment` rolling updates don't support SLO-based gates — Kubernetes rolls out a broken image as long as the containers start. Argo Rollouts adds the intelligence layer:

1. **setWeight: 10** — 10% to canary
2. **pause: 2m** — wait and observe
3. **analysis** — run AnalysisTemplate: query CloudWatch ALB error rate for the canary target group; if error rate exceeds SLO threshold, Argo Rollouts auto-reverts
4. **setWeight: 50** → **setWeight: 100** — progressive rollout if analysis passes

---

## ADOT sidecar for deployment visibility

During a canary rollout, two task definition versions are running simultaneously. ALB aggregates metrics across all targets — so how do you know which version is causing an error spike?

Add `deployment.version` and `git.commit` as OTEL resource attributes in the ADOT sidecar. These become dimensions on your CloudWatch custom metrics. During the canary, filter CloudWatch metrics to `deployment_version = 1.4.2-canary` to see only the new version's error rate and latency — separate from the stable version.

This is the AWS equivalent of deployment annotation markers in Grafana from Module 5.1.

---

## The full pipeline

```
Git Push → GitHub Actions
  → Build & Push to ECR
  → BeforeAllowTraffic Lambda (SLO gate)
  → CodeDeploy canary traffic shift
  → CloudWatch alarm monitors SLO
  → Auto-rollback if alarm fires | Full rollout if alarm stays OK
  → CloudWatch Synthetics continues every 1 minute
```

Every stage has a Module 5 parallel. The implementation layer is AWS; the reliability design is identical.

---

## Interactive tool

<a href="/modules/module-6/6-5-interactive/aws-deployment-gate-simulator.html" style="display: inline-flex; align-items: center; gap: 8px; padding: 10px 20px; background: rgba(249,115,22,0.1); border: 1px solid #f97316; border-radius: 8px; text-decoration: none; color: #f97316; font-weight: 600; font-size: 0.9rem;">
  🚦 AWS Deployment Gate Simulator →
</a>

Configure traffic shift strategies, simulate buggy releases, and watch how SLO-based gates trigger automatic rollbacks — with time comparison vs manual intervention.

<div style="margin-top: 28px;">
  <a href="/modules/module-6/6-6-resilience-hub/" style="background: linear-gradient(135deg, #f97316, #ea580c); color: white; display: inline-flex; align-items: center; gap: 8px; padding: 10px 22px; border-radius: 9999px; text-decoration: none; font-weight: 600;">
    Next: 6.6 — AWS Resilience Hub →
  </a>
</div>
