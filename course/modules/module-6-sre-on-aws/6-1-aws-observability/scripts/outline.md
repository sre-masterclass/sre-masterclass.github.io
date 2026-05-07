# Module 6.1: AWS Observability Stack — Content Outline

## Script Configuration
**Template Type**: Technical Deep-Dive Template  
**Duration**: 10–14 minutes  
**Audience**: SREs and platform engineers deploying on AWS  
**Prerequisites**: Module 1 (Monitoring Foundations) — especially lessons 1.1–1.3  
**Learning Objectives**:
1. Map the five layers of the AWS observability stack to the monitoring taxonomy concepts from Module 1
2. Configure CloudWatch to collect RED and USE metrics from AWS-native services
3. Set up AWS Distro for OpenTelemetry (ADOT) as a drop-in replacement for the Prometheus scrape model used in the course environment
4. Federation: stream CloudWatch metrics into Amazon Managed Prometheus so existing Grafana dashboards work unchanged
5. Implement distributed tracing with AWS X-Ray across ECS and Lambda services

---

## Content Structure

### Opening Hook (45 seconds)
**Connection to Module 1**: "In Module 1 we built a complete Prometheus + Grafana observability stack. Every metric flowed through a scrape endpoint. That model works brilliantly for services you control. But in AWS, half your infrastructure doesn't expose Prometheus endpoints — RDS, SQS, Lambda, ElastiCache are all AWS-managed services with no /metrics path. This lesson is about how to bring those services into your observability framework without rebuilding everything from scratch."

**Core tension**: AWS-native observability (CloudWatch) vs open-source observability (Prometheus/Grafana) — and why the answer is not "choose one."

---

### Section 1: The Five Layers of AWS Observability (3 minutes)

**Layer model** (maps directly to Module 1 taxonomy concepts):

| Layer | AWS Service(s) | Monitoring Concept from Module 1 |
|-------|---------------|----------------------------------|
| Metrics | CloudWatch Metrics | RED/USE/Four Golden Signals |
| Logs | CloudWatch Logs + Loki federation | Structured logging (lesson 1.2) |
| Traces | AWS X-Ray + ADOT | Distributed tracing |
| Synthetics | CloudWatch Synthetics | Black-box monitoring (lesson 1.3) |
| Profiling | Amazon CodeGuru Profiler | White-box deep monitoring |

**Key insight**: CloudWatch is not a monitoring tool — it is a telemetry bus. You push data in, and multiple consumers (alarms, dashboards, Metric Streams) pull from it.

**CloudWatch Metrics Resolution**:
- Standard resolution: 1-minute granularity (sufficient for most SLO windows)
- High-resolution: 1-second granularity (required for p99 latency SLIs with fast burn rate alerting)
- Custom metrics: $0.30/metric/month — cardinality matters here just as in Prometheus (Module 1.2)

---

### Section 2: Collecting RED Metrics from AWS Services (3–4 minutes)

**Target services and their natural metric namespaces**:

#### Application Load Balancer (ALB)
```
Namespace: AWS/ApplicationELB
Key Metrics:
  Rate:     RequestCount (per-minute, per-target-group)
  Errors:   HTTPCode_Target_5XX_Count / HTTPCode_ELB_5XX_Count
  Duration: TargetResponseTime (p50, p90, p99 via extended statistics)
```

**Critical point**: ALB `TargetResponseTime` supports percentile statistics (`p99`) natively — this is the SLI you'd use for an availability+latency SLO from Module 2.

#### Amazon RDS / Aurora
```
Namespace: AWS/RDS
Key Metrics (USE methodology):
  Utilization: CPUUtilization, FreeStorageSpace
  Saturation:  DatabaseConnections, WriteIOPS, ReadIOPS
  Errors:      FailedSQLServerAgentJobsCount
```

#### Amazon SQS (for the Background Job Processor from the course)
```
Namespace: AWS/SQS
Key Metrics:
  Rate:      NumberOfMessagesSent
  Errors:    NumberOfMessagesFailed
  Saturation: ApproximateAgeOfOldestMessage (queue depth SLO)
```
**Teaching moment**: The Background Job Processor (Go service from the course) uses a Redis queue locally. On AWS, this maps to SQS + the same throughput SLI concept from Module 2.3.

#### AWS Lambda
```
Namespace: AWS/Lambda
Key Metrics:
  Rate:     Invocations
  Errors:   Errors, Throttles
  Duration: Duration (p50/p99 via extended statistics)
```

---

### Section 3: AWS Distro for OpenTelemetry (ADOT) — The Bridge (2–3 minutes)

**Why ADOT**: The course environment uses Prometheus + Promtail + Grafana. ADOT lets you keep that stack while adding AWS-native signals.

**ADOT Architecture**:
```
Your Service → OTLP exporter → ADOT Collector → [
  → CloudWatch Metrics (for AWS-native alarms)
  → Amazon Managed Prometheus (for Grafana + existing PromQL queries)
  → AWS X-Ray (for distributed traces)
  → Amazon OpenSearch (for log analytics at scale)
]
```

