# Module 6: SRE on AWS — Production Planning

## Module Overview

**Module Number**: 6  
**Title**: SRE on AWS  
**Icon**: ☁️  
**Color**: `#f97316` (AWS Orange)  
**Estimated Duration**: 6–8 hours  
**Target Audience**: SREs and engineers deploying on AWS who have completed Modules 0–5

## Prerequisites

Students should have completed:
- Module 1 (Monitoring Foundations) — for observability concepts
- Module 2 (SLO/SLI Mastery) — for SLO math and error budgets
- Module 4 (Incident Response) — for runbook concepts
- Module 5 (SRE in CI/CD) — for deployment gate concepts

## Module Goal

Bridge the Docker/local environment used throughout the course with real AWS production deployments. Every lesson explicitly connects to a concept taught in Modules 0–5, showing how the same SRE principles apply at AWS scale with AWS-native tooling.

---

## Lesson Summary

| Lesson | Title | Template | Duration | Status |
|--------|-------|----------|----------|--------|
| 6.1 | AWS Observability Stack | Technical Deep-Dive | 10–14 min | 🔲 Not Started |
| 6.2 | Defining SLOs on AWS Services | Hands-On Implementation | 10–14 min | 🔲 Not Started |
| 6.3 | Reliability Architecture Patterns | Technical Deep-Dive | 10–14 min | 🔲 Not Started |
| 6.4 | Chaos Engineering with AWS FIS | Hands-On Implementation | 10–14 min | 🔲 Not Started |
| 6.5 | ECS/EKS Deployment SRE Patterns | Integration Workshop | 10–14 min | 🔲 Not Started |
| 6.6 | AWS Resilience Hub & Operational Maturity | Incident Response Scenario | 10–14 min | 🔲 Not Started |

---

## Interactive Tools Roadmap

| Tool | Lesson | Type | Description |
|------|--------|------|-------------|
| AWS Observability Architecture Planner | 6.1 | Architecture builder | Select AWS services → visualize telemetry pipeline to Prometheus/Grafana |
| CloudWatch SLO Calculator | 6.2 | Calculator | Define SLIs using CloudWatch metrics, compute error budgets |
| Multi-AZ Reliability Simulator | 6.3 | Simulation | Visualize AZ failure blast radius against SLO impact |
| FIS Experiment Builder | 6.4 | Builder | Construct FIS experiment templates, preview SLO impact predictions |
| AWS Deployment Gate Simulator | 6.5 | Simulation | ECS/EKS canary deployment with SLO-gated rollout decisions |
| Resilience Hub Score Analyzer | 6.6 | Analyzer | Input architecture components → get resilience score + gap recommendations |

---

## Cross-Module Reference Map

Each lesson in Module 6 extends a core concept from earlier modules:

