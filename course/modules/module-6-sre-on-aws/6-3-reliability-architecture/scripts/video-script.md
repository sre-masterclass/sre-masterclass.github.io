# Module 6.3: Reliability Architecture Patterns on AWS — Video Script

**Template**: Technical Deep-Dive  
**Duration**: 10–14 minutes  
**Module**: 6.3 of Module 6: SRE on AWS

---

## [INTRO — 0:00–0:45]

[SCREEN: Single EC2 instance diagram with a red X and an error budget meter at 0%]

**NARRATOR:**
Here's a question that most teams never ask before they define an SLO: does your architecture actually support the availability target you've committed to?

In Module 1.5, we designed monitoring architectures that could survive failures. Today, we're going to invert the question. Instead of asking how do we monitor a reliable system, we're going to ask: what architecture choices are required to achieve a specific SLO?

The answer starts with math. And the math might surprise you.

---

## [SECTION 1: ARCHITECTURE IS AN SLO COMMITMENT — 0:45–3:45]

[SCREEN: Animated availability calculation — single EC2]

**NARRATOR:**
AWS publishes SLAs for its services. EC2's SLA promises 99.99% uptime at the region level. But at the individual instance level, the real-world availability is closer to 99.5%. Hardware failures, scheduled maintenance, hypervisor events — over the course of a year, a single EC2 instance will experience roughly 43 hours of downtime.

Now compare that to a 99.9% SLO target. That SLO gives you an error budget of 4.38 hours per year. Your infrastructure is consuming more downtime budget than your entire SLO allows — before your application code fails even once.

[SCREEN: Calculation showing single EC2 = SLO failure guaranteed]

This is why single-AZ deployments can't meet a 99.9% SLO. Not because they're poorly designed. Because the math doesn't work.

[SCREEN: Multi-AZ calculation — probability multiplication]

Now let's add a second Availability Zone. Two independent zones, each at 99.5% availability. For both to be down simultaneously, you need two independent failures at the same time.

[ANIMATE: 0.5% × 0.5% = 0.0025%]

The combined unavailability is 0.0025% — that's 99.9975% availability. Your infrastructure layer now exceeds 99.99% before your application ships a single request.

This is the mathematical justification for multi-AZ. It's not a best practice. It's a precondition for most SLO targets.

[PAUSE]

**NARRATOR:**
AWS Availability Zones are designed to be independent failure domains. Separate power feeds, separate cooling, separate network paths. Typically 10 to 100 kilometers apart within a metropolitan area. This physical separation is what makes the probability multiplication valid.

---

## [SECTION 2: ALB AND AUTO SCALING — YOUR AVAILABILITY BACKBONE — 3:45–7:30]

[SCREEN: ALB health check configuration in console]

**NARRATOR:**
Application Load Balancer is your first reliability layer. And the most important configuration decision isn't which algorithm it uses to route traffic — it's how you design the health check.

[SCREEN: Health check path comparison: /health/live vs /health/ready]

There are two endpoints you'll typically see: a liveness endpoint and a readiness endpoint. They're different, and which one you use for the ALB health check matters.

A **liveness** check answers: "Is the process running?" It's a simple process-alive check. If the process can respond at all, it passes.

A **readiness** check answers: "Can this instance serve traffic right now?" It validates that the database connection is established, the cache is warm, and all upstream dependencies are reachable.

For ALB health checks, always use the readiness endpoint. If a service can't reach its database, it's not ready to serve traffic — even if the process is technically running. Using a liveness check here means ALB sends traffic to instances that will generate application errors for every request.

[SCREEN: Health check threshold math]

The threshold configuration has a direct impact on your error budget. With an interval of 15 seconds and an unhealthy threshold of 3, it takes 45 seconds to deregister a failed instance. During those 45 seconds, approximately one-quarter of requests going to that instance will fail — depending on your ALB routing algorithm. Factor this into your error budget calculations.

[SCREEN: Deregistration delay adjustment]

The other parameter people frequently overlook is deregistration delay. By default, ALB waits 300 seconds — 5 minutes — after deregistering a target before stopping traffic to it. For stateless HTTP services with short-lived connections, reduce this to 30 or 60 seconds. This dramatically reduces the blast radius of failed deployments.

[SCREEN: Auto Scaling policy YAML]

**NARRATOR:**
Auto Scaling works together with ALB to maintain availability under load. The key design insight for SLO-aligned Auto Scaling is asymmetry.

Scale out fast. Scale in slow. A false positive on scale-out costs money — you run extra instances for a few minutes until the scale-in policy kicks in. A false negative on scale-in — or equivalently, a false negative on scale-out — costs availability. Those economics mean for any system with an SLO, you should always bias toward faster scale-out.