**ADOT Collector configuration** (ECS task definition side-car):
```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318
  awscontainerinsightreceiver: {}  # ECS/EKS container metrics

processors:
  batch: {}
  resourcedetection:
    detectors: [env, ecs, ec2]  # Automatically adds AWS resource labels

exporters:
  awscloudwatch:
    region: us-east-1
    namespace: SREMasterclass
    metric_declarations:
      - dimensions: [[service.name], [service.name, deployment.environment]]
  prometheusremotewrite:
    endpoint: https://<amp-workspace>.aps.us-east-1.amazonaws.com/api/v1/remote_write
    auth:
      authenticator: sigv4auth
  awsxray:
    region: us-east-1
    indexed_attributes:
      - service.name
      - user.id

service:
  pipelines:
    metrics:
      receivers: [otlp, awscontainerinsightreceiver]
      processors: [resourcedetection, batch]
      exporters: [awscloudwatch, prometheusremotewrite]
    traces:
      receivers: [otlp]
      processors: [resourcedetection, batch]
      exporters: [awsxray]
```

**Key point**: The `prometheusremotewrite` exporter means your Grafana dashboards from Module 1 continue to work. The SLO calculation Prometheus rules from Module 2 continue to work. You're adding AWS coverage, not replacing the stack.

---

### Section 4: CloudWatch Metric Streams → Amazon Managed Prometheus (2 minutes)

**Use case**: AWS-managed services (RDS, SQS, ElastiCache) don't emit OTLP. You need Metric Streams to bring them into Prometheus.

**Architecture**:
```
AWS Managed Services → CloudWatch Metrics
                      ↓ (Metric Stream)
              Amazon Kinesis Data Firehose
                      ↓ (OpenTelemetry format)
              Amazon Managed Prometheus (AMP)
                      ↓ (remote_read)
              Grafana (same dashboards as Module 1)
```

**Metric Streams configuration**:
- Filter by namespace: Include `AWS/RDS`, `AWS/SQS`, `AWS/ElastiCache`, `AWS/ApplicationELB`
- Output format: `Open Telemetry 0.7` (directly compatible with AMP)
- Cost: ~$0.003 per 1000 metric updates

**The result**: Your Grafana dashboard can now show `aws_applicationelb_target_response_time_p99` alongside `http_request_duration_seconds` from your application's Prometheus instrumentation — same dashboard, unified view.

---

### Section 5: AWS X-Ray Distributed Tracing (1–2 minutes)

**Connection to Module 1.3** (Black Box vs White Box): X-Ray gives you the internal (white-box) view across AWS service boundaries that synthetic monitoring can't provide.

**X-Ray Service Map**: Automatically generated from trace data — visualizes your full call graph including:
- Your application services (ECS tasks, Lambda functions)
- AWS SDK calls (DynamoDB, SQS, SNS, S3)
- HTTP outbound calls to third parties

**X-Ray Annotations for SLI correlation**:
```python
# In your FastAPI service (extends Module 1.2 instrumentation patterns)
from aws_xray_sdk.core import xray_recorder

@xray_recorder.capture('checkout_transaction')
def process_checkout(order_id: str):
    # Adding annotations allows filtering traces by SLO-relevant dimensions
    xray_recorder.current_segment().put_annotation('order_id', order_id)
    xray_recorder.current_segment().put_annotation('user_tier', 'premium')
    xray_recorder.current_segment().put_metadata('cart_items', cart_data)
```

**X-Ray Groups**: Filter traces by error status, response time thresholds, or annotations — equivalent to Prometheus label selectors for traces.

---

### Key Takeaways

1. **AWS observability is a five-layer stack** — metrics, logs, traces, synthetics, profiling — and each layer maps to concepts from Module 1
2. **ADOT is the bridge** — same application instrumentation, multiple backends; keeps your Prometheus/Grafana investment
3. **Metric Streams complete the picture** — AWS-managed services join your existing Grafana dashboards via AMP remote_write
4. **CloudWatch ≠ Prometheus** — CloudWatch is a telemetry bus with alarm-and-action semantics; use it for AWS-native automation; use Prometheus/Grafana for SLO math

---

## Interactive Tool: AWS Observability Architecture Planner

**Tool name**: `aws-observability-planner.html`  
**Purpose**: Students select their AWS services → the tool generates the complete ADOT collector configuration and shows the telemetry pipeline diagram

**Inputs**:
- AWS services in use (multi-select: ECS, EKS, Lambda, RDS, SQS, ElastiCache, ALB, API Gateway)
- Target backends (CloudWatch only / AMP + Grafana / Both)
- Tracing enabled (X-Ray / Jaeger via ADOT / Both)

**Outputs**:
- Visual pipeline diagram (services → ADOT → backends)
- ADOT collector YAML configuration (copy-paste ready)
- CloudWatch Metric Streams configuration (for managed services)
- Estimated monthly cost breakdown

---

## Technical Validation Requirements

1. **CloudWatch metric namespaces**: All namespace names, metric names, and statistic types must match current AWS documentation
2. **ADOT Collector config**: Must be valid YAML syntax, all receiver/exporter names must match current ADOT release
3. **AMP remote_write**: Authentication method (SigV4) must reflect current AWS SDK patterns
4. **X-Ray SDK**: Python SDK usage must match current `aws-xray-sdk` PyPI package API
5. **Pricing**: CloudWatch custom metrics, Metric Streams, and AMP pricing must be verified against current AWS pricing pages

---

## Production Notes

- **Opening visual**: Side-by-side comparison of Module 1 architecture (Prometheus/Grafana/Loki stack) vs AWS observability stack, then animate them merging via ADOT
- **Code walkthrough**: Use the existing `services/ecommerce-api/main.py` as the starting point for adding ADOT instrumentation
- **Chaos scenario**: During the ADOT section, trigger `cpu-stress.yml` entropy scenario to show how the same CPU stress shows up in both CloudWatch (`CPUUtilization`) and Prometheus (`container_cpu_usage_seconds_total`) — proving the bridge works
