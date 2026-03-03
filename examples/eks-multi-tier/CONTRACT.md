# Safety Contract: E-Commerce Platform

Hard rules that agents must follow. No exceptions without human approval.

---

## Deployment

### NEVER

- Deploy during peak hours (11am-2pm, 6pm-10pm local)
- Deploy on Fridays after 2pm
- Deploy during active incidents
- Deploy multiple services simultaneously without coordination
- Skip the CI/CD pipeline
- Deploy auth-service or order-service changes without human review

### ALWAYS

- Deploy through GitLab CI → ArgoCD
- Use canary deployment for production
- Monitor for 10 minutes after deployment
- Have feature flag ready for new features

## Service-Specific Rules

### auth-service (CRITICAL)

- All changes require human review
- No changes to token generation/validation without security review
- Test authentication flows end-to-end before merge

### order-service (CRITICAL)

- All changes require human review
- No changes to payment processing without security review
- Test checkout flow end-to-end before merge

### product-service

- Search index changes require human review
- Can deploy bug fixes without review

### api-gateway

- Routing changes require human review
- Rate limit changes require human review

## Database

### NEVER

- Run migrations during business hours
- Drop tables or columns without 2-week deprecation
- Modify orders or payments tables without approval

### ALWAYS

- Use expand/contract pattern
- Test migrations on staging with prod-size data
- Have rollback-forward migration ready

## Escalation

### Immediate Page

- Checkout error rate > 1%
- Auth service error rate > 0.5%
- Payment processing failures
- Any security-related issue

### Within 15 Minutes

- Any service error rate > 2%
- P99 latency > 2 seconds
- Unable to diagnose issue

### Create Ticket

- Non-critical bugs
- Performance optimizations
- Documentation updates

## Contacts

| Role | Contact |
|------|--------|
| On-call | #platform-oncall Slack, PagerDuty |
| Auth team | #team-auth Slack |
| Orders team | #team-orders Slack |
| Security | #security Slack (urgent: page) |
