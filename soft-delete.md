# Soft Delete
Mark rows deleted instead of removing.
- Column: `deleted_at TIMESTAMP NULL`
- Queries filter `deleted_at IS NULL`
- Pros: recoverable, audit trail
- Cons: more storage, complex queries
