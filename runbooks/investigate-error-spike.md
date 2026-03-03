# Runbook: Investigate Error Rate Spike

How to diagnose and respond to a sudden increase in error rates.

---

## Trigger

- Error rate alert fires
- Manual observation of increased errors
- User report of failures

## Immediate Assessment (2 minutes)

### 1. Scope the Impact

```
│ Question                    │ How to Check                          │
├─────────────────────────────┼───────────────────────────────────────┤
│ Which service?              │ Check alerting monitor source         │
│ What % of requests?         │ Error count / total request count     │
│ Which endpoints?            │ Error rate grouped by endpoint        │
│ Started when?               │ Check error rate timeline             │
│ Affecting all users?        │ Check by region/user segment          │
```

### 2. Check for Obvious Causes

```
[ ] Recent deployment? Check deployment markers
[ ] Downstream service down? Check dependency health
[ ] Infrastructure issue? Check node/pod health
[ ] Traffic spike? Check request rate
```

## Investigation (5-10 minutes)

### Step 1: Find Error Samples

**In Datadog APM:**
```
service:affected-service status:error
```

**In logs:**
```
service:affected-service status:error -@level:warn
```

Look for:
- Exception types
- Error messages
- Stack traces
- Common patterns

### Step 2: Correlate with Timeline

```
Timeline:
│
├── 14:00 - Baseline (0.1% error rate)
│
├── 14:15 - Deploy v1.2.4
│
├── 14:17 - Error rate starts climbing
│
├── 14:20 - Alert fires (1% error rate)
│
└── NOW
```

If timing matches deployment:
- High confidence: deployment caused issue
- Check what changed in that deployment

### Step 3: Examine Error Details

From traces or logs, identify:

```markdown
## Error Pattern

**Exception**: NullPointerException
**Location**: PaymentService.validateCard() line 142  
**Frequency**: 50 errors/minute
**Affected endpoint**: POST /api/checkout
**First occurrence**: 14:17:23

**Sample stack trace**:
java.lang.NullPointerException
    at PaymentService.validateCard(PaymentService.java:142)
    at CheckoutController.processPayment(CheckoutController.java:87)
    ...

**Common request attribute**: card_type=amex
```

### Step 4: Check Dependencies

```markdown
## Dependency Status

| Dependency | Status | Latency | Errors |
|------------|--------|---------|--------|
| postgres   | ✅ OK   | 5ms     | 0%     |
| redis      | ✅ OK   | 1ms     | 0%     |
| auth-svc   | ✅ OK   | 20ms    | 0.1%   |
| payment-api| ⚠️ SLOW | 2000ms  | 5%     | ← Possible cause
```

## Mitigation

### Option A: Feature Flag (Fastest)

If problematic code is behind a flag:

```bash
# Disable the flag
datadog-flags disable new-payment-validation

# Or via API/UI
```

**Verify**: Error rate should drop within 1-2 minutes.

### Option B: Quick Fix

If root cause is clear and fix is simple:

1. Write fix (null check, error handling, etc.)
2. Run tests locally
3. Create PR with `[HOTFIX]` prefix
4. Fast-track review if available
5. Deploy with monitoring

### Option C: Escalate

If unable to diagnose in 15 minutes:

1. Document what you've found
2. Page on-call: "Error spike in [service], investigating, need help"
3. Share links to dashboards and relevant traces
4. Await guidance

## Post-Mitigation

### Verify Resolution

```markdown
## Resolution Verification

- [ ] Error rate returning to baseline
- [ ] No new error patterns emerging
- [ ] Affected functionality working (manual test)
- [ ] Monitors returning to OK state
```

### Document

Create incident record:

```markdown
## Incident: Error Spike in payment-service

**Duration**: 14:17 - 14:35 (18 minutes)
**Impact**: ~500 failed checkout attempts
**Root cause**: Null pointer in card validation for AMEX cards
**Resolution**: Disabled new-payment-validation flag
**Follow-up**: Fix null check, add test for AMEX case
```

## Common Error Patterns

### NullPointerException / undefined

- Missing null check
- Optional field assumed present
- Race condition in initialization

### Connection timeout

- Downstream service overloaded
- Network issue
- Connection pool exhausted

### Out of memory

- Memory leak
- Large payload processing
- Too many concurrent requests

### 429 Too Many Requests

- Rate limiting from downstream
- Need backoff/retry logic
- May need to increase limits

### Database errors

- Connection pool exhausted
- Query timeout
- Deadlock
- Schema mismatch (after bad migration)

## Escalation Criteria

**Escalate immediately if:**
- Error rate > 10% and not decreasing
- Complete outage (100% errors)
- Data integrity concerns
- Security implications
- Unable to diagnose after 15 minutes

**Escalation info to include:**
- Service name and environment
- Current error rate
- Timeline of events
- What you've tried
- Links to dashboards/traces
