# API Compatibility Contract

Rules for maintaining API compatibility and managing breaking changes.

---

## Compatibility Rules

### NEVER

- Remove an endpoint without deprecation period (minimum 30 days)
- Remove a field from a response
- Change a field's type (string → integer)
- Make an optional field required
- Change authentication requirements without migration path
- Change error response formats

### SAFE Changes (Non-Breaking)

- Adding new endpoints
- Adding optional fields to requests
- Adding fields to responses
- Adding new enum values (if clients handle unknown values)
- Relaxing validation (required → optional)
- Adding optional query parameters

### BREAKING Changes (Require Migration)

- Removing endpoints
- Removing response fields
- Renaming fields
- Changing field types
- Tightening validation
- Changing URL structure
- Changing authentication

## Managing Breaking Changes

### Option 1: API Versioning

```
/api/v1/users     # Old version - maintained
/api/v2/users     # New version - different structure
```

Timeline:
1. Deploy v2 alongside v1
2. Announce deprecation of v1 (documentation, headers)
3. Monitor v1 traffic, contact heavy users
4. After deprecation period, return 410 Gone on v1
5. Remove v1 code

### Option 2: Expand/Contract

```json
// Phase 1: Add new field alongside old
{
  "userName": "alice",      // Old field
  "username": "alice"       // New field (same value)
}

// Phase 2: Code reads new, writes both
// Phase 3: Clients migrated
// Phase 4: Remove old field
{
  "username": "alice"
}
```

### Option 3: Feature Flags

For server-side changes that affect API behavior:

```python
if feature.enabled("new_search_algorithm", api_key):
    return new_search(query)
return legacy_search(query)
```

## Deprecation Process

### Step 1: Mark Deprecated

```http
HTTP/1.1 200 OK
Deprecation: Sun, 01 Jun 2025 00:00:00 GMT
Sunset: Sun, 01 Jul 2025 00:00:00 GMT
Link: </api/v2/users>; rel="successor-version"
```

### Step 2: Documentation

- Update API docs with deprecation notice
- Add migration guide
- Log usage to identify consumers

### Step 3: Communication

- Email known API consumers
- Announce in changelog
- Add in-response warnings

### Step 4: Monitor Usage

```
# Track calls to deprecated endpoints
deprecated_api_calls{endpoint="/api/v1/users"}
```

Don't remove until traffic is near zero or deadline passed.

### Step 5: Sunset

```http
HTTP/1.1 410 Gone
Content-Type: application/json

{
  "error": "endpoint_removed",
  "message": "This endpoint was removed on 2025-07-01",
  "migration": "https://docs.example.com/api/v2/migration"
}
```

## Error Response Format

Standardize error responses and never change the structure:

```json
{
  "error": {
    "code": "validation_error",
    "message": "Human readable message",
    "details": [
      {
        "field": "email",
        "issue": "invalid_format"
      }
    ]
  }
}
```

Adding fields to `details` is safe. Removing fields or changing structure is breaking.

## Internal vs External APIs

| Aspect | Internal APIs | External APIs |
|--------|--------------|---------------|
| Deprecation period | 1-2 weeks | 30-90 days |
| Version strategy | Can be aggressive | Conservative |
| Breaking changes | Coordinate with teams | Public announcement |
| Monitoring | Service mesh telemetry | API key tracking |

## Agent Guidelines

When modifying APIs:

1. **Check consumers** - Who calls this endpoint?
2. **Classify change** - Breaking or non-breaking?
3. **If breaking** - Create migration plan, get human approval
4. **If non-breaking** - Proceed, but verify in staging
5. **Always** - Update OpenAPI/Swagger spec
6. **Always** - Add tests for new behavior
