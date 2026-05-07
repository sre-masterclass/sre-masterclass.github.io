# Module 6.5: ECS/EKS Deployment SRE Patterns — Video Script

**Template**: Integration Workshop  
**Duration**: 10–14 minutes  
**Module**: 6.5 of Module 6: SRE on AWS

---

## [INTRO — 0:00–0:30]

[SCREEN: Module 5 deployment gate diagram on left, AWS CodeDeploy console on right]

**NARRATOR:**
In Module 5, you built SLO-based deployment gates in GitHub Actions, using Prometheus queries to check error budgets before allowing a deployment to proceed. In Module 5.1, you implemented blue/green and canary deployment patterns.

We're doing those exact same things in this lesson — but on ECS and EKS, using AWS-native deployment tooling. The deployment gate concept is identical. The canary traffic shifting is identical. What changes is the execution: instead of a bash script querying Prometheus, you have a Lambda function querying CloudWatch. Instead of a manual canary split, you have CodeDeploy managing traffic in real time.

---

## [SECTION 1: ECS BLUE/GREEN WITH CODEDEPLOY — 0:30–5:00]

[SCREEN: ALB with two target groups — blue and green]

**NARRATOR:**
AWS CodeDeploy manages blue/green deployments for ECS in a way that should feel familiar from Module 5.1. You have a production ALB listener routing to the current task definition revision — the blue deployment. CodeDeploy starts new tasks using the new revision — the green deployment. Then it shifts traffic according to a configurable strategy.

[SCREEN: Traffic shift strategies list]

Three traffic shift strategies are available. `LINEAR10PERCENTEVERY1MINUTE` shifts 10% to green every minute — full rollout in 10 minutes. `CANARY10PERCENT5MINUTES` sends 10% to green for 5 minutes, then shifts the remaining 90% all at once if no alarms fired. For systems with tight SLOs, the linear strategy is generally preferable — it gives you more data points to detect a problem before the full blast radius.

[SCREEN: AppSpec YAML with Hooks section]

The AppSpec file is the bridge between CodeDeploy and your SLO checks. Two hooks matter here: `BeforeAllowTraffic` and `AfterAllowTraffic`. Both are Lambda functions you provide.

[SCREEN: BeforeAllowTraffic Lambda Python code]

The `BeforeAllowTraffic` hook runs before CodeDeploy sends any traffic to the green deployment. This is your pre-deployment SLO gate — the same concept as the `slo-validation` job in Module 5.2's GitHub Actions workflow, just running as a Lambda instead of a shell script.

The Lambda queries CloudWatch for the last hour's error rate on the production ALB target group. If the current error rate is already 10 times over the SLO budget — meaning the system was already failing before the deployment started — we block the deployment and raise an exception. CodeDeploy treats a Lambda exception as a hook failure and rolls back automatically.

[SCREEN: CloudWatch alarm wired to CodeDeploy deployment group]

During the traffic shift, you wire a CloudWatch alarm to the CodeDeploy deployment group. This is the same SLO alarm from Lesson 6.2 — the Composite Alarm tracking multi-window burn rate. If that alarm fires during the green traffic shift, CodeDeploy automatically stops shifting traffic and begins rolling back. No human intervention required.

---

## [SECTION 2: EKS WITH ARGO ROLLOUTS — 5:00–8:30]

[SCREEN: Argo Rollouts architecture on EKS]

**NARRATOR:**
On EKS, native Kubernetes Deployment rolling updates don't support SLO-based gates. Kubernetes will happily roll out a broken image as long as the containers start successfully — it doesn't check whether the new pods are returning 5xx errors.

Argo Rollouts adds the intelligence layer on top of Kubernetes deployments that makes SLO-based progressive delivery possible.

[SCREEN: Argo Rollout YAML with steps annotated]

Here's an Argo Rollout configuration for our checkout service. The strategy defines stages: start with 10% canary traffic, pause for 2 minutes, then run an analysis step before proceeding.

[HIGHLIGHT: analysis step]

The analysis step is the SLO gate. It runs an AnalysisTemplate — a Kubernetes resource that defines how to measure success. In our case, it spins up a small Kubernetes Job that queries the CloudWatch ALB error rate for the canary target group. If the error rate is below our SLO threshold, the analysis passes and the rollout proceeds to 50% traffic. If it fails, Argo Rollouts automatically reverts to the stable deployment.

[SCREEN: AnalysisTemplate YAML]

