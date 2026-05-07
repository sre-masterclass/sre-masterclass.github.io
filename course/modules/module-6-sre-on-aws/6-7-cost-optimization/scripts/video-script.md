# Module 6.7: Cloud Cost Optimization for SREs — Video Script

**Template**: Technical Deep-Dive  
**Duration**: 10–14 minutes  
**Module**: 6.7 of Module 6: SRE on AWS

---

## [INTRO — 0:00–0:45]

[SCREEN: AWS Cost Explorer showing a 3× cost spike over two weeks]

**NARRATOR:**
Here's a cost spike that happened to a real production environment. The bill tripled over two weeks. No new services deployed. No new customers. Just a gradual doubling of EC2 instance count driven by a health check that was failing intermittently — causing Auto Scaling to add capacity, those new instances to also fail the health check, and Auto Scaling to add more capacity on top.

This is not a FinOps problem. This is an SRE problem. The cost was a symptom. The cause was a misconfigured health check and no cost anomaly alerting to catch the runaway spend before it became a budget crisis.

This is why cost optimization belongs in the SRE playbook.

---

## [SECTION 1: THE UTILIZATION PARADOX — 0:45–3:30]

[SCREEN: CloudWatch dashboard showing EC2 CPU at 3% average utilization]

**NARRATOR:**
Let me show you why over-provisioning is a reliability antipattern — not just a cost problem.

When your services run at 3–5% CPU utilization, your USE methodology signals become meaningless. If CPU utilization climbs from 3% to 15% during an incident, that's a 5× increase — but it's still nowhere near saturation. Your alert thresholds are calibrated for a baseline that doesn't reflect real resource pressure.

Your Auto Scaling triggers are also miscalibrated. A target tracking policy at "scale out when CPU > 60%" means you're waiting for utilization to climb from 5% to 60% before adding capacity. That 12× headroom gap means you'll experience latency degradation long before Auto Scaling reacts.

Over-provisioned infrastructure gives you false confidence in your monitoring. The signals say "healthy" because nothing is close to saturation — but the system is running in a perpetual state of lazy baseline.

[SCREEN: Two dashboards side-by-side — over-provisioned at 5% CPU vs well-provisioned at 40% CPU]

When you rightsize correctly — running at 40–60% average utilization with clear headroom to your SLO threshold — your monitoring signals are calibrated. A CPU spike from 40% to 75% is a meaningful signal. Your alerting actually works.

---

## [SECTION 2: USE METHODOLOGY FOR COST — 3:30–6:30]

[SCREEN: Table mapping USE signals to cost optimization actions]

**NARRATOR:**
The USE methodology from Module 1.1 gives you a direct framework for identifying rightsizing candidates.

For Utilization: if your average CPU is below 20% over a 30-day window, that resource is a rightsizing candidate. That window needs to cover weekday and weekend patterns, plus any monthly batch processing peaks — don't rightsize on a one-week sample.

For Saturation: your SLO protection rule. Before applying any rightsizing recommendation, check: what is the p99 utilization at peak traffic? That's your floor. Add 20% safety headroom. That's your minimum required capacity.

[SCREEN: Compute Optimizer recommendation UI]

**AWS Compute Optimizer** does this analysis automatically. It ingests 14 days of CloudWatch metrics and generates recommendations at three risk levels. Low-risk recommendations are safe to apply directly. Medium-risk recommendations should be validated with a load test first. High-risk recommendations mean the potential savings come with real SLO impact — take them seriously but evaluate carefully.

The workflow is: Compute Optimizer recommendation → load test at 2× normal traffic → confirm p99 latency ≤ SLO threshold → apply → monitor SLO dashboard for 24 hours.

---

## [SECTION 3: COST ANOMALY DETECTION AS INCIDENT ALERTING — 6:30–9:00]

[SCREEN: AWS Cost Anomaly Detection console]

**NARRATOR:**
Cost Anomaly Detection applies machine learning to your historical spend and alerts when cost deviates from the expected baseline. This is the same concept as SLO burn rate alerting — but for dollars.

Set up monitors for each major service category: ECS, EC2, Lambda, RDS, data transfer. Wire the alerts to the same SNS topic as your operational alerts — because cost anomalies are operational incidents.

[SCREEN: Cost spike → investigation mapping table]

