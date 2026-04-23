# Agent-Native Continuous Delivery Framework

A framework for enabling AI agents to safely deploy and operate software in complex distributed systems.

## The Problem

Traditional CI/CD pipelines assume humans are the operators. AI agents working on production systems need:

- Clear boundaries on what's safe to do autonomously
- Understanding of deployment topology and dependencies
- Access to observability signals for diagnosis
- Guidance on stabilize-then-resolve (not rollback-as-resolution) practices
- Escalation paths when they're stuck

This framework provides reusable contracts, guidance documents, and integration patterns that teams can adopt incrementally.

## Core Principles

1. **Time moves forward; so does deployment** - "Rollback" is a comforting lie. You're deploying old code into a new world.
2. **Feature flags are circuit breakers** - Disable problematic code paths without reverting.
3. **Expand/contract for all changes** - Additive first, migrate, then remove.
4. **Observability enables diagnosis** - Agents need to understand *why*, not just detect *that*.
5. **Agents propose; platforms execute safely** - GitOps, progressive delivery, automated rollout.

See [PHILOSOPHY.md](PHILOSOPHY.md) for detailed rationale.

## Quick Start

### Level 1: Add Safety Contracts (Day 1)

Copy core contracts to your repository:

```bash
cp contracts/core.md your-repo/CONTRACT.md
```

Edit to match your system's specific rules. Agents will now understand hard boundaries.

### Level 2: Add Deployment Guidance (Week 1)

Create an `AGENT.md` in your repo using the templates:

```bash
cp guidance/AGENT.md.template your-repo/AGENT.md
cp guidance/deployment.md your-repo/DEPLOYMENT.md
```

Customize with your specific deployment process, environments, and tools.

### Level 3: Add Observability Context (Week 2)

Help agents understand your monitoring:

```bash
cp integrations/datadog/AGENT_DATADOG.md your-repo/OBSERVABILITY.md
```

Add your specific dashboards, key metrics, and alert meanings.

### Level 4: Cross-Service Coordination (Month 1)

For multi-service systems, create shared documentation:

```
platform-docs/
├── SYSTEM_TOPOLOGY.md    # Service dependencies
├── SHARED_CONTRACTS.md   # Organization-wide rules
└── RUNBOOKS.md           # Incident response
```

## Repository Structure

```
agent-cd-framework/
├── PHILOSOPHY.md              # Core principles and rationale
├── contracts/                 # Hard rules (copy to your repos)
│   ├── core.md                # Universal safety rules
│   ├── database.md            # Schema change rules  
│   ├── api.md                 # API compatibility rules
│   └── incidents.md           # Escalation rules
├── guidance/                  # Agent instructions (adapt to your system)
│   ├── AGENT.md.template      # Base template
│   ├── deployment.md          # Safe deployment patterns
│   ├── observability.md       # Interpreting signals
│   ├── feature-flags.md       # Flag lifecycle
│   └── multi-service.md       # Coordinated changes
├── integrations/              # Tool-specific guidance
│   ├── gitlab/                # GitLab CI patterns
│   ├── aws/                   # EKS, CloudWatch, RDS
│   ├── datadog/               # Metrics and monitoring
│   └── argocd/                # GitOps patterns
├── runbooks/                  # Scenario-based guides
│   ├── deploy-with-migration.md
│   ├── investigate-error-spike.md
│   └── ...
└── examples/                  # Complete examples
    └── eks-multi-tier/        # Full EKS setup
```

## Why Not Just Rollback?

Rollback is a useful emergency brake, but a poor resolution strategy. When you revert from v1.2.4 to v1.2.3:

- Database has new rows from v1.2.4
- External systems received webhooks
- Caches reflect v1.2.4 state  
- Users saw new UI, have expectations
- Partner APIs adapted to new behavior

You're deploying old code into a **new world**. That stabilizes the system, but it doesn't resolve the problem.

**Stabilize, then fix forward:**

```
v1.2.3 → v1.2.4 (problem) → stabilize → v1.2.5 (fix)
```

The fix might disable a feature flag, add a null check, or revert logic—but it's an intentional forward step that accounts for current system state.

## Contributing

This framework evolves through real-world usage. Contributions welcome:

- New integration guides (Jenkins, GitHub Actions, Prometheus, etc.)
- Runbooks for common scenarios
- Contract templates for specific domains (ML, data pipelines, etc.)
- Examples from production systems

## License

MIT
