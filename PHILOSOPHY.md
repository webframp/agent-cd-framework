# Philosophy: Agent-Native Continuous Delivery

This document explains the core principles behind this framework and why they matter for AI agents operating in production systems.

## The Fundamental Shift

Traditional CI/CD assumes:
- Humans are slow but have good judgment
- Automation gates protect against human error
- Environment promotion (dev → staging → prod) catches issues
- Artifacts are immutable and tested before production

Agent-based development inverts this:
- Agents are fast but judgment is still developing
- Agents may deploy directly, bypassing traditional gates
- Feedback loops are tighter—sometimes just prod
- Every change might be immediately live

This framework bridges the gap: enabling agent velocity while maintaining production safety.

## Core Principles

### 1. Time Moves Forward; So Does Deployment

**"Rollback" is a comforting lie — not because the mechanism is wrong, but because the word implies you've restored previous state. You haven't.**

Platform-level health checks that replace failing pods with a previous known-good version are a safety net. They buy you time. The anti-pattern is treating that safety net as the *resolution* — declaring the incident over because Kubernetes auto-reverted, without understanding what went wrong or accounting for state changes that occurred during the failed deployment.

When you revert from v1.2.4 to v1.2.3, you're not restoring the previous system state. You're deploying old code into a world that v1.2.4 changed:

| What Changed During v1.2.4 | Can You Undo It? |
|---------------------------|------------------|
| 50,000 new database rows | No |
| External webhooks sent | No |
| CDN cached new assets | Partially |
| User bookmarks to new URLs | No |
| Partner API adaptations | No |
| Search indices restructured | Expensive |

Reverting the deployment target *stabilizes* the system. It does not *resolve* the problem. Resolution is a forward step:

```
v1.2.3 → v1.2.4 (problem) → stabilize → v1.2.5 (fix)
```

v1.2.5 is an intentional step that:
- Acknowledges current system state
- Disables problematic features via flags
- Fixes the root cause
- Handles data created during v1.2.4

This distinction changes how agents operate. Instead of:

```
Agent deploys → Problem detected → Platform stabilizes → Incident "resolved"
```

We get:

```
Agent deploys → Problem detected → Platform stabilizes → Agent diagnoses → Agent ships fix
```

The agent stays in the loop, understands the problem, and resolves it. Stabilization is step one, not the last step.

### 2. Feature Flags Are Circuit Breakers

Feature flags enable instant stabilization without reverting a deployment:

```python
if feature.enabled("new-checkout-flow", user):
    return new_checkout(cart)
return legacy_checkout(cart)
```

When problems occur:
- Disable the flag (milliseconds, no deployment)
- Diagnose the issue
- Fix the code
- Re-enable the flag

**Flag Lifecycle:**

```
Created → Enabled (% rollout) → Enabled (100%) → Removed
    ↑                                              ↓
    └──────── Flag has expiry date ────────────────┘
```

Flags should be temporary. Permanent flags become technical debt.

### 3. Expand/Contract for All Changes

Never make breaking changes atomically. Always:

1. **Expand**: Add new capability alongside old
2. **Migrate**: Move consumers to new capability
3. **Contract**: Remove old capability

**Database Example:**

```
v1: Add new column (nullable)
v2: Code writes to both old and new columns
v3: Backfill old data to new column
v4: Code reads from new column only
v5: Drop old column
```

**API Example:**

```
v1: Add new endpoint, keep old
v2: Deprecation warnings on old
v3: Clients migrated (monitor for stragglers)
v4: Remove old endpoint
```

There's never a "reverse migration." Only forward steps that undo effects of previous forward steps.

### 4. Observability Enables Diagnosis, Not Just Alerting

Agents need to answer:
- "What changed between healthy and unhealthy?"
- "Which code path is causing errors?"
- "What's different about failing requests?"

Not just: "Error rate exceeded threshold."

**Useful observability for agents:**

| Signal | What It Enables |
|--------|----------------|
| Error rate by endpoint | Localize problem |
| Error rate by version/SHA | Correlate with deployment |
| Latency percentiles | Detect degradation |
| Business metrics | Catch silent failures |
| Trace data | Understand request flow |
| Recent deployments | Correlate timing |

### 5. Agents Propose; Platforms Execute Safely

Agents should work through established deployment mechanisms:

```
Agent commits to Git
        ↓
    CI Pipeline (build, test, scan)
        ↓
    GitOps (ArgoCD/Flux syncs to cluster)
        ↓
    Progressive Delivery (canary rollout)
        ↓
    Agent monitors metrics
        ↓
    Agent decides: proceed, fix, or escalate
```

The platform handles:
- Image building and scanning
- Progressive rollout
- Automatic rollout halt and pod replacement on health check failure
- Traffic shifting

The agent handles:
- Proposing changes
- Monitoring outcomes
- Diagnosing problems
- Shipping fixes
- Escalating when stuck

## Implications for Agent Design

### What Agents Need

1. **System topology understanding**
   - "What services depend on this one?"
   - "What's the blast radius of this change?"

2. **Deployment status awareness**
   - "Is the current rollout healthy?"
   - "What version is running where?"

3. **Observability access**
   - Query metrics
   - Read logs
   - Trace requests

4. **Feature flag control**
   - Enable/disable flags
   - Set percentage rollouts

5. **Escalation paths**
   - When to page humans
   - How to hand off context

### What Agents Should NOT Do

1. **Bypass deployment pipelines**
   - No `kubectl apply` directly
   - No SSH to production servers
   - Changes go through Git

2. **Make breaking changes atomically**
   - Always expand/contract
   - Always behind feature flags for risky changes

3. **Ignore downstream dependencies**
   - Check who consumes your APIs
   - Coordinate multi-service changes

4. **Deploy without observability**
   - If you can't monitor it, don't deploy it

## Measuring Success

| Metric | Target | Why |
|--------|--------|-----|
| Deploy frequency | Multiple per day | Fast feedback |
| Lead time | < 1 hour | Agent velocity |
| Change failure rate | < 5% | Safety |
| Time to fix | < 30 min | Roll-forward capability |
| Escalation rate | < 10% | Agent autonomy |

## Further Reading

- *Continuous Delivery* by Jez Humble and David Farley
- *Release It!* by Michael Nygard
- *Accelerate* by Forsgren, Humble, and Kim
- Google SRE Book (free online)