When you see a sudden cost spike, there's almost always an operational root cause. EC2 instances doubling? Check Auto Scaling activity and ALB target health — probably a stuck scale-out loop. Lambda invocations at 100×? Check the Lambda logs and DLQ — probably an infinite retry on a broken event source. ECS task count doubled? Check CodeDeploy deployment status — probably a failed deployment that never completed its rollback.

[PAUSE]

Treat the cost anomaly as the alert. Use the Module 4.2 triage process — what is the operational cause? Fix the operational cause, and the cost returns to normal.

---

## [SECTION 4: SPOT STRATEGY AND SAVINGS PLANS — 9:00–11:30]

[SCREEN: Spot vs on-demand cost comparison]

**NARRATOR:**
Savings Plans are the easiest cost reduction you can implement — up to 72% discount in exchange for a 1–3 year compute spend commitment. No architecture changes, no SLO risk. If you're not already using Savings Plans for your baseline compute, start there.

Spot instances are where the SLO engineering gets interesting.

[SCREEN: Spot architecture diagram — on-demand base + Spot surge]

The SLO-safe Spot architecture has two layers. Your on-demand base capacity covers the minimum traffic you need to serve at your SLO target. That's the capacity required to handle your p95 traffic load at your p99 latency threshold. This layer never uses Spot.

Your Spot capacity covers the surge layer above that baseline — traffic between your p95 and p99.9 percentiles. If all your Spot instances get reclaimed simultaneously, you're back to on-demand baseline, which still handles 95% of your traffic within SLO.

For ECS Fargate, the `FARGATE_SPOT` capacity provider does this automatically. Configure your ECS service with `FARGATE_SPOT` as primary and `FARGATE` as fallback. Spot Fargate tasks get a 120-second warning before interruption — enough for graceful shutdown and connection draining.

Never use Spot for: stateful database nodes, singleton services, anything without retry logic in its callers.

---

## [SECTION 5: COST-PER-NINE — THE RIGHT METRIC — 11:30–12:30]

[SCREEN: Table showing cost per nine for different architectures]

**NARRATOR:**
Here's the mental model that ties cost and reliability together: cost per nine.

A single-AZ service running at $500/month with 99.5% availability costs $1,000 per nine of availability delivered. Add a second AZ for $1,000/month total and you get 99.9975% availability — that's cost of $500 per nine.

Multi-AZ is cheaper per nine of delivered availability than single-AZ. When you frame cost optimization this way, the conversation shifts from "reliability is expensive" to "cheap architectures deliver expensive reliability."

The same math applies to rightsizing. An oversized single-AZ service at $2,000/month and 99.5% availability costs $4,000 per nine. A rightsized multi-AZ service at $1,200/month and 99.99% availability costs $300 per nine. The "expensive" architecture is the better investment.

---

## [OUTRO — 12:30–13:30]

[SCREEN: Module 6 + course completion summary]

**NARRATOR:**
Cost optimization is the lens that forces you to justify every infrastructure decision quantitatively. It eliminates the "just add more capacity" reflex and replaces it with "what is the minimum capacity that meets my SLO, and how much does that cost per nine?"

That discipline — measuring everything, making tradeoffs explicit, automating governance — is the same discipline that defines great SRE practice.

This is the final lesson. You've covered seven modules: strategic foundation, monitoring, SLO mathematics, advanced monitoring, incident response, CI/CD integration, AWS production deployments, and now cost engineering.

The full SRE discipline — from business case to dollar-optimized production system — is yours.

Use the AWS Cost Efficiency Analyzer interactive tool to run a rightsizing analysis on your actual workload before your next architecture review.

---

*[END OF SCRIPT]*

---

## Timing Breakdown

| Section | Content | Target Time |
|---------|---------|-------------|
| Intro | Cost overruns as operational incidents | 0:45 |
| Section 1 | The utilization paradox + monitoring implications | 2:45 |
| Section 2 | USE methodology → rightsizing workflow | 3:00 |
| Section 3 | Cost Anomaly Detection as incident alerting | 2:30 |
| Section 4 | Spot strategy with SLO protection | 2:30 |
| Section 5 | Cost per nine — the right metric | 1:00 |
| Outro | Course completion | 1:00 |
| **Total** | | **~13:30** |
