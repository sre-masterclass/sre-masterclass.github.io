---
layout: module
title: "SRE on AWS"
description: "Apply the SRE principles from Modules 0–5 to AWS production deployments. CloudWatch observability, SLO implementation, multi-AZ reliability architecture, chaos engineering with FIS, ECS/EKS deployments, and operational maturity with Resilience Hub."
module_number: 6
module_id: module-6
module_title: "SRE on AWS"
module_icon: "☁️"
module_color: "#f97316"
---

## What this module covers

Every concept in this course — monitoring taxonomies, SLO mathematics, chaos engineering, deployment gates — was built on a Docker Compose environment. That environment is intentional: it lets you learn the principles without AWS account complexity getting in the way.

This module is the bridge. We take every concept from Modules 0–5 and show you exactly how it maps to AWS production deployments, with AWS-native tooling.

The through-line: **the concepts don't change. The execution surface does.**

- The RED/USE metrics from Module 1 → CloudWatch metric namespaces and ADOT collectors
- The SLO math from Module 2 → CloudWatch Metric Math and Composite Alarms
- The architectural thinking from Module 1.5 → multi-AZ availability math
- The chaos engineering from Module 4.3 → AWS Fault Injection Simulator with CloudTrail audit trails
- The deployment gates from Module 5 → CodeDeploy Lambda hooks and Argo Rollouts analysis
- The incident response workflows from Module 4.2 → SSM Automation executable runbooks

---

## Lessons in this module

<ul class="module-lesson-list" style="display: block;">
  <li style="margin-bottom: 16px;">
    <a href="/modules/module-6/6-1-aws-observability/" style="display: flex; align-items: flex-start; gap: 12px; padding: 16px; border: 1px solid #e2e8f0; border-radius: 10px; text-decoration: none; color: #1e293b;">
      <span style="font-size: 1.4rem;">📡</span>
      <div>
        <strong style="display: block; margin-bottom: 4px;">6.1 — AWS Observability Stack</strong>
        <span style="font-size: 0.85rem; color: #64748b;">Five-layer observability in AWS: CloudWatch metrics, Logs, X-Ray traces, Synthetics canaries, and CodeGuru Profiler — all mapped to the Module 1 taxonomy. ADOT as the bridge that federates AWS telemetry into your existing Prometheus/Grafana stack.</span>
      </div>
    </a>
  </li>
  <li style="margin-bottom: 16px;">
    <a href="/modules/module-6/6-2-slos-on-aws/" style="display: flex; align-items: flex-start; gap: 12px; padding: 16px; border: 1px solid #e2e8f0; border-radius: 10px; text-decoration: none; color: #1e293b;">
      <span style="font-size: 1.4rem;">🎯</span>
      <div>
        <strong style="display: block; margin-bottom: 4px;">6.2 — Defining SLOs on AWS Services</strong>
        <span style="font-size: 0.85rem; color: #64748b;">The Module 2 SLO math in CloudWatch-native syntax. ALB p99 latency as latency SLIs, CloudWatch Synthetics as black-box availability SLIs, Composite Alarms implementing the multi-window burn rate alerting strategy.</span>
      </div>
    </a>
  </li>
  <li style="margin-bottom: 16px;">
    <a href="/modules/module-6/6-3-reliability-architecture/" style="display: flex; align-items: flex-start; gap: 12px; padding: 16px; border: 1px solid #e2e8f0; border-radius: 10px; text-decoration: none; color: #1e293b;">
      <span style="font-size: 1.4rem;">🏗️</span>
      <div>
        <strong style="display: block; margin-bottom: 4px;">6.3 — Reliability Architecture Patterns</strong>
        <span style="font-size: 0.85rem; color: #64748b;">Architecture is an SLO commitment, not a best practice. Availability math for multi-AZ deployments, ALB health check design, Auto Scaling asymmetry, Route 53 active-passive and active-active failover patterns.</span>
      </div>
    </a>
  </li>
  <li style="margin-bottom: 16px;">
    <a href="/modules/module-6/6-4-chaos-with-fis/" style="display: flex; align-items: flex-start; gap: 12px; padding: 16px; border: 1px solid #e2e8f0; border-radius: 10px; text-decoration: none; color: #1e293b;">
      <span style="font-size: 1.4rem;">🎲</span>
      <div>
        <strong style="display: block; margin-bottom: 4px;">6.4 — Chaos Engineering with AWS FIS</strong>
        <span style="font-size: 0.85rem; color: #64748b;">AWS Fault Injection Simulator as the production implementation of the Entropy Engine chaos program. Same scenarios, same hypothesis methodology — plus mandatory stop conditions wired to SLO alarms, CloudTrail audit logging, and CI/CD integration.</span>
      </div>
    </a>
  </li>
  <li style="margin-bottom: 16px;">
    <a href="/modules/module-6/6-5-ecs-eks-sre/" style="display: flex; align-items: flex-start; gap: 12px; padding: 16px; border: 1px solid #e2e8f0; border-radius: 10px; text-decoration: none; color: #1e293b;">
      <span style="font-size: 1.4rem;">🚀</span>
      <div>
        <strong style="display: block; margin-bottom: 4px;">6.5 — ECS/EKS Deployment SRE Patterns</strong>
        <span style="font-size: 0.85rem; color: #64748b;">Module 5's SLO-gated deployment gates on AWS. CodeDeploy blue/green with BeforeAllowTraffic Lambda hooks, Argo Rollouts canary with CloudWatch analysis steps, and ADOT sidecar deployment versioning for per-version SLO measurement.</span>
      </div>
    </a>
  </li>
  <li style="margin-bottom: 16px;">
    <a href="/modules/module-6/6-6-resilience-hub/" style="display: flex; align-items: flex-start; gap: 12px; padding: 16px; border: 1px solid #e2e8f0; border-radius: 10px; text-decoration: none; color: #1e293b;">
      <span style="font-size: 1.4rem;">🏆</span>
      <div>
        <strong style="display: block; margin-bottom: 4px;">6.6 — AWS Resilience Hub &amp; Operational Maturity</strong>
        <span style="font-size: 0.85rem; color: #64748b;">Close the operational loop. AWS Resilience Hub scores your architecture against RTO/RPO targets. SSM OpsCenter aggregates incidents. SSM Automation runbooks make Module 4.2's incident workflows executable — not just documented.</span>
      </div>
    </a>
  </li>
  <li style="margin-bottom: 16px;">
    <a href="/modules/module-6/6-7-cost-optimization/" style="display: flex; align-items: flex-start; gap: 12px; padding: 16px; border: 1px solid #e2e8f0; border-radius: 10px; text-decoration: none; color: #1e293b;">
      <span style="font-size: 1.4rem;">💰</span>
      <div>
        <strong style="display: block; margin-bottom: 4px;">6.7 — Cloud Cost Optimization for SREs</strong>
        <span style="font-size: 0.85rem; color: #64748b;">Cost overruns are a reliability problem with a dollar sign. USE methodology applied to spend. Right-sizing with SLO protection. AWS Cost Anomaly Detection as your cost incident alerting system. FinOps and SRE working together.</span>
      </div>
    </a>
  </li>
