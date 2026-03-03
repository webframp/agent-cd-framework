# System Topology

Service dependencies and deployment ordering.

---

## Dependency Graph

```
api-gateway
├── auth-service (sync, required)
│   └── PostgreSQL (auth_db)
├── product-service (sync, required)
│   ├── PostgreSQL (products_db)
│   └── OpenSearch (products_index)
└── order-service (sync, required)
    ├── PostgreSQL (orders_db)
    ├── auth-service (sync, required)
    └── product-service (sync, required)
```

## Failure Impact

| If This Fails | Impact |
|---------------|--------|
| PostgreSQL | Complete outage |
| auth-service | No logins, no authenticated requests |
| api-gateway | Complete outage |
| product-service | No browsing, no search |
| order-service | No checkout |
| OpenSearch | Degraded search (fallback to DB) |

## Deployment Order

### For Breaking API Changes

If service A depends on service B, and B's API is changing:

```
1. B: Deploy new endpoint (expand)
2. A: Update to use new endpoint  
3. B: Deprecate old endpoint
4. (wait deprecation period)
5. B: Remove old endpoint (contract)
```

### For Database Schema Changes

```
1. Deploy code that handles both schemas
2. Run migration (off-peak)
3. Deploy code that uses new schema
4. (optional) Remove old schema support
```

## Health Check Endpoints

| Service | Health | Ready |
|---------|--------|-------|
| api-gateway | /health | /ready |
| auth-service | /health | /ready |
| product-service | /health | /ready |
| order-service | /health | /ready |

## Key Dashboards

| Service | Dashboard |
|---------|-----------|
| Overview | https://app.datadoghq.com/dashboard/abc-overview |
| api-gateway | https://app.datadoghq.com/dashboard/abc-gateway |
| auth-service | https://app.datadoghq.com/dashboard/abc-auth |
| product-service | https://app.datadoghq.com/dashboard/abc-products |
| order-service | https://app.datadoghq.com/dashboard/abc-orders |

## Runbooks

| Scenario | Runbook |
|----------|--------|
| Error spike | [investigate-error-spike.md](../../runbooks/investigate-error-spike.md) |
| Deploy with migration | [deploy-with-migration.md](../../runbooks/deploy-with-migration.md) |
| Checkout issues | #team-orders escalation |
| Auth issues | #team-auth escalation |
