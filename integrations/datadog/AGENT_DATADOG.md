# Datadog Integration Guide

How agents use Datadog for monitoring, alerting, and diagnostics.

---

## Datadog Overview

Datadog provides:
- **Infrastructure Monitoring**: Host and container metrics
- **APM**: Distributed tracing
- **Log Management**: Centralized logging
- **Monitors**: Alerting
- **Dashboards**: Visualization

## Key Concepts

### Metrics

Metrics are time-series data points:

```
service.request.count{service:api-gateway, env:production}
service.request.latency{service:api-gateway, env:production, percentile:99}
service.error.count{service:api-gateway, env:production}
```

### Tags

Tags add dimensions to metrics:

| Tag | Purpose |
|-----|--------|
| `service:name` | Which service |
| `env:production` | Environment |
| `version:1.2.3` | Code version |
| `host:ip-10-0-1-5` | Specific host |
| `kube_deployment:api` | Kubernetes deployment |

### Monitors (Alerts)

Monitors watch metrics and trigger alerts:

- **Threshold**: Metric exceeds value
- **Anomaly**: Metric deviates from baseline
- **Outlier**: One instance differs from peers
- **Forecast**: Metric will exceed value soon

## Reading Dashboards

### Service Overview Dashboard

```
┌───────────────────────────────────────────────────┐
│  Request Rate          Error Rate           Latency    │
│  [  ╱‾‾‾╲‾ ]           [___╲___]            [  ╱───] │
│    500/sec              0.1%                 50ms p99   │
├───────────────────────────────────────────────────┤
│  Top Endpoints by Error Rate                           │
│  POST /api/checkout    2.3%  ██████████                 │
│  GET /api/products     0.5%  ██                          │
│  GET /api/users        0.1%  █                           │
├───────────────────────────────────────────────────┤
│  Deployments       │  Downstream Dependencies           │
│  v1.2.3 @ 14:30    │  auth-service: ✅ healthy           │
│  v1.2.2 @ 10:15    │  postgres: ✅ healthy               │
│                    │  redis: ✅ healthy                  │
└───────────────────────────────────────────────────┘
```

### What to Look For

1. **Request rate**: Is traffic normal?
2. **Error rate**: Any spike correlating with deploys?
3. **Latency**: p50 vs p99 - high p99 with normal p50 = some requests slow
4. **Deployment markers**: When was last deploy?
5. **Dependencies**: Is a downstream service causing issues?

## APM (Distributed Tracing)

### Using Traces

Traces show request flow across services:

```
[api-gateway] ──── 50ms ──────────────────────────
    └── [auth-service] ── 10ms ──
    └── [product-service] ── 25ms ──────
            └── [postgres] ── 15ms ──
    └── [redis] ── 2ms ──
```

### Finding Problematic Traces

1. **Filter by error**: `status:error`
2. **Filter by latency**: `duration:>1s`
3. **Filter by endpoint**: `resource_name:"POST /api/checkout"`
4. **Filter by version**: `version:1.2.3`

### Trace Analysis

When viewing a trace:

1. **Find the slow span**: Where is time spent?
2. **Check errors**: Red spans indicate errors
3. **Look at span tags**: Request parameters, user IDs
4. **Check logs**: Correlated logs show context

## Log Management

### Log Search Syntax

```
# Basic search
service:api-gateway status:error

# With time
service:api-gateway status:error @timestamp:[now-1h TO now]

# Specific field
service:api-gateway @http.status_code:500

# Regex
service:api-gateway @message:*NullPointer*

# Exclude
service:api-gateway -@level:debug
```

### Useful Log Patterns

**Find errors with stack traces**:
```
service:api-gateway status:error @message:*Exception*
```

**Find slow requests**:
```
service:api-gateway @duration:>1000
```

**Find requests for specific user**:
```
service:api-gateway @usr.id:12345
```

**Correlate with trace**:
```
trace_id:abc123def456
```

## Monitors (Alerting)

### Understanding Monitor States

| State | Meaning |
|-------|--------|
| `OK` | Within threshold |
| `Warn` | Warning threshold exceeded |
| `Alert` | Critical threshold exceeded |
| `No Data` | Metric not reporting |

### Common Monitor Types

**Error rate monitor**:
```
sum:trace.http.request.errors{service:api-gateway}.as_rate() / 
sum:trace.http.request.hits{service:api-gateway}.as_rate() > 0.01
```

**Latency monitor (p99)**:
```
percentile:trace.http.request.duration{service:api-gateway}.p99 > 500
```

**Anomaly detection**:
```
anomaly(avg:system.cpu{service:api-gateway}, 'basic', 2)
```

### When Monitors Fire

1. **Don't panic** - Read the monitor description
2. **Check timeline** - When did it start?
3. **Correlate with deploys** - Recent changes?
4. **Check dependencies** - Downstream issue?
5. **Look at related monitors** - Is this isolated?

## Investigating Incidents

### Workflow

```
1. Alert fires
      ↓
2. Check monitor details (what metric, what threshold)
      ↓
3. Open service dashboard (overall health)
      ↓
4. Check recent deployments (correlation)
      ↓
5. Find error traces (root cause)
      ↓
6. Check correlated logs (context)
      ↓
7. Identify fix or escalate
```

### Key Questions to Answer

1. **What is the impact?**
   - Error rate? Latency? Availability?
   - Which users/endpoints affected?

2. **When did it start?**
   - Check event overlay on graphs
   - Look for deployment markers

3. **What changed?**
   - Recent deploys
   - Config changes
   - Traffic pattern changes

4. **Is it getting worse or better?**
   - Look at trend, not just current value

## Datadog API

### Query Metrics

```bash
curl -X GET "https://api.datadoghq.com/api/v1/query" \
  -H "DD-API-KEY: ${DD_API_KEY}" \
  -H "DD-APPLICATION-KEY: ${DD_APP_KEY}" \
  -d "from=$(date -d '1 hour ago' +%s)" \
  -d "to=$(date +%s)" \
  -d "query=avg:trace.http.request.duration{service:api-gateway}"
```

### Get Active Monitors

```bash
curl -X GET "https://api.datadoghq.com/api/v1/monitor" \
  -H "DD-API-KEY: ${DD_API_KEY}" \
  -H "DD-APPLICATION-KEY: ${DD_APP_KEY}" \
  -d "monitor_tags=service:api-gateway"
```

### Mute/Unmute Monitor

```bash
# Mute for 1 hour
curl -X POST "https://api.datadoghq.com/api/v1/monitor/${MONITOR_ID}/mute" \
  -H "DD-API-KEY: ${DD_API_KEY}" \
  -H "DD-APPLICATION-KEY: ${DD_APP_KEY}" \
  -d "end=$(date -d '1 hour' +%s)"
```

## Agent Best Practices

1. **Start with dashboards** - Get the big picture first
2. **Use time correlation** - Align metric changes with events
3. **Follow the trace** - Distributed tracing shows causation
4. **Check before deploying** - Is the service already unhealthy?
5. **Monitor after deploying** - Watch metrics for 5+ minutes
6. **Document findings** - Link to relevant Datadog views in incident reports
