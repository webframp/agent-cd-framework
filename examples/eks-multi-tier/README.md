# Example: EKS Multi-Tier Application

This example shows how to structure agent guidance for a typical multi-tier application running on AWS EKS.

## Architecture

```
                    ┌───────────────┐
                    │  CloudFront   │
                    └───────┬───────┘
                            │
                    ┌───────┴───────┐
                    │      ALB      │
                    └───────┬───────┘
                            │
                    ┌───────┴───────┐
                    │ api-gateway   │ ← Entry point
                    └───────┬───────┘
                            │
          ┌────────────────┼────────────────┐
          │                │                │
┌─────────┴───┐  ┌───────┴───────┐  ┌────┴─────────┐
│ auth-service │  │ product-svc   │  │ order-service │
└──────┬───────┘  └───────┬───────┘  └───────┬───────┘
       │                │                │
       │          ┌─────┴──────┐         │
       │          │ OpenSearch │         │
       │          └────────────┘         │
       │                                 │
┌──────┴─────────────────────────────────┴──────┐
│                    RDS (PostgreSQL)                 │
└─────────────────────────────────────────────────┘
```

## Services

| Service | Purpose | Critical? |
|---------|---------|----------|
| api-gateway | Route requests, auth validation | Yes |
| auth-service | Authentication, tokens | Yes |
| product-service | Product catalog, search | Yes |
| order-service | Order processing, checkout | Yes |

## Files

- [CONTRACT.md](CONTRACT.md) - Hard rules for all services
- [AGENT.md](AGENT.md) - General agent guidance
- [DEPLOYMENT.md](DEPLOYMENT.md) - How deployments work
- [TOPOLOGY.md](TOPOLOGY.md) - Service dependencies

## How to Use

Copy these files to your service repositories and customize:

1. Update service names and team info
2. Add your specific deployment process
3. Update dashboard and logging links
4. Customize thresholds for your SLOs
