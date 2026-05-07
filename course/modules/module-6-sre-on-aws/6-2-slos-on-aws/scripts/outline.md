# Module 6.2: Defining SLOs on AWS Services — Content Outline

## Script Configuration
**Template Type**: Hands-On Implementation Template  
**Duration**: 10–14 minutes  
**Audience**: SREs implementing SLOs in AWS production environments  
**Prerequisites**: Module 2 (SLO/SLI Mastery) + Lesson 6.1 (AWS Observability Stack)  
**Learning Objectives**:
1. Implement availability SLIs using CloudWatch Synthetics canary scripts
2. Implement latency SLIs using ALB TargetResponseTime percentile metrics
3. Configure CloudWatch Composite Alarms to express multi-condition SLO violations
4. Use CloudWatch Application Signals to get automatic RED metrics for Java, Python, and Node.js services
5. Calculate error budgets using CloudWatch Metric Math — replicating Module 2's burn rate formulas in AWS-native syntax

---

## Content Structure

### Opening Hook (30 seconds)
**Connection to Module 2**: "In Module 2.1, you defined SLOs collaboratively with stakeholders. In Module 2.3, you implemented them in Prometheus. The concepts — SLIs, error budgets, burn rates — are identical on AWS. The implementation surface changes. Let me show you exactly how that translation works."

---

### Section 1: SLI Implementation Patterns on AWS (3–4 minutes)

**The four SLI categories from Module 2.3, mapped to AWS primitives**:

| SLI Category | Module 2 Implementation | AWS Implementation |
|-------------|------------------------|-------------------|
| Availability | `rate(http_requests_total{status=~"5.."}[5m])` | ALB `HTTPCode_Target_5XX_Count` / `RequestCount` |
| Latency | `histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))` | ALB `TargetResponseTime` p99 extended statistic |
| Throughput | `rate(jobs_processed_total[1m])` | SQS `NumberOfMessagesDeleted` per minute |
| Freshness | Custom Prometheus metric | CloudWatch Synthetics canary last-success timestamp |

#### SLI 1: Availability from ALB Metrics

**CloudWatch Metric Math expression** (equivalent to Prometheus error rate):
```
# Error rate over 5-minute window
error_rate = m2 / m1 * 100

Where:
  m1 = AWS/ApplicationELB:RequestCount (SUM, 5min)
  m2 = AWS/ApplicationELB:HTTPCode_Target_5XX_Count (SUM, 5min)

# Availability SLI = 1 - error_rate
availability = (1 - (m2 / m1)) * 100
```

**CloudWatch Alarm on the Metric Math expression**:
```json
{
  "AlarmName": "checkout-api-availability-slo-breach",
  "ComparisonOperator": "LessThanThreshold",
  "Threshold": 99.9,
  "EvaluationPeriods": 3,
  "DatapointsToAlarm": 2,
  "Metrics": [
    {
      "Id": "m1",
      "MetricStat": {
        "Metric": {
          "Namespace": "AWS/ApplicationELB",
          "MetricName": "RequestCount",
          "Dimensions": [{"Name": "TargetGroup", "Value": "targetgroup/checkout-api/abc123"}]
        },
        "Period": 300,
        "Stat": "Sum"
      }
    },
    {
      "Id": "m2",
      "MetricStat": {
        "Metric": {
          "Namespace": "AWS/ApplicationELB",
          "MetricName": "HTTPCode_Target_5XX_Count",
          "Dimensions": [{"Name": "TargetGroup", "Value": "targetgroup/checkout-api/abc123"}]
        },
        "Period": 300,
        "Stat": "Sum"
      }
    },
    {
      "Id": "availability",
      "Expression": "(1 - (m2 / m1)) * 100",
      "Label": "Availability %"
    }
  ]
}
```

#### SLI 2: Latency from ALB Extended Statistics

**CloudWatch alarm using p99 latency**:
```json
{
  "AlarmName": "checkout-api-latency-p99-slo-breach",
  "MetricName": "TargetResponseTime",
  "Namespace": "AWS/ApplicationELB",
  "ExtendedStatistic": "p99",
  "Period": 60,
  "ComparisonOperator": "GreaterThanThreshold",
  "Threshold": 1.0,
  "EvaluationPeriods": 5,
  "DatapointsToAlarm": 3
}
```
**Note**: Threshold is in seconds. `1.0` = 1000ms. Match to your SLO from Module 2.

