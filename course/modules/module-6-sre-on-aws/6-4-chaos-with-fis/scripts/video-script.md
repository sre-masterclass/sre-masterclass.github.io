# Module 6.4: Chaos Engineering with AWS FIS — Video Script

**Template**: Hands-On Implementation  
**Duration**: 10–14 minutes  
**Module**: 6.4 of Module 6: SRE on AWS

---

## [INTRO — 0:00–0:45]

[SCREEN: Side-by-side — Entropy Engine UI on left, AWS FIS console on right]

**NARRATOR:**
In Module 4.3, you ran chaos experiments against the course environment using the Entropy Engine. You triggered cpu-stress, network-partition, memory-exhaustion. You watched how those scenarios consumed error budget and affected the SLOs you'd defined in Module 2.

Now we're going to do exactly the same thing — in AWS, using AWS Fault Injection Simulator. The chaos science doesn't change. The hypothesis-driven methodology doesn't change. The SLO impact analysis doesn't change. What changes is the execution surface, and one important difference: FIS makes it significantly harder to accidentally break production without safeguards.

[SCREEN: CloudTrail showing FIS experiment logged]

Every FIS experiment is logged in CloudTrail. Every experiment requires a stop condition. Every experiment requires an IAM role with explicit permissions. Chaos with accountability.

---

## [SECTION 1: ENTROPY ENGINE TO FIS — THE DIRECT MAPPING — 0:45–3:30]

[SCREEN: Split view — entropy-engine/scenarios/cpu-stress.yml on left, FIS action library on right]

**NARRATOR:**
Let me show you the direct mapping between the entropy scenarios we've been using and FIS action types. These aren't analogies — they're equivalents.

[SCREEN: Mapping table builds row by row]

The `cpu-stress.yml` entropy scenario injects CPU load on the checkout service. In FIS, this maps to the `aws:ssm:send-command` action using the AWS-provided `AWSFIS-Run-CPU-Stress` SSM document. Same effect, different execution.

The `memory-exhaustion.yml` scenario? FIS uses the same `aws:ssm:send-command` action with `AWSFIS-Run-Memory-Stress`. 

Network partition? FIS has a dedicated action: `aws:network:disrupt-connectivity`. This is the cloud-native equivalent of the tc netem rules the Entropy Engine applies at the container layer.

For deployment failure — killing a service mid-run — FIS has `aws:ecs:stop-task`. For database chaos, `aws:rds:failover-db-cluster` triggers the same kind of failover we discussed in Lesson 6.3.

[SCREEN: Conceptual equivalence diagram]

The key insight: the FIS experiment template is the cloud equivalent of an entropy scenario YAML. Both define a target, an action, a duration, and safety criteria. The difference is FIS makes stop conditions mandatory, not optional.

---

## [SECTION 2: ANATOMY OF AN FIS EXPERIMENT TEMPLATE — 3:30–7:00]

[SCREEN: FIS experiment template JSON with callout boxes]

**NARRATOR:**
Let's walk through an FIS experiment template for the CPU stress scenario.

[HIGHLIGHT: targets block]

The `targets` section defines who gets chaos injected. Here I'm targeting ECS tasks tagged with `service: checkout-api` and `environment: production`. The `selectionMode` is `PERCENT(30)` — which means 30% of matching tasks will receive the CPU stress injection. Never start with `ALL` in production. Start with 10 or 30 percent, observe the blast radius, then expand in subsequent experiments if the system handles it well.

[HIGHLIGHT: actions block]

The `actions` section is where the experiment behavior lives. I'm using the `AWSFIS-Run-CPU-Stress` SSM document with a duration of 5 minutes. This maps directly to the `cpu-stress.yml` CRITICAL level in the Entropy Engine.

[HIGHLIGHT: stopConditions block — emphasized]

Now here's the part I want you to look at carefully: the `stopConditions`. This is wired to the CloudWatch alarm we created in Lesson 6.2 — the SLO fast burn rate breach alarm.

What this means: if the CPU stress experiment causes a real SLO violation — not just the latency increase we predicted, but an actual customer-impacting breach — FIS automatically stops the experiment. You don't have to watch it and manually intervene. The same SLO alarm that would page your on-call engineer also acts as the experiment's kill switch.

[SCREEN: FIS stopping an experiment due to stop condition]

This is what makes FIS safe for production chaos. The Entropy Engine's stop mechanism is "the instructor says stop." FIS's stop mechanism is "the SLO alarm fires." The system protects itself.

---

## [SECTION 3: DESIGNING A GAMEDAY EXPERIMENT — 7:00–10:30]

[SCREEN: Five-step GameDay checklist]

