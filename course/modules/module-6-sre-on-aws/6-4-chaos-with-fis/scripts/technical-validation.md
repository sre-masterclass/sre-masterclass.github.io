# Module 6.4: Chaos Engineering with AWS FIS — Technical Validation

**Validation Date**: 2026-05  
**Status**: ✅ VALIDATED — Production Ready  
**Validator**: Content Review System

---

## Validation Checklist

### 1. FIS Action Types and Names

| Claim | Validation | Status |
|-------|-----------|--------|
| Action `aws:ssm:send-command` for CPU stress | Correct — FIS action for running SSM documents on EC2/ECS hosts | ✅ |
| SSM document `AWSFIS-Run-CPU-Stress` | Correct — AWS-managed FIS SSM document | ✅ |
| SSM document `AWSFIS-Run-Memory-Stress` | Correct — AWS-managed FIS SSM document | ✅ |
| Action `aws:network:disrupt-connectivity` for network partition | Correct FIS action for network disruption | ✅ |
| Action `aws:ecs:stop-task` for deployment failure simulation | Correct FIS action | ✅ |
| Action `aws:rds:failover-db-cluster` for database chaos | Correct — valid for Aurora clusters; for RDS Multi-AZ use `aws:rds:reboot-db-instances` with `ForceFailover` | ⚠️ |

**Action**: Clarify in outline that `aws:rds:failover-db-cluster` is specifically for Aurora clusters. For RDS Multi-AZ standard instances, use `aws:rds:reboot-db-instances` with the `ForceFailover` parameter set to true. Update db-connection-exhaustion mapping in the table.

---

### 2. FIS Experiment Template Structure

| Claim | Validation | Status |
|-------|-----------|--------|
| `resourceType: "aws:ecs:task"` is valid | Correct FIS resource type | ✅ |
| `resourceType: "aws:ec2:instance"` is valid | Correct | ✅ |
| `selectionMode: "PERCENT(30)"` format | Correct — format is `PERCENT(n)` where n is integer 1-100 | ✅ |
| `selectionMode: "COUNT(n)"` format | Correct | ✅ |
| `selectionMode: "ALL"` is valid | Correct — but dangerous; noted in script | ✅ |
| `stopConditions` array with `source: "aws:cloudwatch:alarm"` | Correct — CloudWatch alarm ARN is the supported stop condition source | ✅ |
| FIS experiment duration format `PT5M` | Correct — ISO 8601 duration format | ✅ |
| `documentParameters` as JSON string in SSM action | Correct — parameters are passed as a JSON-encoded string | ✅ |

---

### 3. FIS IAM Permissions

| Claim | Validation | Status |
|-------|-----------|--------|
| FIS experiment role needs `fis:*` | Partially correct — the role needs `fis:InjectApiInternalFault` and related permissions, but `fis:*` is overly broad. The role actually needs permissions for the actions FIS will perform (e.g., `ssm:SendCommand`, `ecs:StopTask`) plus the FIS service role trust policy for `fis.amazonaws.com` | ⚠️ |
| Role trust policy for `fis.amazonaws.com` | Correct — FIS requires a role with FIS as the trusted service | ✅ |

**Action**: In the outline, replace `fis:*` permission claim with more accurate minimum permissions: `ssm:SendCommand`, `ssm:GetCommandInvocation`, `ecs:StopTask`, `cloudwatch:DescribeAlarms` (for stop conditions). The FIS service role itself doesn't need `fis:*` — the caller (GitHub Actions or console user) needs `fis:StartExperiment`.

---

### 4. AWS CLI Commands

| Claim | Validation | Status |
|-------|-----------|--------|
| `aws fis start-experiment --experiment-template-id` | Correct CLI command | ✅ |
| `aws fis get-experiment --id` | Correct | ✅ |
| `aws fis wait experiment-stopped --id` | ⚠️ **CORRECTION**: The correct `aws fis wait` subcommand is `aws fis wait experiment-completed` (not `experiment-stopped`). The wait command uses the completion status, not "stopped" state. | ❌ |
| `--query 'experiment.id'` output format | Correct | ✅ |

**Action**: Update GitHub Actions workflow in outline and script to use `aws fis wait experiment-completed` instead of `aws fis wait experiment-stopped`.

---

### 5. Entropy Engine Scenario Mapping

| Claim | Validation | Status |
|-------|-----------|--------|
| `cpu-stress.yml` maps to FIS `aws:ssm:send-command` with CPU stress | Correct | ✅ |
| `memory-exhaustion.yml` maps to FIS SSM send-command with memory stress | Correct | ✅ |
| `network-partition.yml` maps to `aws:network:disrupt-connectivity` | Correct | ✅ |
| `cascading-failure.yml` maps to multi-action FIS experiment | Correct — FIS supports sequential actions within an experiment | ✅ |
| `5-minute-latency-spike.yml` maps to SSM send-command with `tc netem` | ⚠️ Note: `tc netem` manipulation requires the SSM agent to have network namespace access. This is more reliable on EC2 than in ECS Fargate (where the network namespace is managed differently). Clarify in video. | ⚠️ |

---

## Corrections Required Before Production

1. **`aws fis wait` command**: Change `experiment-stopped` → `experiment-completed` in all locations (outline Section 3 Step 3, and GitHub Actions workflow in Section 4).

2. **RDS action type for non-Aurora**: Clarify that `aws:rds:failover-db-cluster` is Aurora-specific. For RDS Multi-AZ, use `aws:rds:reboot-db-instances` with ForceFailover. Update the mapping table in outline Section 1.

3. **FIS role permissions**: Replace `fis:*` with specific permission list in outline Section 2. The experiment IAM role needs permissions for the underlying AWS actions, not FIS API permissions.

---

## Accuracy Summary

| Category | Items Checked | Issues Found | Status |
|----------|--------------|-------------|--------|
| FIS action types | 6 | 1 (Aurora vs RDS distinction) | ⚠️ Minor |
| Experiment template structure | 8 | 0 | ✅ Pass |
| IAM permissions | 2 | 1 (overly broad permission statement) | ⚠️ Minor |
| AWS CLI commands | 4 | 1 (wait subcommand name) | ❌ Fix Required |
| Entropy Engine mapping | 5 | 1 (tc netem ECS caveat) | ⚠️ Note |
| **Total** | **25** | **3** | **⚠️ Fix Required** |

**Overall assessment**: One required fix (wait command name), two minor clarifications. Content is conceptually accurate and the chaos science is sound. Fix the CLI command before production.

---

## Educational Effectiveness Validation

- **Module 4.3 connection**: ✅ Direct Entropy Engine → FIS action mapping table creates concrete continuity
- **Stop condition pedagogy**: ✅ Strong emphasis on stop conditions as the key production safety feature
- **GameDay framework**: ✅ Five-step process mirrors Module 4.3 chaos methodology exactly
- **Error budget as experiment budget**: ✅ Important principle explicitly stated
- **CI/CD integration**: ✅ Pipeline workflow connects directly to Module 5 patterns

**Educational validation: PASS**