| Module 6 Lesson | Extends From | Key Connection |
|-----------------|-------------|----------------|
| 6.1 AWS Observability | Module 1 (Monitoring Foundations) | Same telemetry pipeline concepts, AWS-native sources |
| 6.2 SLOs on AWS | Module 2 (SLO/SLI Mastery) | CloudWatch Synthetics = black-box SLIs; Application Signals = white-box SLIs |
| 6.3 Reliability Architecture | Module 1.5 (Monitoring Architecture) | Multi-AZ as architectural reliability pattern |
| 6.4 Chaos with FIS | Module 4.3 (Chaos Engineering) + Entropy Engine scenarios | FIS action types map directly to entropy-engine/scenarios/*.yml |
| 6.5 ECS/EKS SRE | Module 5 (SRE in CI/CD) | CodeDeploy blue/green = deployment gate concepts applied at AWS level |
| 6.6 Resilience Hub | Module 4.2 (Incident Response) | AWS Resilience Hub assessment → runbook automation via Systems Manager |

---

## AWS Services Coverage

### Observability & Monitoring
- [ ] Amazon CloudWatch Metrics, Logs, Dashboards
- [ ] AWS X-Ray (distributed tracing)
- [ ] AWS Distro for OpenTelemetry (ADOT)
- [ ] CloudWatch Application Signals
- [ ] CloudWatch Synthetics (canary monitors)
- [ ] CloudWatch Composite Alarms
- [ ] CloudWatch Metric Streams → Amazon Managed Prometheus

### Reliability & Architecture
- [ ] Elastic Load Balancing (ALB/NLB) with health checks
- [ ] Amazon Route 53 health checks and DNS failover
- [ ] Auto Scaling Groups with SLO-aligned scaling policies
- [ ] Multi-AZ and multi-region patterns
- [ ] Amazon RDS Multi-AZ and read replicas

### Chaos Engineering
- [ ] AWS Fault Injection Simulator (FIS)
- [ ] FIS experiment templates
- [ ] FIS stop conditions (linked to CloudWatch alarms)
- [ ] FIS actions: EC2, ECS, EKS, RDS, network

### Container Deployment
- [ ] Amazon ECS (Fargate) with blue/green deployments
- [ ] Amazon EKS with rolling updates and canary via Argo Rollouts
- [ ] AWS CodeDeploy with deployment groups and SLO gates
- [ ] Amazon ECR (container registry)
- [ ] AWS App Mesh (service mesh for traffic shifting)

### Resilience & Operations
- [ ] AWS Resilience Hub (RTO/RPO assessments)
- [ ] AWS Systems Manager OpsCenter
- [ ] AWS Systems Manager runbooks (Automation documents)
- [ ] AWS CloudTrail (audit and forensics)
- [ ] AWS Config (configuration compliance)

---

## Visual Content Plan

### Diagrams (per lesson)
Each lesson targets 3–4 architecture/flow diagrams:
- AWS service interaction flows
- SRE concept mapping to AWS primitives
- Before/after reliability architecture comparisons
- Decision trees and operational workflows

### Dashboards (per lesson)
Each lesson targets 2–3 dashboard visualizations:
- CloudWatch-style metric views
- SLO compliance dashboards with AWS data sources
- Incident/operational views

---

## Production Notes

### Recording Approach
- **Screen Capture**: AWS Console walkthroughs with annotation overlays
- **Diagram Reveals**: Progressive build-up of architecture diagrams
- **Side-by-side**: Local environment (from earlier modules) vs AWS environment
- **Talking Head**: For strategic/conceptual sections

### Key Pedagogical Decisions
1. **"Same concepts, AWS primitives"** — every lesson opens by explicitly stating which Module 1–5 concept it is extending
2. **Cost awareness** — each lesson notes approximate AWS costs for the services demonstrated
3. **AWS-native AND open-source paths** — show both pure CloudWatch and federated Prometheus approaches
4. **FIS ↔ Entropy Engine parity** — Lesson 6.4 explicitly maps FIS action types to existing entropy scenarios

### Chaos Scenario Integration
The following entropy scenarios have FIS equivalents:
- `cpu-stress.yml` → FIS: `aws:ssm:send-command` with stress tool
- `memory-exhaustion.yml` → FIS: `aws:ssm:send-command` with memory hog
- `network-partition.yml` → FIS: `aws:network:disrupt-connectivity`
- `cascading-failure.yml` → FIS: Multi-target experiment with stop condition
- `deployment-failure.yml` → FIS: `aws:ecs:stop-task` / `aws:eks:terminate-nodegroup-instances`
- `db-connection-exhaustion.yml` → FIS: `aws:rds:failover-db-cluster`

---

## Timeline Estimate

| Phase | Work Items | Estimated Duration |
|-------|-----------|-------------------|
| Scripts | 6 outlines + 6 video scripts + 6 technical validations | 3–4 weeks |
| Visuals | 18–24 diagrams + 12–18 dashboards | 2–3 weeks |
| Interactive Tools | 6 standalone HTML tools | 2–3 weeks |
| Website Content | 7 index pages (module + 6 lessons) | 3–5 days |
| Review & QA | Technical validation + production readiness | 1 week |

**Total**: ~8–11 weeks

---

## Definition of Done

Each lesson is production-ready when:
- [ ] Outline reviewed and approved
- [ ] Video script complete and rehearsed
- [ ] Technical validation: 100% AWS service accuracy confirmed
- [ ] All HTML visuals render correctly
- [ ] Interactive tool tested across Chrome/Firefox/Safari
- [ ] Website index page complete and linked
- [ ] Cross-module references verified accurate
- [ ] AWS service costs noted and accurate as of current pricing
