# Deployment Guidance

How agents should approach deployments safely.

---

## Deployment Mindset

### Before Deploying

1. **Verify tests pass locally**: `make test`
2. **Check CI status**: All checks green?
3. **Review change scope**: What could break?
4. **Check dependencies**: Will this affect other services?
5. **Check timing**: Any ongoing incidents? Freeze periods?

### During Deployment

1. **Watch the rollout**: Don't walk away
2. **Monitor error rates**: Compare to baseline
3. **Check key endpoints**: Smoke test critical paths
4. **Watch for alerts**: Be ready to respond

### After Deployment

1. **Verify health**: 5+ minutes of stable metrics
2. **Test functionality**: Hit the changed endpoints
3. **Update documentation**: If behavior changed
4. **Notify if needed**: Breaking changes, new features

## Rollout Strategies

### Standard Deploy (Low Risk)

```yaml
strategy:
  canary:
    steps:
    - setWeight: 10
    - pause: {duration: 2m}
    - setWeight: 50
    - pause: {duration: 2m}
    - setWeight: 100
```

Use for:
- Bug fixes
- Small features behind flags
- Internal tooling changes

### Careful Deploy (Medium Risk)

```yaml
strategy:
  canary:
    steps:
    - setWeight: 5
    - pause: {duration: 5m}
    - analysis:
        templates:
        - templateName: error-rate
    - setWeight: 25
    - pause: {duration: 5m}
    - analysis:
        templates:
        - templateName: error-rate
    - setWeight: 100
```

Use for:
- New features (even behind flags)
- Performance-sensitive changes
- Changes to critical paths

### Manual Promotion (High Risk)

```yaml
strategy:
  canary:
    steps:
    - setWeight: 5
    - pause: {}  # Wait for manual promotion
```

Use for:
- Database migrations
- Auth/payment changes
- API breaking changes

## Feature Flag Deployment

### Deploy Flow with Flags

```
1. Deploy code with flag OFF
2. Verify deployment successful
3. Enable flag for 5% of users
4. Monitor for 30 minutes
5. Increase to 25%
6. Monitor for 30 minutes
7. Increase to 100%
8. (Later) Remove flag and dead code
```

### Flag Best Practices

- **Name clearly**: `new-checkout-flow`, not `flag1`
- **Set expiry**: Flags should have removal dates
- **Document**: What does this flag control?
- **Clean up**: Remove flags after full rollout

## Deployment Checklist

### Pre-Deploy

```markdown
- [ ] Tests passing locally
- [ ] CI checks green
- [ ] No active incidents
- [ ] Not in freeze period
- [ ] Change reviewed (if required)
- [ ] Feature flag configured (if applicable)
- [ ] Stabilization plan understood (flag disable, restore previous deployment target)
```

### Post-Deploy

```markdown
- [ ] Deployment completed successfully
- [ ] Error rate stable (< 5 minutes)
- [ ] No new alerts
- [ ] Key endpoints responding
- [ ] Logs show expected behavior
```

## Deployment Timing

### Good Times

- Mid-morning local time (team available)
- Mid-week (Tuesday-Thursday)
- After daily standup (team aware)

### Avoid

- Friday afternoons (weekend risk)
- Before/during major events
- During other deployments
- When on-call is unavailable
- During maintenance windows

## When Deployment Fails

### Pipeline Failure

1. Read the error message
2. Check if it's flaky test (re-run once)
3. If real failure, fix the issue
4. Don't force merge

### Rollout Failure (Health Check)

1. Platform will auto-pause rollout or restore previous pods (stabilization)
2. Check pod logs: `kubectl logs -l app=service-name`
3. Check events: `kubectl describe deployment`
4. Diagnose root cause and redeploy with fix

### Post-Deploy Issues

1. **Stabilize first** — can you disable a feature flag? Do that.
2. If no flag, restore previous deployment target to stop the bleeding
3. Diagnose root cause
4. Ship forward fix
5. If stuck > 15 minutes, escalate

## Multi-Service Deployments

### Dependency Order

```
If A depends on B:
  1. Deploy B first
  2. Verify B healthy
  3. Deploy A
  4. Verify A healthy
```

### API Changes Across Services

```
If A consumes B's API, and B's API is changing:

1. B: Add new endpoint (expand)
2. A: Update to use new endpoint
3. B: Deprecate old endpoint
4. (Wait for deprecation period)
5. B: Remove old endpoint (contract)
```

### Coordinated Deploys

For tightly coupled changes:

1. Create deployment plan document
2. Get human approval
3. Execute in order with verification steps
4. Have stabilization plan for each step (restore previous state, then fix forward)
