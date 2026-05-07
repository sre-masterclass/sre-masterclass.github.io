# Module 6.6: AWS Resilience Hub & Operational Maturity — Video Script

**Template**: Incident Response Scenario  
**Duration**: 10–14 minutes  
**Module**: 6.6 of Module 6: SRE on AWS

---

## [INTRO — 0:00–0:45]

[SCREEN: Module 6 journey map — all six lessons connected]

**NARRATOR:**
Let's take stock of what you've built over the last five lessons.

In 6.1, you set up the AWS observability stack — CloudWatch, ADOT, Metric Streams, X-Ray. In 6.2, you implemented SLOs with Composite Alarms and CloudWatch Synthetics. In 6.3, you designed the multi-AZ architecture that makes those SLOs achievable. In 6.4, you validated that architecture with FIS chaos experiments. In 6.5, you wired SLO gates into your ECS and EKS deployment pipelines.

This final lesson closes the operational loop. We're going to use AWS Resilience Hub to get an objective, scored assessment of how resilient your architecture actually is. And we're going to build the automated incident response chain that means when a CloudWatch alarm fires, the system can diagnose and remediate itself — without waking up an engineer at 3 AM for problems it can solve on its own.

---

## [SECTION 1: AWS RESILIENCE HUB ASSESSMENT — 0:45–4:30]

[SCREEN: Resilience Hub console — application definition view]

**NARRATOR:**
AWS Resilience Hub analyzes your application's architecture and tells you the RTO and RPO it can actually deliver — not the RTO and RPO you hope it delivers.

The assessment starts by importing your architecture. You can import from CloudFormation stacks, Terraform state via AppRegistry, or by manually specifying resources. Resilience Hub then analyzes the architecture across three disruption categories: software failures, availability zone failures, and regional failures.

[SCREEN: Resilience Hub assessment report — single AZ app]

Let's look at what a single-AZ checkout service looks like in Resilience Hub.

Resilience Score: 42 out of 100. Software disruption RTO: 15 minutes — the time for ECS to detect the failed task and start a replacement. AZ disruption RTO: no recovery — because there's only one AZ, an AZ failure is a total outage.

[SCREEN: Recommendations list with score impact column]

The recommendations list is sorted by score impact. The top recommendation: deploy across multiple AZs. Implementing this alone would add 35 points to the score. Second: enable RDS Multi-AZ. Third: reduce the ALB health check timeout.

[SCREEN: Resilience Hub after multi-AZ implementation]

Now let's look at the same application after implementing the architecture from Lesson 6.3.

Score jumps to 78. AZ disruption RTO drops to 90 seconds — the time for ALB to drain the failed AZ and the multi-AZ database to complete its failover. Software disruption RTO drops to 3 minutes — ECS container health checks restart failed tasks faster now that we've tuned the health check parameters.

[PAUSE]

**NARRATOR:**
This is the concrete connection between architecture decisions and operational outcomes. Every recommendation in Resilience Hub maps to something we covered in Lesson 6.3. It turns "best practices" into scored, quantified improvements.

**Resilience policies** let you set target RTO and RPO, and Resilience Hub tells you whether your architecture meets them. This is where you connect Resilience Hub to the SLO tiers from Module 2.7 — mission-critical services get tighter RTO/RPO policies, and Resilience Hub validates the architecture against them.

---

## [SECTION 2: SYSTEMS MANAGER OPSCENTER — 4:30–7:00]

[SCREEN: OpsCenter dashboard with OpsItems list]

**NARRATOR:**
In Module 4.2, we designed incident response workflows: detect, triage, remediate, postmortem. Systems Manager OpsCenter is the AWS-native implementation of the "centralized triage" step.

OpsCenter aggregates operational issues — called OpsItems — from multiple sources into a single dashboard. When a CloudWatch alarm fires, it creates an OpsItem. When AWS Health reports an event affecting your resources, it creates an OpsItem. When Trusted Advisor finds a security or performance concern, it creates an OpsItem. Your engineers go to one place to see everything that needs attention.

[SCREEN: OpsItem creation from CloudWatch Alarm — ARN format]

To wire your SLO alarms to OpsCenter, you add an OpsItem ARN to the alarm's actions. When the alarm enters the ALARM state, OpsCenter automatically creates an OpsItem with the alarm details, resource context, and — if you've configured it — a link to the relevant SSM Automation runbook.

[SCREEN: OpsItem severity mapping table]

The severity levels map directly to the incident classification framework from Module 4.1. Critical severity items get a 15-minute response SLA — that's your Sev-1. High severity gets 1 hour. This gives you the same tiered response structure, but managed in OpsCenter rather than in PagerDuty alone.

---

## [SECTION 3: SSM AUTOMATION RUNBOOKS — 7:00–10:30]

