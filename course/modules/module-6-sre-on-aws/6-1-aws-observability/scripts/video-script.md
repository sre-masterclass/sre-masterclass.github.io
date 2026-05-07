# Module 6.1: AWS Observability Stack — Video Script

**Template**: Technical Deep-Dive  
**Duration**: 10–14 minutes  
**Module**: 6.1 of Module 6: SRE on AWS

---

## [INTRO — 0:00–0:45]

[SCREEN: Side-by-side diagram — Module 1 stack on left (Prometheus → Grafana), AWS environment on right (RDS, SQS, Lambda with question marks)]

**NARRATOR:**
In Module 1, you built a complete observability stack. Prometheus scraped metrics from every service. Grafana visualized them. Loki aggregated your logs. It all worked because your services exposed the `/metrics` endpoint that Prometheus expected.

But look at the right side of this diagram. RDS. SQS. Lambda. ElastiCache. These are managed AWS services — and they don't expose a `/metrics` endpoint. There's no scrape target. There's no port to configure.

[PAUSE — 1 beat]

This doesn't mean you can't observe them. It means the data flows differently. And once you understand how, you can bring everything — your application code, your AWS infrastructure, and AWS-managed services — into a single, unified observability pipeline that your existing Grafana dashboards can already read.

That's what this lesson is about.

---

## [SECTION 1: THE FIVE LAYERS — 0:45–3:45]

[SCREEN: Five-layer stack diagram building top to bottom]

**NARRATOR:**
AWS observability has five layers. I want you to map each of these to something you already know from Module 1.

[ANIMATE: Layer 1 appears — "Metrics / CloudWatch Metrics"]

**Layer one: Metrics.** Amazon CloudWatch Metrics is your metric store. This is where AWS puts every operational number from every managed service — CPU on your EC2 instances, connection count on your RDS clusters, message age in your SQS queues. Think of it like Prometheus's TSDB, except instead of scraping, services push data in.

[ANIMATE: Layer 2 — "Logs / CloudWatch Logs"]

**Layer two: Logs.** CloudWatch Logs receives structured log streams. In Module 1.2, we talked about structured logging and log-based SLI extraction. CloudWatch Logs Insights is the equivalent of LogQL — you can write queries to calculate error rates directly from log data.

[ANIMATE: Layer 3 — "Traces / AWS X-Ray"]

**Layer three: Traces.** AWS X-Ray is your distributed tracing layer. In Module 1.3, we talked about white-box monitoring — seeing the internal view of what's happening across service boundaries. X-Ray does this, and critically, it shows you calls to AWS SDK operations too. When your checkout service calls RDS, that call shows up in the trace.

[ANIMATE: Layer 4 — "Synthetics / CloudWatch Synthetics"]

**Layer four: Synthetics.** CloudWatch Synthetics runs canary scripts on a schedule. This is exactly the black-box monitoring pattern from Module 1.3 — probing your endpoints from the outside. The key difference: these canaries run from within the AWS network, so they can test internal endpoints that aren't public.

[ANIMATE: Layer 5 — "Profiling / CodeGuru Profiler"]

**Layer five: Profiling.** Amazon CodeGuru Profiler gives you continuous performance profiling — CPU flame graphs, memory heap analysis — for your application code. This is the deepest white-box signal you can get.

[PAUSE]

**NARRATOR:**
Now, one critical mental model adjustment before we go further.

[SCREEN: CloudWatch is a "telemetry bus" diagram — multiple inputs, multiple outputs]

CloudWatch is not a monitoring tool. It's a **telemetry bus**. Data flows in from AWS services, your applications, and your infrastructure. Multiple consumers read from it — CloudWatch Alarms, CloudWatch Dashboards, and crucially, Metric Streams that can forward data to Prometheus-compatible backends. Understanding this unlocks the architecture we're about to build.

---

## [SECTION 2: RED METRICS FROM AWS SERVICES — 3:45–7:30]

[SCREEN: Split view — CloudWatch console on left, PromQL equivalent on right]