</ul>

---

## Interactive tools in this module

Module 6 includes six purpose-built interactive tools — one per lesson:

- **AWS Observability Architecture Planner** — select your services, generate the ADOT collector configuration
- **CloudWatch SLO Calculator** — enter your SLO targets, get Metric Math expressions and Composite Alarm configurations
- **Multi-AZ Reliability Simulator** — configure architecture patterns, inject AZ failures, measure SLO impact
- **FIS Experiment Builder** — build FIS templates from Entropy Engine scenario starting points
- **AWS Deployment Gate Simulator** — simulate canary deployments with configurable SLO gates and rollback triggers
- **Resilience Hub Score Analyzer** — input your architecture, get a scored assessment with prioritized recommendations
- **AWS Cost Efficiency Analyzer** — input your workload profile and get rightsizing recommendations with savings estimates and SLO impact

## After this module

You will have completed the full SRE Masterclass. Seven modules, thirty-three lessons, twenty interactive tools, and a complete framework spanning strategic foundation to AWS operational maturity — including cloud cost optimization.

<div style="margin-top: 32px;">
  <a href="/modules/module-6/6-1-aws-observability/" class="btn btn-primary" style="background: linear-gradient(135deg, #f97316, #ea580c); color: white; display: inline-flex; align-items: center; gap: 8px; padding: 12px 24px; border-radius: 9999px; text-decoration: none; font-weight: 600;">
    Begin Lesson 6.1 → 
  </a>
</div>
