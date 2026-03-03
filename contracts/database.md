# Database Safety Contract

Rules for safe database schema changes and data operations.

---

## Schema Change Rules

### NEVER

- Drop columns in the same PR that removes code using them
- Add NOT NULL columns without defaults
- Rename columns directly (use add/migrate/drop pattern)
- Run migrations during peak traffic
- Assume migrations are reversible

### ALWAYS

- Use expand/contract pattern for schema changes
- Make migrations forward-only
- Test migrations on production-size data copy
- Plan for code that handles both old and new schema
- Include rollback *forward* plan (new migration that undoes changes)

## Expand/Contract Pattern

### Adding a Column (Non-Nullable)

```
Step 1: Add column as NULLABLE
        Code: ignore new column
        
Step 2: Update code to write to new column
        Code: writes new column, reads old
        
Step 3: Backfill existing rows
        Run: UPDATE table SET new_col = default WHERE new_col IS NULL
        
Step 4: Add NOT NULL constraint
        Code: writes new column, reads new column
        
Step 5: (Optional) Drop old column if renamed
```

### Renaming a Column

```
Step 1: Add new column
Step 2: Code writes to BOTH columns
Step 3: Backfill: copy old to new
Step 4: Code reads from new column only
Step 5: Stop writing to old column
Step 6: Drop old column (separate PR, after monitoring)
```

### Changing Column Type

```
Step 1: Add new column with new type
Step 2: Code writes to BOTH
Step 3: Backfill with type conversion
Step 4: Code reads from new
Step 5: Drop old column
```

## Data Operations

### Bulk Updates

```sql
-- NEVER: unbounded update
UPDATE users SET status = 'inactive';

-- ALWAYS: batched with WHERE clause
UPDATE users SET status = 'inactive' 
WHERE last_login < '2024-01-01' 
AND status = 'active'
LIMIT 1000;
```

### Deletes

```sql
-- NEVER: unbounded delete
DELETE FROM sessions;

-- ALWAYS: with conditions and limits
DELETE FROM sessions 
WHERE expires_at < NOW() - INTERVAL '30 days'
LIMIT 10000;

-- BETTER: soft delete
UPDATE sessions SET deleted_at = NOW()
WHERE expires_at < NOW() - INTERVAL '30 days'
AND deleted_at IS NULL
LIMIT 10000;
```

## Migration Execution

### Pre-Migration Checklist

- [ ] Backup verified and recent
- [ ] Migration tested on staging with production-size data
- [ ] Expected duration estimated
- [ ] Off-peak timing confirmed
- [ ] Monitoring dashboards open
- [ ] Rollback *forward* migration prepared
- [ ] Code deployed that handles both schema states

### During Migration

- Monitor database CPU, connections, replication lag
- Watch application error rates
- Be prepared to stop migration if issues arise

### Post-Migration

- Verify data integrity
- Monitor application metrics for 30 minutes
- Keep rollback migration ready for 24 hours

## Emergency Data Recovery

If data is accidentally modified:

1. **STOP** - Don't try to fix it immediately
2. **Document** - What query ran? When? What was affected?
3. **Escalate** - This requires human decision-making
4. **Assess** - Point-in-time recovery vs. surgical fix
5. **Execute** - Under human supervision

## Customization

Add your specific rules:

- Maximum migration duration allowed
- Required approval for specific tables
- Backup retention requirements
- Specific tables that require extra caution