A target tracking policy based on ALB `RequestCountPerTarget` keeps latency within range by scaling capacity in proportion to traffic. Set the target value based on load testing — specifically, the request rate per instance at which your p99 latency starts approaching your SLO threshold.

---

## [SECTION 3: ROUTE 53 AND MULTI-REGION FAILOVER — 7:30–11:00]

[SCREEN: Route 53 health check → DNS failover diagram]

**NARRATOR:**
Multi-AZ protects you from individual instance failures and AZ failures. But for higher SLO targets — 99.95%, 99.99% — or for disaster recovery requirements, you need to think about regional failures.

Route 53 provides two patterns for this.

[SCREEN: Active-Passive architecture diagram]

**Pattern one: Active-Passive.** Your primary region handles all traffic. A secondary region runs at minimal capacity. Route 53 monitors a health check on your primary region's endpoint. If that check fails three consecutive times — roughly 90 seconds at the default 30-second interval — Route 53 updates the DNS record to point to the secondary region.

The total failover time is the health check failure window plus the DNS TTL. With a 60-second TTL, you're looking at about 2 to 3 minutes from failure to recovery. This is appropriate for 99.95% SLO targets and disaster recovery scenarios.

[SCREEN: Route 53 health check configuration with Regions field]

One important detail: Route 53 health checks test from multiple AWS regions simultaneously. This prevents false positives caused by a regional network issue between Route 53 and your endpoint — the check fails only if the majority of checking regions can't reach your service.

[SCREEN: Active-Active architecture diagram]

**Pattern two: Active-Active.** Both regions serve traffic. Route 53 weighted routing sends 50% to each region. Aurora Global Database replicates writes from the primary region to the replica region with sub-second latency. This pattern supports 99.99% SLO targets but doubles your infrastructure costs.

[SCREEN: Decision table — when to use each pattern]

The decision table is straightforward: match the pattern to the SLO target and the cost budget. Most 99.9% SLOs are satisfied by multi-AZ within a single region. The jump to multi-region is for when you've already exhausted single-region reliability improvements and your SLO still demands more.

---

## [SECTION 4: THE DATABASE RELIABILITY LAYER — 11:00–12:30]

[SCREEN: RDS Multi-AZ replication diagram]

**NARRATOR:**
The database is almost always the reliability bottleneck for stateful systems. Unlike stateless application services, you can't just run five database replicas and distribute load across them. Write operations have to go to a single primary — and when that primary fails, the failover window is your RTO.

For RDS Multi-AZ, failover takes 60 to 120 seconds depending on instance type and workload. For Aurora, the cluster endpoint detects primary failure faster — typically around 30 seconds.

[SCREEN: Error budget math for one RDS failover]

Let's put this in error budget terms. One RDS Multi-AZ failover takes roughly 90 seconds. Over a 30-day month, that's 0.0035% of your budget consumed in a single event.

For a 99.9% SLO, one planned RDS failover — for patching, for instance — consumes 3.5% of your monthly error budget. If you have multiple planned failovers in a month, they can add up to a meaningful fraction of your budget. This is context for deciding how many planned maintenance windows to schedule per month.

---

## [OUTRO — 12:30–13:30]

[SCREEN: Full reliability architecture with all layers labeled]

**NARRATOR:**
The architecture you've designed has four reliability layers.

The first layer — multi-AZ redundancy — ensures no single failure point can cause an SLO breach. The second layer — ALB health checking and Auto Scaling — automatically removes failed instances and adds capacity under load. The third layer — Route 53 failover — handles regional incidents. And the fourth layer — RDS Multi-AZ — protects your data tier.

Each layer handles a different failure class. Each contributes to your overall availability math. And the total — when implemented correctly — gives you the headroom you need to meet your SLO even as your application code introduces its own failures.

In Lesson 6.4, we test this architecture deliberately — with AWS Fault Injection Simulator. We inject the same kinds of failures the architecture is designed to handle, and we validate that the SLO holds.

The Multi-AZ Reliability Simulator tool for this lesson lets you configure different architecture patterns and see both the theoretical availability math and the simulated SLO impact of AZ failures before you commit to building.

---

*[END OF SCRIPT]*

---

## Timing Breakdown

| Section | Content | Target Time |
|---------|---------|-------------|
| Intro | Architecture + SLO math framing | 0:45 |
| Section 1 | Availability math — single vs multi-AZ | 3:00 |
| Section 2 | ALB + Auto Scaling design decisions | 3:45 |
| Section 3 | Route 53 failover patterns | 3:30 |
| Section 4 | RDS reliability layer | 1:30 |
| Outro | Synthesis + Lesson 6.4 teaser | 1:00 |
| **Total** | | **~13:30** |