**NARRATOR:**
Let's get concrete. For the services we use in this course, here are the CloudWatch metric namespaces and how they map to the RED methodology from Module 1.1.

[SCREEN: ALB metrics table]

**Application Load Balancer.** Everything you need for a Rate-Errors-Duration SLI lives in the `AWS/ApplicationELB` namespace.

- **Rate**: `RequestCount` — total requests per minute per target group
- **Errors**: `HTTPCode_Target_5XX_Count` for application errors, `HTTPCode_ELB_5XX_Count` for load balancer errors. Notice there are two error sources — this matters for attributing blame in your SLO calculations
- **Duration**: `TargetResponseTime` — and here's something powerful: ALB natively supports percentile statistics. You can ask for the `p99` of TargetResponseTime without doing any aggregation yourself. That's your latency SLI, ready-made.

[SCREEN: RDS metrics table]

**Amazon RDS.** The `AWS/RDS` namespace maps cleanly to the USE methodology.

- **Utilization**: `CPUUtilization`, `FreeStorageSpace`
- **Saturation**: `DatabaseConnections` — this is your saturation signal. When connections approach the max, you're approaching a resource ceiling, and your latency will start to climb before errors appear
- **Errors**: Watch `ReadLatency` and `WriteLatency` here rather than a discrete error count — RDS failures usually manifest as latency degradation first

[SCREEN: SQS metrics]

**Amazon SQS.** If you watched the course environment closely, the Go Background Job Processor consumed jobs from a Redis queue. On AWS, that pattern maps to SQS. The metric you care most about is `ApproximateAgeOfOldestMessage`. This is your queue depth SLO signal — when jobs are sitting in the queue too long, you're not meeting your throughput objective from Module 2.3.

[SCREEN: Lambda metrics]

**Lambda.** Lambda metrics are the most interesting from an SLI perspective because throttles are a distinct failure mode from errors.

- `Errors` — function execution failures
- `Throttles` — requests Lambda couldn't execute because you hit the concurrency limit. Throttles don't appear in error counts by default, so you need to explicitly monitor them
- `Duration` — the `p99` tells you how much your slowest executions are affecting the tail of your latency distribution

[PAUSE — transition]

**NARRATOR:**
Now, all of this data lives in CloudWatch. The question is: how do you get it into Grafana, alongside the application metrics from your services, so you can have a single unified view?

---

## [SECTION 3: ADOT — THE BRIDGE — 7:30–10:30]

[SCREEN: ADOT architecture diagram — services → collector → multiple backends]

**NARRATOR:**
The answer is AWS Distro for OpenTelemetry — ADOT. This is a hardened, AWS-supported distribution of the OpenTelemetry Collector, and it's the most important piece of infrastructure in this module.

Here's the architecture.

[ANIMATE: Flow diagram builds piece by piece]

Your services emit telemetry in OpenTelemetry format — the same OTLP protocol that's now the industry standard. The ADOT Collector receives it. And then — this is the key — it fans out to multiple backends simultaneously.

- CloudWatch Metrics — for AWS-native alarming and auto-scaling triggers
- Amazon Managed Prometheus — for your existing PromQL queries and Grafana dashboards
- AWS X-Ray — for distributed traces

Same data, three consumers. And the critical result: the Grafana dashboards you built in Module 1 continue to work unchanged. The SLO calculation recording rules from Module 2 continue to work unchanged. You're extending the stack, not replacing it.

[SCREEN: ADOT collector YAML configuration]

**NARRATOR:**
Let's look at the collector configuration. You'd deploy this as a sidecar container alongside your application in ECS, or as a DaemonSet in EKS.

[HIGHLIGHT: receivers section]

The receivers section handles inbound data. `otlp` receives telemetry from your services over gRPC or HTTP. `awscontainerinsightreceiver` automatically collects container-level CPU, memory, and network metrics from ECS or EKS — that's your USE methodology data for the container layer.

[HIGHLIGHT: processors section]