---

### Section 2: CloudWatch Synthetics for Black-Box SLIs (2–3 minutes)

**Connection to Module 1.3** (Black Box monitoring): CloudWatch Synthetics is the managed implementation of the synthetic transaction monitoring pattern from Module 1.3.

**Canary script types**:
- **Heartbeat monitor**: Simple GET request, validates HTTP 200 and response time
- **API canary**: POST to checkout endpoint with synthetic payload, validates response body
- **GUI canary**: Puppeteer script that clicks through the checkout flow

**Example API canary** (Node.js):
```javascript
// CloudWatch Synthetics canary — checkout API
const synthetics = require('Synthetics');
const log = require('SyntheticsLogger');

const checkoutApiCanary = async function () {
  // This is your black-box SLI from Module 1.3 — external perspective
  const requestOptions = {
    hostname: 'checkout-api.internal.example.com',
    method: 'POST',
    path: '/api/checkout',
    port: 443,
    protocol: 'https:',
    body: JSON.stringify({
      user_id: 'canary-test-user',
      items: [{ product_id: 'SRE-COURSE-001', quantity: 1 }],
      payment_method: 'test_card'
    }),
    headers: {
      'Content-Type': 'application/json',
      'X-Synthetics-Canary': 'true'  // Flag canary traffic in your metrics
    }
  };

  // SLI measurement: latency
  const startTime = Date.now();
  const response = await synthetics.executeHttpStep('Checkout API Health Check', requestOptions);
  const latencyMs = Date.now() - startTime;

  // SLI assertion: availability
  if (response.statusCode !== 200) {
    throw new Error(`Checkout API returned ${response.statusCode} — SLO breach`);
  }

  // SLI assertion: latency
  if (latencyMs > 1000) {
    throw new Error(`Checkout API latency ${latencyMs}ms exceeds 1000ms SLO threshold`);
  }

  // Publish custom metric for error budget tracking
  await synthetics.publishCustomMetric(
    'SREMasterclass/SLO',
    'CheckoutSyntheticLatency',
    'Milliseconds',
    latencyMs
  );

  log.info(`Checkout canary: ${response.statusCode}, ${latencyMs}ms`);
};

exports.handler = async () => {
  return await checkoutApiCanary();
};
```

**Canary schedule**: Run every 1 minute for tight SLO monitoring. At 99.9% availability, you can afford ~43 minutes of failure per month — a 1-minute canary gives you detection within 1–2 minutes.

---

### Section 3: CloudWatch Application Signals (2 minutes)

**What it is**: Application Signals is a new AWS capability (GA 2024) that automatically instruments your application for RED metrics — without code changes — using the OpenTelemetry auto-instrumentation agent.

**Supported runtimes**: Java (Corretto 8+), Python 3.8+, Node.js 14+, .NET 6+

**What it produces automatically**:
- `aws.applicationinsights.latency` — p50, p75, p90, p99 per operation
- `aws.applicationinsights.fault` — fault rate (5xx equivalent)
- `aws.applicationinsights.error` — error rate (4xx equivalent)
- `aws.applicationinsights.availability` — synthetic and real-user availability

**Enabling for ECS (Python)**:
```json
{
  "containerDefinitions": [
    {
      "name": "checkout-service",
      "image": "your-account.dkr.ecr.us-east-1.amazonaws.com/checkout:latest",
      "environment": [
        {"name": "OTEL_PYTHON_CONFIGURATOR", "value": "aws_configurator"},
        {"name": "OTEL_TRACES_EXPORTER", "value": "otlp"},
        {"name": "OTEL_EXPORTER_OTLP_ENDPOINT", "value": "http://localhost:4317"},
        {"name": "OTEL_SERVICE_NAME", "value": "checkout-service"},
        {"name": "OTEL_RESOURCE_ATTRIBUTES", "value": "deployment.environment=production"}
      ]
    },
    {
      "name": "adot-collector",
      "image": "public.ecr.aws/aws-observability/aws-otel-collector:latest",
      "essential": false
    }
  ]
}
```