The AnalysisTemplate uses a job provider — a Kubernetes Job that runs the AWS CLI, queries CloudWatch, and exits 0 for success or 1 for failure. This is the cleanest way to use CloudWatch as the SLO data source in an EKS canary analysis without introducing a separate metrics provider dependency.

---

## [SECTION 3: ADOT SIDECAR FOR DEPLOYMENT VISIBILITY — 8:30–10:30]

[SCREEN: Two ECS task revisions running simultaneously — diagram]

**NARRATOR:**
During a canary rollout — whether on ECS or EKS — you have two versions of your service running simultaneously. And ALB aggregates metrics across all targets in the target group. So when you see an error spike in CloudWatch, how do you know if it's coming from the old version or the new one?

[SCREEN: OTEL resource attributes with deployment.version label]

The answer is the `deployment.version` and `git.commit` OTEL resource attributes we set on the ADOT sidecar. When these attributes flow through to CloudWatch Embedded Metrics, they appear as dimensions on your custom metrics. During a canary, you can filter to `deployment_version = 1.4.2-canary` and see metrics for only the new version — separate from the stable version metrics.

[SCREEN: CloudWatch metrics filtered by deployment version]

This gives you per-version error rates and latency distributions during the rollout. If the canary version's p99 latency is 50% higher than the stable version's, you see that immediately in CloudWatch — not as an aggregate spike that might be explained by traffic distribution.

This is the AWS equivalent of the deployment annotation markers in Grafana from Module 5.1 — the ability to see exactly when a new version started receiving traffic and whether its behavior diverged from the baseline.

---

## [SECTION 4: THE FULL PIPELINE — 10:30–12:30]

[SCREEN: Complete pipeline diagram — all five stages]

**NARRATOR:**
Let me walk through the complete Module 6 deployment pipeline — the AWS-native version of what Module 5 built.

[ANIMATE: Stage 1]

Stage one: the application code change is pushed to GitHub. Actions builds the Docker image and pushes it to Amazon ECR — your private container registry.

[ANIMATE: Stage 2]

Stage two: before any deployment starts, a pre-deploy Lambda checks the current error budget state in CloudWatch. If the budget is exhausted, the deployment is blocked. This is the same enforcement logic from Module 5.2, now running as a CodeDeploy lifecycle hook.

[ANIMATE: Stage 3]

Stage three: CodeDeploy starts the canary traffic shift. The new task definition revision starts receiving 10% of traffic. The ADOT sidecar on the new tasks is already labeling all metrics with the new version identifier.

[ANIMATE: Stage 4]

Stage four: the SLO alarm is watching the canary traffic. If error rate or latency for the new version violates the threshold, CodeDeploy rolls back automatically. If the 5-minute soak period passes without alarm, traffic shifts continue.

[ANIMATE: Stage 5]

Stage five: post-deployment, the CloudWatch Synthetics canary — from Lesson 6.2 — continues running every minute. This is your ongoing black-box validation that the full deployment is healthy from the external perspective.

---

## [OUTRO — 12:30–13:30]

[SCREEN: Timeline showing a rollback triggered at 30% traffic]

**NARRATOR:**
The deployment pipeline you've built combines four elements: ECR for image storage, CodeDeploy for traffic shifting, Lambda hooks for SLO gates, and CloudWatch alarms for automatic rollback triggers. Each element has a direct parallel in Module 5 — ECR maps to your Docker registry, CodeDeploy maps to the canary pattern, Lambda hooks map to the GitHub Actions gate, CloudWatch alarms map to the Prometheus SLO alert.

In the final lesson — 6.6 — we close the operational loop. We use AWS Resilience Hub to assess how resilient the architecture from Lesson 6.3 actually is, and we build the automated runbook chain that ensures incidents detected by the SLO alarms from Lesson 6.2 get resolved without manual intervention.

The AWS Deployment Gate Simulator for this lesson lets you configure different traffic shift strategies and error injection scenarios to see exactly when a gate triggers and how much faster automated rollback is compared to manual intervention.

---

*[END OF SCRIPT]*

---

## Timing Breakdown

| Section | Content | Target Time |
|---------|---------|-------------|
| Intro | Module 5 connection | 0:30 |
| Section 1 | ECS CodeDeploy blue/green + Lambda hooks | 4:30 |
| Section 2 | EKS Argo Rollouts canary analysis | 3:30 |
| Section 3 | ADOT sidecar for deployment visibility | 2:00 |
| Section 4 | Full pipeline walkthrough | 2:00 |
| Outro | Synthesis + Lesson 6.6 teaser | 1:00 |
| **Total** | | **~13:30** |
