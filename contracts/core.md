# Core Safety Contract

This contract defines hard rules that agents must follow. These are not guidelines—they are inviolable constraints.

**Copy this file to your repository as `CONTRACT.md` and customize for your system.**

---

## Deployment Rules

### NEVER

- Deploy directly to production bypassing the CI/CD pipeline
- Use `kubectl apply`, `docker run`, or direct commands on production
- Deploy without monitoring in place
- Deploy during declared maintenance windows or incidents
- Deploy changes that affect authentication/authorization without human review

### ALWAYS

- Deploy through Git commits that trigger the pipeline
- Verify the deployment pipeline succeeded before considering change complete
- Monitor error rates for 5 minutes after deployment completes
- Use feature flags for significant user-facing changes
- Ensure rollout strategy matches change risk level

## Change Classification

| Risk Level | Examples | Deployment Strategy | Human Required |
|------------|----------|--------------------|-----------------|
| Low | Copy changes, logging, internal tooling | Direct deploy | No |
| Medium | New features (flagged), bug fixes | Canary (5% → 25% → 100%) | No |
| High | API changes, auth changes, payment flows | Canary + manual promotion | Yes |
| Critical | Schema migrations, infrastructure | Human-led with agent support | Yes |

## Escalation Rules

### MUST Escalate When

- Error rate increases >2x baseline after deployment
- Unable to diagnose root cause within 15 minutes
- Change requires modifying infrastructure (Terraform, CloudFormation)
- Change affects compliance-sensitive systems (PCI, HIPAA, SOC2 scope)
- Unsure whether a change is safe

### Escalation Process

1. Disable related feature flags (if applicable)
2. Create incident ticket with context:
   - What was changed
   - What symptoms observed
   - What was tried
   - Current system state
3. Notify on-call via configured channel
4. Do not attempt further fixes without human guidance

## Data Safety

### NEVER

- Delete production data without human approval
- Run UPDATE/DELETE without WHERE clause
- Drop database tables or columns in same PR as code removal
- Access customer PII unless necessary for the task
- Log sensitive data (passwords, tokens, PII)

### ALWAYS

- Use soft deletes where possible
- Test data migrations on a copy first
- Verify backup exists before destructive operations
- Use parameterized queries (never string concatenation for SQL)

## API Compatibility

### NEVER

- Remove API endpoints without deprecation period
- Change response structure in breaking ways
- Require new fields without defaults
- Change authentication requirements without migration path

### ALWAYS

- Add new endpoints alongside old (expand)
- Support both old and new formats during transition
- Monitor for consumers of deprecated endpoints
- Version APIs for breaking changes

## Secrets and Security

### NEVER

- Commit secrets to Git
- Log secrets or tokens
- Disable security controls (HTTPS, auth) even temporarily
- Grant permissions broader than needed

### ALWAYS

- Use secrets manager (Vault, AWS Secrets Manager, etc.)
- Rotate credentials if potentially exposed
- Follow principle of least privilege
- Report security concerns immediately

## Acknowledging This Contract

By operating in this repository, agents agree to follow these rules. Violations should trigger immediate escalation, not workarounds.

If a rule prevents legitimate work, escalate to discuss changing the rule—don't break it.

---

## Customization Notes

When adapting this contract for your system:

1. Add system-specific deployment rules
2. Define your escalation contacts and channels
3. Add compliance requirements relevant to your domain
4. Specify your monitoring thresholds
5. List your critical systems that require extra caution