**Teaching moment**: Application Signals gives you the same data as the manual Prometheus instrumentation you wrote in Module 1.2 — but automatically. The tradeoff: it's less customizable and only works for supported runtimes.

---

### Section 4: Error Budget Tracking with CloudWatch Metric Math (2–3 minutes)

**Replicating Module 2.4 error budget math in CloudWatch Metric Math**:

```
# Monthly error budget calculation
# Target: 99.9% availability = 0.1% error budget
# Monthly window: 30 days = 2,592,000 seconds

Budget exhaustion % = (actual_error_minutes / total_allowed_error_minutes) * 100

Where:
  total_allowed_error_minutes = 30 * 24 * 60 * (1 - 0.999) = 43.2 minutes/month
```

**CloudWatch Metric Math for burn rate**:
```
# Fast burn rate (1-hour window) — matches Module 2.4 short window
m1 = AWS/ApplicationELB:HTTPCode_Target_5XX_Count (SUM, 60 min)
m2 = AWS/ApplicationELB:RequestCount (SUM, 60 min)
error_rate_1h = m1 / m2

# Monthly error budget rate (as fraction)
monthly_budget_fraction = 0.001  # 0.1% for 99.9% SLO

# Burn rate (how fast we're consuming budget relative to allowed)
burn_rate = error_rate_1h / monthly_budget_fraction

# Alert threshold: burn rate > 14.4 means budget exhausted in <2 hours
# (This is the "2% budget in 1 hour" rule from Module 2.4)
```

**Composite Alarm** that implements both fast and slow burn windows:
```json
{
  "AlarmName": "checkout-slo-error-budget-burn",
  "AlarmRule": "(ALARM(checkout-fast-burn-1h) AND ALARM(checkout-fast-burn-5m)) OR (ALARM(checkout-slow-burn-6h) AND ALARM(checkout-slow-burn-30m))",
  "AlarmDescription": "Multi-window burn rate alert from Module 2.4 — implemented in CloudWatch Composite Alarms"
}
```

**This is the key insight**: The multi-window burn rate alerting strategy from Module 2.6 maps directly to CloudWatch Composite Alarms with ALARM() rule syntax.

---

### Workshop Exercise: SLO Implementation Checklist

**For students building their first AWS SLO**:

1. **Identify your SLI source**:
   - [ ] ALB metrics for HTTP services
   - [ ] CloudWatch Synthetics for black-box validation
   - [ ] Application Signals for auto-instrumented services
   - [ ] Custom CloudWatch metrics for business-level SLIs

2. **Define your Metric Math expression** for availability/latency calculation

3. **Create individual alarms** for fast burn (5m + 1h windows) and slow burn (30m + 6h windows)

4. **Create Composite Alarm** combining individual alarms with the multi-window rule

5. **Wire to action**: SNS → PagerDuty/Slack OR EventBridge → SSM Automation runbook

---

## Interactive Tool: CloudWatch SLO Calculator

**Tool name**: `cloudwatch-slo-calculator.html`  
**Purpose**: Replicate the error budget calculator from Module 2 but with CloudWatch Metric Math syntax output

**Inputs**:
- Service type (ALB / SQS / Lambda / Custom)
- SLO target (99%, 99.5%, 99.9%, 99.95%, 99.99%)
- SLO window (7 days / 28 days / 30 days)
- Primary SLI (availability / latency / throughput)
- Latency threshold (ms) if latency SLO selected

**Outputs**:
- Error budget in minutes/month
- CloudWatch Metric Math expression (copy-paste ready)
- Alarm thresholds for fast burn (5m, 1h) and slow burn (30m, 6h)
- CloudWatch Composite Alarm rule syntax
- SNS notification setup instructions

---

## Technical Validation Requirements

1. **CloudWatch Metric Math syntax**: All expressions use valid CloudWatch Metric Math operators
2. **Extended statistics**: `p99` is valid for ALB TargetResponseTime — verify percentile syntax
3. **Composite Alarm rule syntax**: `ALARM()`, `AND`, `OR` are valid CloudWatch Composite Alarm operators
4. **Application Signals GA status**: Confirm Application Signals is GA (not preview) for listed runtimes
5. **Canary runtime versions**: Verify `syn-nodejs-puppeteer-7.0` is current supported runtime version
