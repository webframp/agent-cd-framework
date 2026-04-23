# GitLab CI Integration Guide

How agents work with GitLab CI/CD pipelines.

---

## Understanding GitLab CI

### Pipeline Structure

```yaml
# .gitlab-ci.yml
stages:
  - build
  - test
  - security
  - deploy-staging
  - deploy-production

build:
  stage: build
  script:
    - docker build -t $IMAGE_TAG .
    - docker push $IMAGE_TAG

test:
  stage: test
  script:
    - make test

deploy-staging:
  stage: deploy-staging
  script:
    - kubectl apply -f k8s/staging/
  environment:
    name: staging

deploy-production:
  stage: deploy-production
  script:
    - kubectl apply -f k8s/production/
  environment:
    name: production
  when: manual  # Requires manual trigger
```

### Triggering Pipelines

Agents trigger pipelines through Git:

1. **Push to branch** - Triggers pipeline for that branch
2. **Create merge request** - Triggers MR pipeline
3. **Merge to main** - Triggers production pipeline

**NEVER** trigger pipelines by directly calling GitLab API to skip steps.

## Working with Merge Requests

### Creating an MR

```bash
# Create branch and push
git checkout -b feature/add-endpoint
# ... make changes ...
git add .
git commit -m "Add user endpoint"
git push -u origin feature/add-endpoint

# Create MR via CLI (if available)
glab mr create --title "Add user endpoint" --description "..."
```

### MR Checklist

Before creating MR:
- [ ] Tests pass locally
- [ ] Code follows style guide
- [ ] Documentation updated
- [ ] No secrets in code

### Monitoring MR Pipeline

```bash
# Check pipeline status
glab ci status

# View pipeline jobs
glab ci list

# View specific job logs
glab ci trace <job-id>
```

## Pipeline Signals to Watch

### Job Statuses

| Status | Meaning | Action |
|--------|---------|--------|
| `pending` | Waiting for runner | Wait |
| `running` | Executing | Monitor |
| `success` | Passed | Proceed |
| `failed` | Error | Investigate |
| `canceled` | Manually stopped | Check why |
| `skipped` | Condition not met | Usually OK |
| `manual` | Waiting for trigger | Trigger when ready |

### Common Failures

**Test failures**:
```
# Check test output
glab ci trace test

# Look for:
# - Assertion failures
# - Timeout errors
# - Missing dependencies
```

**Build failures**:
```
# Usually:
# - Syntax errors
# - Missing dependencies
# - Docker issues
```

**Security scan failures**:
```
# May block deployment
# Check security dashboard for details
# Some may be false positives - document and suppress
```

## Environment-Specific Deploys

### Staging

Typically automatic on merge to `main` or push to `staging`:

```yaml
deploy-staging:
  stage: deploy-staging
  script:
    - ./deploy.sh staging
  only:
    - main
  environment:
    name: staging
```

### Production

Often requires manual trigger:

```yaml
deploy-production:
  stage: deploy-production
  script:
    - ./deploy.sh production
  only:
    - main
  when: manual
  environment:
    name: production
```

**To trigger manual job:**
```bash
glab ci play deploy-production
```

## GitLab Variables

### Accessing Variables

Variables set in GitLab CI/CD settings are available in pipelines:

```yaml
script:
  - echo $DATABASE_URL  # From GitLab variables
  - ./deploy.sh --env $CI_ENVIRONMENT_NAME
```

### Common Built-in Variables

| Variable | Value |
|----------|-------|
| `CI_COMMIT_SHA` | Full commit SHA |
| `CI_COMMIT_SHORT_SHA` | Short SHA (8 chars) |
| `CI_COMMIT_BRANCH` | Branch name |
| `CI_PIPELINE_ID` | Pipeline ID |
| `CI_JOB_NAME` | Current job name |
| `CI_ENVIRONMENT_NAME` | Environment name |

## GitOps Pattern

Preferred pattern for production deploys:

```yaml
deploy-production:
  stage: deploy-production
  script:
    # Update manifest with new image tag
    - yq e '.spec.template.spec.containers[0].image = env(IMAGE_TAG)' 
        -i k8s/production/deployment.yaml
    # Commit and push to deploy repo
    - git add k8s/
    - git commit -m "Deploy $CI_COMMIT_SHORT_SHA"
    - git push
    # ArgoCD picks up the change
```

This way:
- Git is source of truth
- ArgoCD handles actual deployment
- Clear audit trail
- Stabilization = revert the manifest commit to restore previous deployment target, then ship a forward fix

## Troubleshooting

### Pipeline Won't Start

1. Check `.gitlab-ci.yml` syntax: `gitlab-ci-lint`
2. Check runner availability
3. Check branch protection rules

### Job Stuck

1. Check runner status
2. Check job dependencies
3. May need to cancel and retry

### Can't Access Logs

```bash
# Via CLI
glab ci trace <job-id>

# Via API (if needed)
curl -H "PRIVATE-TOKEN: $TOKEN" \
  "$GITLAB_URL/api/v4/projects/$PROJECT_ID/jobs/$JOB_ID/trace"
```

## Agent Best Practices

1. **Never skip pipeline stages** - Even if you're confident
2. **Wait for pipeline completion** - Before declaring success
3. **Read failure logs carefully** - Don't just retry blindly
4. **Use MRs for significant changes** - Direct pushes only for trivial fixes
5. **Monitor post-deploy** - Pipeline success ≠ deployment success
