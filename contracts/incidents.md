# Incident Response Contract

Rules for when and how agents should escalate to humans.

---

## Escalation Thresholds

### Immediate Escalation Required

| Condition | Action |
|-----------|--------|
| Error rate > 5% for 5 minutes | Page on-call |
| P50 latency > 2x baseline | Page on-call |
| Any 5xx errors on payment/auth endpoints | Page on-call |
| Data integrity issues suspected | Page on-call + stop deployments |
| Security incident suspected | Page security team immediately |
| Complete service outage | Page on-call |

### Escalation After Investigation

| Condition | Action |
|-----------|--------|
| Unable to diagnose cause in 15 minutes | Notify on-call |
| Fix requires infrastructure changes | Request human assistance |
| Fix requires database changes | Request human review |
| Unsure if change is safe | Request guidance |

### Informational (No Page)

| Condition | Action |
|-----------|--------|
| Elevated errors, but decreasing | Log, monitor |
| Non-critical feature degraded | Create ticket |
| Performance regression < 20% | Create ticket |

## Escalation Process

### Step 1: Stabilize If Possible

Before escalating, attempt:

1. Disable related feature flags
2. If recently deployed, verify deployment completed successfully
3. Check if issue is isolated to specific region/pod

### Step 2: Gather Context

Prepare this information:

```markdown
## Incident Summary

**Time Detected**: 2025-03-02 14:32 UTC
**Impact**: Payment API returning 500 errors for ~10% of requests
**Affected Systems**: payment-service, checkout-frontend

## Timeline
- 14:15 - Deployed payment-service v1.2.4
- 14:30 - Error rate started climbing
- 14:32 - Alert triggered

## Investigation Done
- Checked logs: NullPointerException in validateCard()
- Traced to commit abc123: new validation logic
- Feature flag 'strict-card-validation' was enabled at 14:15

## Actions Taken
- Disabled 'strict-card-validation' flag at 14:35
- Error rate returning to baseline

## Status
- Mitigated via flag
- Root cause: null check missing for optional field
- Fix ready to deploy pending review

## Human Input Needed
- Review and approve fix
- Decide on re-enabling flag
```

### Step 3: Notify

**For pages**: Use configured alerting system (PagerDuty, Opsgenie, etc.)

**For non-urgent**: Create ticket in tracking system

### Step 4: Hand Off

When human responds:

1. Provide incident summary
2. Share relevant links (dashboards, logs, PRs)
3. Explain what was tried
4. Await instructions before taking further action

## During an Incident (Human-Led)

When humans are leading incident response:

### DO

- Provide information when asked
- Run diagnostic queries
- Prepare fixes for review
- Update documentation with findings
- Keep notes of what's tried

### DON'T

- Deploy changes without explicit approval
- Run commands that modify state without approval
- Make assumptions about what to fix
- Operate on affected systems without coordination

## Post-Incident

### Agent Responsibilities

1. Create incident ticket if not exists
2. Compile timeline of events
3. List all changes made during incident
4. Identify follow-up tasks:
   - Tests to add
   - Monitoring to improve
   - Documentation to update
5. Prepare first draft of post-mortem

### Post-Mortem Template

```markdown
## Incident Post-Mortem: [Title]

**Date**: YYYY-MM-DD
**Duration**: X hours Y minutes
**Severity**: P1/P2/P3
**Author**: [Agent/Human name]

### Summary
One paragraph description.

### Impact
- Users affected: N
- Revenue impact: $X
- Errors served: N

### Timeline
| Time | Event |
|------|-------|
| HH:MM | First symptom |
| HH:MM | Detection |
| ... | ... |
| HH:MM | Resolution |

### Root Cause
What actually caused the incident.

### Detection
How was the incident detected? Could we detect faster?

### Resolution
What fixed the incident?

### Lessons Learned
- What went well
- What went poorly
- Where we got lucky

### Action Items
| Action | Owner | Due |
|--------|-------|-----|
| Add null check test | @agent | 1 day |
| Improve monitoring | @human | 1 week |
```

## Severity Levels

| Level | Criteria | Response Time |
|-------|----------|---------------|
| P1 | Complete outage, data loss, security breach | Immediate |
| P2 | Major feature broken, significant degradation | 15 minutes |
| P3 | Minor feature broken, workaround exists | 1 hour |
| P4 | Cosmetic, no user impact | Next business day |

## Customization

Replace placeholders with your:

- Escalation contacts (team names, channels)
- Alerting system details
- Severity definitions for your service
- Specific thresholds for your baseline metrics