**NARRATOR:**
In Module 4.3, we covered the chaos engineering scientific method: steady state, hypothesis, inject, observe, analyze. Let me show you how that maps to FIS.

[SCREEN: Step 1 — Hypothesis YAML]

**Step one: Define the hypothesis.** Before you touch FIS, write down what you expect to happen. "If I inject 80% CPU stress on 30% of checkout tasks, the p99 latency should increase to the 800–1200ms range, and error rate should stay below 1%." If the outcome exceeds those bounds, the experiment should stop. This sets your stop condition threshold.

[SCREEN: Step 2 — CloudWatch CLI command for baseline]

**Step two: Baseline.** Before running the experiment, verify the system is in a healthy steady state. Query CloudWatch for the last 15 minutes of SLO metrics. If availability is already degraded or latency is already elevated, don't inject chaos. You can't learn from an experiment where the system was already failing.

[SCREEN: Step 3 — FIS start-experiment command]

**Step three: Run the experiment.** Start it from the console or CLI. The experiment ID lets you track it in real time.

[SCREEN: Step 4 — CloudWatch dashboard during experiment]

**Step four: Observe.** Watch your CloudWatch SLO dashboard during the experiment window. You're looking for two things: did the system behave as the hypothesis predicted, and did any of the automatic recovery mechanisms kick in — ASG adding capacity, ALB draining unhealthy tasks?

[SCREEN: Step 5 — Error budget calculation post-experiment]

**Step five: Analyze.** After the experiment, calculate how much error budget it consumed. Use CloudWatch Metric Math over the experiment window. If the experiment consumed more budget than planned, adjust the blast radius down for the next run. If the system handled it exactly as predicted with minimal budget impact, you've confirmed the hypothesis and can expand the experiment.

[PAUSE]

**NARRATOR:**
One principle from Module 4.3 that applies directly here: error budget is your experiment budget. Each GameDay experiment consumes some error budget. Decide in advance how much you're willing to spend, and stop experimenting when you've spent it for the month.

---

## [SECTION 4: FIS IN THE CI/CD PIPELINE — 10:30–12:30]

[SCREEN: GitHub Actions workflow with FIS step highlighted]

**NARRATOR:**
The highest-leverage place to use FIS isn't a quarterly GameDay. It's in your CI/CD pipeline, running experiments in staging before every significant deployment.

[SCREEN: Pipeline stages diagram with chaos step]

The workflow looks like this. After deploying to staging, before promoting to production, you run a targeted FIS experiment against the staging environment. CPU stress on the staging checkout service for 5 minutes. If staging handles the CPU stress with the same p99 latency profile you measured in the last production GameDay, you have confidence that the new code is as resilient as the previous version. If staging fails the experiment — if error rate spikes unexpectedly — the deployment is blocked.

[SCREEN: GitHub Actions step for FIS]

The GitHub Actions step first verifies staging is in steady state, starts the FIS experiment, waits for it to complete, then validates that SLO metrics are back within baseline. This is the chaos engineering equivalent of unit tests — it runs automatically on every deployment.

---

## [OUTRO — 12:30–13:30]

[SCREEN: FIS experiment history dashboard — all experiments listed]

**NARRATOR:**
You've now built the AWS-native equivalent of the Entropy Engine's chaos program. FIS experiments replace the manual entropy triggers. Stop conditions replace the manual kill switch. CloudTrail provides the audit log that the Entropy Engine couldn't. And CI/CD integration makes chaos part of every deployment, not just quarterly GameDays.

The relationship between Module 4.3 and this lesson is direct: same science, higher safety guarantee. If you have the chaos engineering discipline from Module 4.3, FIS is the production implementation of it.

In Lesson 6.5, we take the reliable architecture from 6.3 and the validated chaos resilience from 6.4, and we wire them together into an AWS-native deployment pipeline with SLO-based gates — the AWS version of the CI/CD patterns from Module 5.

The FIS Experiment Builder tool in this lesson lets you construct FIS templates from entropy scenario starting points without writing the JSON by hand.

---

*[END OF SCRIPT]*

---

## Timing Breakdown

| Section | Content | Target Time |
|---------|---------|-------------|
| Intro | Module 4.3 connection + FIS differentiator | 0:45 |
| Section 1 | Entropy Engine → FIS action mapping | 2:45 |
| Section 2 | FIS template anatomy — stop conditions emphasis | 3:30 |
| Section 3 | GameDay five-step process | 3:30 |
| Section 4 | FIS in CI/CD pipeline | 2:00 |
| Outro | Synthesis + Lesson 6.5 teaser | 1:00 |
| **Total** | | **~13:30** |
