

## Troubleshooting
Review the documentation and existing issues before opening a bug report.
Include your OS, version and reproduction steps when reporting bugs.
## License
[![License-MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
> Watch the repo to receive release notifications.


## Compatibility
Behavior differs across runtime versions.
Check release notes before upgrading to new versions.
## Contributing
Compatibility fixes and feature PRs are appreciated.
## License
[![License-MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)


## Database Indexing

### When to add an index
✅ Column in `WHERE`, `JOIN`, `ORDER BY`, `GROUP BY`
✅ Foreign key columns
✅ Column with high cardinality (many distinct values)

### When NOT to add
❌ Small tables (< 1000 rows, seq scan is faster)
❌ Columns with low cardinality (boolean, enum with 2 values)
❌ Every column — indexes slow writes

### Composite Index Rule
```sql
-- Good: filters equality first, then range
CREATE INDEX idx_orders_status_created ON orders(status, created_at);

-- Bad: range column first (Postgres cannot use status after range)
CREATE INDEX idx_orders_created_status ON orders(created_at, status);
```

### Verify index usage
```sql
EXPLAIN ANALYZE SELECT * FROM orders WHERE status='PENDING' LIMIT 100;
```
Look for `Index Scan` — if you see `Seq Scan`, the index is not used.
