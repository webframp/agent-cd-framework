# AWS CloudWatch Integration Guide

How agents interpret CloudWatch metrics and alarms.

---

## Key Metrics by Service

### Application Load Balancer (ALB)

| Metric | What It Means | Alert When |
|--------|---------------|------------|
| `RequestCount` | Total requests | Sudden drop = possible issue |
| `HTTPCode_Target_5XX_Count` | Backend errors | > 1% of requests |
| `HTTPCode_ELB_5XX_Count` | Load balancer errors | Any sustained |
| `TargetResponseTime` | Backend latency | > 2x baseline |
| `HealthyHostCount` | Healthy targets | < expected replicas |
| `UnHealthyHostCount` | Unhealthy targets | > 0 for extended period |

**Useful query**:
```
SELECT AVG(TargetResponseTime) 
FROM SCHEMA("AWS/ApplicationELB", LoadBalancer, TargetGroup)
WHERE LoadBalancer = 'app/my-alb/1234567890'
GROUP BY TargetGroup
ORDER BY AVG() DESC
```

### EKS / Container Insights

| Metric | What It Means | Alert When |
|--------|---------------|------------|
| `pod_cpu_utilization` | CPU usage % | > 80% sustained |
| `pod_memory_utilization` | Memory usage % | > 85% |
| `pod_network_rx_bytes` | Incoming traffic | Anomaly from baseline |
| `pod_number_of_container_restarts` | Crashes | > 0 |
| `node_cpu_utilization` | Node CPU | > 80% |
| `node_memory_utilization` | Node memory | > 80% |

### RDS (PostgreSQL)

| Metric | What It Means | Alert When |
|--------|---------------|------------|
| `CPUUtilization` | Database CPU | > 80% |
| `FreeableMemory` | Available RAM | < 1GB |
| `DatabaseConnections` | Active connections | > 80% of max |
| `ReadLatency` / `WriteLatency` | I/O latency | > 20ms |
| `FreeStorageSpace` | Disk space | < 20% |
| `ReplicaLag` | Replication delay | > 30 seconds |

### ElastiCache (Redis)

| Metric | What It Means | Alert When |
|--------|---------------|------------|
| `CPUUtilization` | CPU usage | > 65% (single-threaded!) |
| `DatabaseMemoryUsagePercentage` | Memory used | > 80% |
| `CacheHitRate` | Cache effectiveness | Sudden drop |
| `Evictions` | Items removed for space | Increasing |
| `CurrConnections` | Client connections | Approaching limit |

### OpenSearch

| Metric | What It Means | Alert When |
|--------|---------------|------------|
| `ClusterStatus.green` | All shards healthy | = 0 |
| `ClusterStatus.yellow` | Replicas missing | = 1 (warn) |
| `ClusterStatus.red` | Primary shards missing | = 1 (critical) |
| `FreeStorageSpace` | Available disk | < 20% |
| `JVMMemoryPressure` | Heap usage | > 80% |
| `CPUUtilization` | CPU usage | > 80% |
| `IndexingLatency` | Write latency | > 50ms |
| `SearchLatency` | Query latency | > 100ms |

## CloudWatch Logs Insights

### Common Queries

**Error count by service**:
```
fields @timestamp, @message
| filter @message like /ERROR/
| stats count() as errors by bin(5m)
```

**Slow requests**:
```
fields @timestamp, @message, duration_ms
| filter duration_ms > 1000
| sort @timestamp desc
| limit 100
```

**Recent errors with context**:
```
fields @timestamp, @message, @logStream
| filter @message like /Exception|Error|FATAL/
| sort @timestamp desc
| limit 50
```

**Request patterns**:
```
fields @timestamp, method, path, status_code
| stats count() by status_code, path
| sort count desc
```

## Alarms

### Understanding Alarm States

| State | Meaning | Action |
|-------|---------|--------|
| `OK` | Within threshold | None |
| `ALARM` | Threshold exceeded | Investigate |
| `INSUFFICIENT_DATA` | Not enough data | Check data source |

### Standard Alarm Patterns

**Error rate**:
```yaml
MetricName: HTTPCode_Target_5XX_Count
Threshold: 10
EvaluationPeriods: 3
DatapointsToAlarm: 2
ComparisonOperator: GreaterThanThreshold
TreatMissingData: notBreaching
```

**Latency**:
```yaml
MetricName: TargetResponseTime
Statistic: p99
Threshold: 2.0  # seconds
EvaluationPeriods: 3
DatapointsToAlarm: 2
```

## Dashboards

### Creating Useful Views

Agents should know how to read existing dashboards. Key sections:

1. **Service Health**: Error rates, latency, request volume
2. **Infrastructure**: CPU, memory, disk across services
3. **Dependencies**: Database, cache, external service health
4. **Business Metrics**: Transactions, user actions, conversions

### Correlating Metrics

When investigating issues:

1. **Start with symptom**: Error rate spike? Latency increase?
2. **Check timing**: When did it start?
3. **Correlate with deployments**: Any deploys at that time?
4. **Check dependencies**: Is a downstream service unhealthy?
5. **Drill down**: Which endpoint? Which pod?

## CloudWatch vs Datadog

If your system uses both:

| Use Case | CloudWatch | Datadog |
|----------|------------|--------|
| AWS service metrics | Primary | Mirror |
| Application metrics | Basic | Primary |
| Custom dashboards | Limited | Preferred |
| Alerting | SNS integration | Richer routing |
| Log search | Log Insights | Log Management |
| Tracing | X-Ray | APM |

See [datadog integration](../datadog/AGENT_DATADOG.md) for Datadog-specific guidance.

## CLI Commands

### Get Recent Alarms

```bash
aws cloudwatch describe-alarms \
  --state-value ALARM \
  --query 'MetricAlarms[].{Name:AlarmName,State:StateValue,Reason:StateReason}'
```

### Get Metric Data

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/ApplicationELB \
  --metric-name HTTPCode_Target_5XX_Count \
  --dimensions Name=LoadBalancer,Value=app/my-alb/123 \
  --start-time $(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%SZ) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%SZ) \
  --period 300 \
  --statistics Sum
```

### Search Logs

```bash
aws logs filter-log-events \
  --log-group-name /aws/eks/cluster/application \
  --filter-pattern "ERROR" \
  --start-time $(date -d '1 hour ago' +%s000) \
  --limit 100
```