The `resourcedetection` processor is a small gem. It automatically discovers your AWS context — which ECS cluster, which EC2 instance, which environment — and adds those as labels to every metric and trace. This means your metrics arrive in Prometheus pre-labeled with `cluster`, `task_definition`, and `container_name`, just like you'd manually configure in Prometheus's `ec2_sd_configs`.

[HIGHLIGHT: exporters section]

The exporters are where the fan-out happens. `awscloudwatch` sends metrics to CloudWatch. `prometheusremotewrite` sends them to Amazon Managed Prometheus using SigV4 authentication — the standard AWS IAM-based request signing. And `awsxray` sends traces to X-Ray.

[PAUSE]

**NARRATOR:**
For AWS-managed services that don't emit OTLP — RDS, SQS, ElastiCache — we use CloudWatch Metric Streams.

[SCREEN: Metric Streams pipeline diagram]

Metric Streams continuously forward CloudWatch metrics to a Kinesis Data Firehose delivery stream, which writes them to Amazon Managed Prometheus in OpenTelemetry format. The latency is roughly 2–3 minutes, which is acceptable for SLO calculations over 30-day windows but too slow for real-time alerting. For alerting on managed service metrics, use CloudWatch Composite Alarms directly — we'll cover those in Lesson 6.2.

---

## [SECTION 4: X-RAY TRACING — 10:30–12:30]

[SCREEN: X-Ray Service Map in AWS Console]

**NARRATOR:**
The last piece of the observability stack is distributed tracing with X-Ray. In Module 1.3, we talked about the correlation problem — when a request fails, how do you know which service caused it? X-Ray solves this by generating a Service Map from trace data.

[SCREEN: X-Ray Service Map with annotated nodes]

This Service Map is generated automatically. Every node is a service or AWS resource. Every edge is a call between them. The color coding shows error rate and latency percentiles — you can see, at a glance, which service in the call chain is degraded.

For your Python services, adding X-Ray instrumentation extends the instrumentation patterns from Module 1.2. You add the `aws_xray_sdk` package, and then you can annotate traces with business context:

[SCREEN: Python code example]

```python
@xray_recorder.capture('checkout_transaction')
def process_checkout(order_id: str):
    xray_recorder.current_segment().put_annotation('order_tier', 'premium')
```

[HIGHLIGHT: annotation]

That `order_tier` annotation means you can filter your X-Ray traces to show only premium-tier checkout failures. This is the AWS equivalent of Prometheus label selectors — cardinality applied to traces.

---

## [OUTRO — 12:30–13:30]

[SCREEN: Final unified architecture diagram — all five layers connected]

**NARRATOR:**
Let's recap the architecture you've built.

CloudWatch is your telemetry bus. AWS-managed services push metrics into it automatically. Your application code sends telemetry to ADOT, which fans out to CloudWatch and Amazon Managed Prometheus simultaneously. Metric Streams bridges AWS-managed service metrics into Prometheus. And X-Ray gives you the trace-level view across all service boundaries.

[HIGHLIGHT: Grafana dashboard]

And the result: one Grafana dashboard, fed by Amazon Managed Prometheus, shows you application metrics, container metrics, and AWS infrastructure metrics — all in the same PromQL-based visualization you already know how to build.

[PAUSE]

In Lesson 6.2, we take all of these metric signals and define Service Level Objectives on top of them using AWS-native tooling — CloudWatch Composite Alarms, Application Signals, and CloudWatch Synthetics. The SLO math from Module 2 doesn't change. The AWS layer around it does.

[SCREEN: CTA]

The interactive tool for this lesson — the AWS Observability Architecture Planner — lets you select your services and generate the ADOT configuration automatically. Experiment with different combinations before you build the real thing.

---

*[END OF SCRIPT]*

---

## Timing Breakdown

| Section | Content | Target Time |
|---------|---------|-------------|
| Intro | Course connection + tension | 0:45 |
| Section 1 | Five observability layers | 3:00 |
| Section 2 | RED/USE metrics per service | 3:45 |
| Section 3 | ADOT + Metric Streams | 3:00 |
| Section 4 | X-Ray tracing | 2:00 |
| Outro | Recap + teaser | 1:00 |
| **Total** | | **~13:30** |
