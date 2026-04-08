# Day-to-Day Workflows

## Querying Service Data

### List all services with ratings
```sql
SELECT name, service_code, category, average_rating, total_ratings, total_feature_requests
FROM aws_services
WHERE status = 'active'
ORDER BY average_rating DESC
LIMIT 50;
```

### Get top-rated services
```sql
SELECT name, service_code, average_rating, total_ratings
FROM aws_services
WHERE total_ratings > 0
ORDER BY average_rating DESC, total_ratings DESC
LIMIT 10;
```

### Get services by category
```sql
SELECT name, service_code, average_rating, total_ratings
FROM aws_services
WHERE category = 'Compute' AND status = 'active'
ORDER BY name;
```

## Rating Operations

### View ratings for a service
```sql
SELECT sr.rating, sr.review_title, sr.review_text, sr.pros, sr.cons, sr.use_case,
       u.name AS reviewer, sr.created_at
FROM service_ratings sr
JOIN users u ON sr.user_id = u.id
JOIN aws_services s ON sr.service_id = s.id
WHERE s.slug = 'ec2'
ORDER BY sr.created_at DESC
LIMIT 20;
```

### Rating distribution for a service
```sql
SELECT rating, COUNT(*) AS count
FROM service_ratings sr
JOIN aws_services s ON sr.service_id = s.id
WHERE s.slug = 'ec2'
GROUP BY rating
ORDER BY rating DESC;
```

## Feature Request Operations

### View feature requests for a service
```sql
SELECT fr.title, fr.description, fr.business_impact, fr.dollar_impact,
       fr.impact_level, fr.status, fr.upvotes, u.name AS requester, fr.created_at
FROM feature_requests fr
JOIN users u ON fr.user_id = u.id
JOIN aws_services s ON fr.service_id = s.id
WHERE s.slug = 'lambda'
ORDER BY fr.upvotes DESC, fr.created_at DESC
LIMIT 20;
```

### High-impact feature requests across all services
```sql
SELECT s.name AS service, fr.title, fr.dollar_impact, fr.impact_level, fr.status, fr.upvotes
FROM feature_requests fr
JOIN aws_services s ON fr.service_id = s.id
WHERE fr.impact_level IN ('high', 'critical')
ORDER BY fr.dollar_impact DESC NULLS LAST
LIMIT 20;
```

### Feature requests by status
```sql
SELECT status, COUNT(*) AS count, SUM(dollar_impact) AS total_dollar_impact
FROM feature_requests
GROUP BY status
ORDER BY count DESC;
```

## Missing Features

### View missing features for a service
```sql
SELECT mf.feature_name, mf.description, mf.workaround, mf.dollar_impact,
       u.name AS reporter, mf.created_at
FROM missing_features mf
JOIN users u ON mf.user_id = u.id
JOIN aws_services s ON mf.service_id = s.id
WHERE s.slug = 's3'
ORDER BY mf.created_at DESC
LIMIT 20;
```

## Admin Operations

### Platform summary
```sql
SELECT
  (SELECT COUNT(*) FROM users) AS total_users,
  (SELECT COUNT(*) FROM aws_services WHERE status = 'active') AS total_services,
  (SELECT COUNT(*) FROM service_ratings) AS total_ratings,
  (SELECT COUNT(*) FROM feature_requests) AS total_feature_requests,
  (SELECT COUNT(*) FROM missing_features) AS total_missing_features;
```

### Most active users
```sql
SELECT u.name, u.email, u.company,
  (SELECT COUNT(*) FROM service_ratings WHERE user_id = u.id) AS ratings_count,
  (SELECT COUNT(*) FROM feature_requests WHERE user_id = u.id) AS requests_count
FROM users u
WHERE u.role = 'customer'
ORDER BY ratings_count + requests_count DESC
LIMIT 10;
```

### Update feature request status (requires "RUN IT" confirmation)
```sql
UPDATE feature_requests
SET status = 'planned', admin_notes = 'Scheduled for Q3'
WHERE id = '<request-id>';
```

## Schema Exploration

### List all tables
```sql
SELECT tablename, pg_size_pretty(pg_total_relation_size('public.' || tablename)) AS size
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY tablename;
```

### Check index usage
```sql
SELECT schemaname, tablename, indexname, idx_scan, idx_tup_read
FROM pg_stat_user_indexes
ORDER BY idx_scan DESC
LIMIT 20;
```

## Troubleshooting

### Check for orphaned sessions
```sql
SELECT COUNT(*) FROM sessions WHERE expires_at < NOW();
```

### Clean expired sessions (requires "RUN IT" confirmation)
```sql
DELETE FROM sessions WHERE expires_at < NOW();
```

### Verify data integrity
```sql
-- Check services with stale rating counts
SELECT s.name, s.total_ratings,
  (SELECT COUNT(*) FROM service_ratings WHERE service_id = s.id) AS actual_ratings
FROM aws_services s
WHERE s.total_ratings != (SELECT COUNT(*) FROM service_ratings WHERE service_id = s.id);
```