[SCREEN: SSM Automation document editor — runbook steps visible]

**NARRATOR:**
Here's where we complete the automation loop that Module 4.2 described conceptually.

In Module 4.2, you wrote runbooks — documented procedures for responding to incidents. The question we left open: what if the runbook could execute itself? AWS Systems Manager Automation documents are executable runbooks.

[SCREEN: Runbook YAML with step annotations]

Let me walk through an automation runbook for a high error rate on the checkout service.

[HIGHLIGHT: Step 1 — CheckCurrentErrorRate]

Step one: the runbook queries CloudWatch to get the current error count. This is the diagnostic step — confirming the alarm that triggered the runbook is still valid.

[HIGHLIGHT: Step 2 — DecideAction]

Step two: a branch decision. If error count is above 100, attempt automated remediation. If it's between 50 and 100, page the on-call engineer. If it's below 50, the alarm may have been a transient spike — log and exit.

[HIGHLIGHT: Step 3 — ForceNewDeployment]

Step three — the automated remediation: force a new ECS deployment. This restarts all tasks in the service, which resolves the majority of application-layer failures: memory leaks, connection pool exhaustion, corrupted in-memory state. It's the equivalent of a controlled restart that takes about 2 minutes to complete.

[HIGHLIGHT: Step 4 — NotifySlack]

Step four: notify the team in Slack that automated remediation was attempted. Engineers should always know when the system is self-healing — so they can monitor the outcome and investigate root cause during business hours.

[SCREEN: Full automation chain diagram]

**NARRATOR:**
The complete chain: CloudWatch Composite Alarm fires → EventBridge rule matches on ALARM state → SSM Automation execution starts → runbook diagnoses, remediates, and notifies → OpsCenter OpsItem updated with automation result.

This is the Module 4.2 incident lifecycle — detect, triage, remediate, notify — fully automated for the class of incidents where automated remediation is safe and appropriate.

---

## [SECTION 4: INCIDENT SCENARIO WALKTHROUGH — 10:30–12:30]

[SCREEN: CloudWatch dashboard showing error rate spike — payment service]

**NARRATOR:**
Let me walk through a real scenario: the cascading failure pattern from Module 4.2.

The payment service starts returning 5xx errors at elevated rate. The checkout service, which depends on payment, starts seeing increased error rates as payment calls fail. The checkout SLO Composite Alarm fires — the fast burn rate threshold was crossed.

[SCREEN: EventBridge routing alarm to SSM]

EventBridge catches the ALARM state change and starts the checkout runbook execution.

[SCREEN: Runbook step 1 — X-Ray query]

The runbook's first diagnostic step queries X-Ray for recent traces from the checkout service. The X-Ray Service Map shows the payment service node in red — high fault rate. The error is coming from upstream, not from the checkout service itself.

[SCREEN: Runbook branch — upstream failure detected]

The runbook's branch logic detects that the issue is in an upstream dependency, not in the checkout service itself. Forcing a new checkout deployment wouldn't help. So instead: page the on-call engineer with the X-Ray trace link, the payment service health metrics, and a pre-populated runbook link for payment service issues.

[SCREEN: Slack notification with context pre-populated]

The on-call engineer gets a notification that includes everything they need to start the investigation — no need to dig through multiple dashboards. The time from alarm to actionable context: under 60 seconds.

---

## [OUTRO — 12:30–13:30]

[SCREEN: Module 6 complete architecture — all six layers]

**NARRATOR:**
You've built the complete AWS SRE stack.

Observability that feeds your SLO calculations. SLOs implemented in CloudWatch with multi-window burn rate alerting. Architecture designed to meet those SLO targets mathematically. Chaos experiments that validate the architecture. Deployment pipelines that gate on SLO health. And automated incident response that remediates common failures without human intervention.

This is the Well-Architected Reliability Pillar in practice — not as a checklist, but as a functioning operational system.

The Resilience Hub Score Analyzer tool in this lesson lets you input your current architecture and get a simulated resilience assessment with prioritized recommendations. Use it to identify the single change that would have the highest impact on your reliability score before your next architecture review.

And with that — Module 6 is complete. The journey from Module 0's strategic foundations to this AWS operational maturity model is the full SRE engineering discipline. You have all of it now.

---

*[END OF SCRIPT]*

---

## Timing Breakdown

| Section | Content | Target Time |
|---------|---------|-------------|
| Intro | Module 6 synthesis | 0:45 |
| Section 1 | Resilience Hub assessment | 3:45 |
| Section 2 | OpsCenter incident aggregation | 2:30 |
| Section 3 | SSM Automation runbooks | 3:30 |
| Section 4 | Cascading failure scenario walkthrough | 2:00 |
| Outro | Module 6 + course completion | 1:00 |
| **Total** | | **~13:30** |
