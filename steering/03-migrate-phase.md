# Migrate Phase - PostgreSQL Database Migration

## Overview
The Migrate phase executes large-scale PostgreSQL database migration from 3rd-party cloud to AWS RDS/Aurora PostgreSQL using a migration factory approach, with applications already running on AWS EC2.

## Migration Context
- Source: PostgreSQL databases on 3rd-party platforms (GCP Cloud SQL, Azure Database, Heroku Postgres, Neon, Supabase, on-premises, etc.)
- Target: AWS RDS PostgreSQL or Amazon Aurora PostgreSQL
- Applications: Already on AWS EC2 (connection string updates only)
- Approach: Database-focused migration with minimal application changes

## Migration Wave Planning

### Wave Grouping Strategy
- Group databases by application criticality
- Consider database size and complexity
- Account for application dependencies
- Schedule based on business impact windows
- Typical wave size: 5-15 databases

### Wave Prioritization
- Start with non-production environments (dev, test, staging)
- Progress to non-critical production databases
- Move to business-critical databases last
- Consider seasonal business cycles
- Account for team capacity and expertise

## Migration Approaches

### Approach 1: AWS DMS Homogeneous Migration (Recommended)
- Serverless, cost-effective, uses native database tools
- Minimal downtime with full load + ongoing replication
- No SCT needed for PostgreSQL-to-PostgreSQL
- Setup follows DMS naming convention ([AWS docs](https://docs.aws.amazon.com/dms/latest/userguide/data-migrations.html))
- Best for: Production databases requiring minimal downtime

### Approach 2: Native PostgreSQL Logical Replication
- Built-in PostgreSQL feature
- Real-time replication
- Requires PostgreSQL 10+
- More control over replication process
- Best for: Teams with PostgreSQL expertise

### Approach 3: Backup/Restore (pg_dump/pg_restore)
- Simple and reliable
- Requires downtime window
- Suitable for smaller databases (<100GB)
- No additional tools required
- Best for: Non-production or smaller databases

#### Transferring Backup Files (Critical Step)
When using pg_dump/pg_restore, how you transfer the dump file to the target EC2 instance matters significantly for speed:

**Recommended: Direct download on EC2 via presigned URL (fastest)**
1. Get the backup presigned URL from the source provider (e.g., `heroku pg:backups:url`)
2. Use SSM to run `curl -o /tmp/dump.backup '<presigned_url>'` directly on the EC2 instance
3. AWS-to-AWS transfers are extremely fast — an 850 MB dump downloads in ~6 seconds

**Avoid: Downloading locally then uploading to S3/EC2 (very slow)**
- Local machine bandwidth is typically 10-100x slower than AWS internal networking
- An 850 MB file that takes 6 seconds on EC2 can take 60+ minutes locally
- This approach also requires an intermediate S3 bucket, adding unnecessary complexity

**Alternative: S3 as intermediate (when presigned URL is not available)**
1. Upload dump to S3 from wherever it was generated
2. Use SSM to run `aws s3 cp s3://bucket/dump.backup /tmp/dump.backup` on EC2
3. Still fast due to AWS internal networking, but adds an extra hop

**Key principle:** Always move the dump file to the EC2 instance that will run pg_restore using the shortest network path within AWS.

### Approach 4: Snapshot and Restore
- Fast for large databases
- Requires longer downtime
- Good for initial data load
- Can combine with DMS for CDC
- Best for: Initial migration of very large databases

## Pre-Migration Activities

### Database Preparation
- Analyze and optimize source database
- Clean up unnecessary data
- Update statistics
- Identify and fix data quality issues
- Document current database configuration
- Backup source database

### Target Environment Validation
- Verify RDS/Aurora instance is provisioned in existing VPC
- Confirm custom parameter groups and custom cluster parameter groups are configured (not default)
- Validate security groups and network connectivity
- Test SSL/TLS connections from EC2
- Verify monitoring and alerting setup
- Confirm backup policies are active

### Application Preparation
- Identify all EC2 instances connecting to database
- Prepare connection string updates
- Update application configuration management
- Prepare SSL/TLS certificates (if needed)
- Create rollback plan for application changes
- Schedule application team coordination

### DMS Homogeneous Migration Setup
DMS Homogeneous Migration is the recommended approach for PostgreSQL-to-PostgreSQL migrations. It is serverless, cost-effective, and uses native database tools under the hood.

**Setup follows the DMS naming convention ([AWS docs](https://docs.aws.amazon.com/dms/latest/userguide/data-migrations.html)):**

1. **Create IAM policy and role** for DMS homogeneous migration
2. **Store credentials in AWS Secrets Manager**
   - Source: `dms-source-<project-name>-<db-name>`
   - Target: `dms-target-<project-name>-<db-name>`
3. **Create subnet group** in existing VPC
   - Name: `dms-subnet-<project-name>`
4. **Create instance profile**
   - Name: `dms-ip-<project-name>`
5. **Create data providers**
   - Source: `dms-dp-source-<db-name>`
   - Target: `dms-dp-target-<db-name>`
6. **Create migration project**
   - Name: `dms-mp-<project-name>-<db-name>`
7. **Create and start data migration**
   - Name: `dms-dm-<project-name>-<db-name>`
   - Mode: Full load with ongoing replication (for minimal downtime)

**Note:** DMS Homogeneous Migration does not have built-in data validation. Use separate validation queries or DMS classic replication tasks for validation.

## Migration Execution

### Phase 1: Schema Migration
- Export schema using pg_dump (recommended for PostgreSQL-to-PostgreSQL)
- Review and modify schema if needed
- Create schema on target RDS/Aurora
- Migrate database objects: tables, functions, views, stored procedures
- Migrate users and roles
- **Do NOT create triggers and indexes yet** (create after full load to avoid failures and improve load performance)
- Validate schema structure

### Phase 2: Initial Data Load
- Start DMS Homogeneous Migration (full load) OR
- Execute pg_dump/pg_restore (for smaller databases)
- Monitor data transfer progress
- Validate row counts and data integrity
- Check for errors and warnings

### Phase 2.5: Post-Load Object Creation
- Create indexes on target database
- Create triggers on target database
- Create constraints (foreign keys, check constraints)
- **Gather statistics** using `ANALYZE` on all migrated tables
```sql
-- Gather statistics on all tables in a schema
ANALYZE VERBOSE;

-- Or per table
ANALYZE VERBOSE schema_name.table_name;
```
- Validate index creation and constraint integrity

### Phase 3: Change Data Capture (CDC)
- Enable CDC in DMS task
- Monitor replication lag
- Validate ongoing changes are replicated
- Keep replication running until cutover
- Monitor for any replication errors

### Phase 4: Data Validation
**Use DMS Data Validation** (available in DMS classic replication tasks) to automate validation on top of manual checks:

- **DMS Validation**: Enable data validation in DMS replication task settings to compare source and target row-by-row
- **Row count comparison**: Verify row counts match for all tables
- **Data type validation**: Confirm data types are preserved correctly
- **Object count comparison**: Compare counts of tables, views, functions, indexes, triggers, sequences
- **Checksum validation**: Run checksums on critical tables
- **Application-specific queries**: Run business logic validation queries
- **Foreign key validation**: Verify referential integrity

```sql
-- Row count comparison
SELECT schemaname, relname, n_live_tup FROM pg_stat_user_tables ORDER BY n_live_tup DESC;

-- Object count comparison
SELECT 'tables' AS object_type, COUNT(*) FROM information_schema.tables WHERE table_schema NOT IN ('pg_catalog','information_schema')
UNION ALL
SELECT 'views', COUNT(*) FROM information_schema.views WHERE table_schema NOT IN ('pg_catalog','information_schema')
UNION ALL
SELECT 'functions', COUNT(*) FROM information_schema.routines WHERE routine_schema NOT IN ('pg_catalog','information_schema')
UNION ALL
SELECT 'indexes', COUNT(*) FROM pg_indexes WHERE schemaname NOT IN ('pg_catalog','information_schema')
UNION ALL
SELECT 'triggers', COUNT(*) FROM information_schema.triggers WHERE trigger_schema NOT IN ('pg_catalog','information_schema')
UNION ALL
SELECT 'sequences', COUNT(*) FROM information_schema.sequences WHERE sequence_schema NOT IN ('pg_catalog','information_schema');

-- Data sampling
SELECT * FROM table_name ORDER BY RANDOM() LIMIT 1000;
```

### Phase 5: Application Cutover
- Schedule maintenance window
- Communicate with stakeholders
- Stop application writes to source database
- Wait for replication lag to reach zero
- Perform final data validation
- Update EC2 application connection strings
- Update AWS Secrets Manager (if used)
- Restart application services
- Validate application functionality
- Monitor application logs and performance

### Phase 6: Post-Cutover Validation
- Verify all applications connected to new database
- Monitor database performance metrics
- Check for connection errors
- Validate query performance
- Test application functionality end-to-end
- Monitor for 24-48 hours (hypercare)

## Rollback Procedures

### Rollback Triggers
- Data integrity issues discovered
- Application functionality failures
- Performance degradation
- Connectivity issues
- Critical errors in migration

### Rollback Steps
- Revert EC2 application connection strings
- Point applications back to source database
- Restart application services
- Validate application functionality
- Document rollback reason
- Plan remediation and retry

## Post-Migration Activities

### Immediate (0-7 days)
- Hypercare support and monitoring
- Performance tuning and optimization
- Resolve any issues or errors
- Update documentation
- Validate backup and restore procedures
- Test failover scenarios (Multi-AZ)

### Short-term (1-4 weeks)
- Right-size RDS/Aurora instances
- Optimize parameter groups
- Implement read replicas (if needed)
- Configure connection pooling (RDS Proxy)
- Fine-tune monitoring and alerting
- Conduct lessons learned session

### Decommissioning
- Verify all applications migrated
- Stop DMS replication tasks
- Delete DMS resources
- Archive source database backups
- Decommission source databases
- Update CMDB and documentation

## Migration Factory Operations

### Daily Standup
- Review migration progress
- Discuss blockers and issues
- Coordinate with application teams
- Update migration dashboard
- Plan next day activities

### Quality Assurance
- Data validation checks
- Application testing
- Performance verification
- Security compliance checks
- Documentation review

### Issue Management
- Track and prioritize issues
- Escalate critical problems
- Document resolutions
- Update runbooks
- Share lessons learned

## Monitoring & Validation

### Database Metrics
- CPU and memory utilization
- IOPS and throughput
- Connection count
- Replication lag (DMS)
- Query performance
- Error logs

### Application Metrics
- Connection errors
- Query latency
- Transaction throughput
- Application errors
- User experience metrics

### Data Validation Queries
```sql
-- Row count per table
SELECT schemaname, relname, n_live_tup FROM pg_stat_user_tables ORDER BY n_live_tup DESC;

-- Object count comparison (run on both source and target)
SELECT 'tables' AS object_type, COUNT(*) FROM information_schema.tables WHERE table_schema NOT IN ('pg_catalog','information_schema')
UNION ALL
SELECT 'views', COUNT(*) FROM information_schema.views WHERE table_schema NOT IN ('pg_catalog','information_schema')
UNION ALL
SELECT 'functions', COUNT(*) FROM information_schema.routines WHERE routine_schema NOT IN ('pg_catalog','information_schema')
UNION ALL
SELECT 'indexes', COUNT(*) FROM pg_indexes WHERE schemaname NOT IN ('pg_catalog','information_schema')
UNION ALL
SELECT 'triggers', COUNT(*) FROM information_schema.triggers WHERE trigger_schema NOT IN ('pg_catalog','information_schema')
UNION ALL
SELECT 'sequences', COUNT(*) FROM information_schema.sequences WHERE sequence_schema NOT IN ('pg_catalog','information_schema');
```

## Deliverables
- Migrated PostgreSQL databases on RDS/Aurora
- Updated EC2 application configurations
- Data validation reports
- Performance baseline reports
- Migration runbooks (per database)
- Lessons learned documentation
- Decommissioned source databases
- Updated architecture diagrams
- Operational handover documentation

## Success Criteria
- All databases migrated successfully
- Zero data loss or corruption
- Application functionality validated
- Performance meets or exceeds baseline
- Downtime within approved windows
- No critical security findings
- EC2 applications connected via private endpoints
- Monitoring and alerting operational
- Team trained on RDS/Aurora operations
- Source databases decommissioned

## Timeline
Typically 8-24 weeks depending on database count and complexity

## Best Practices
- Always use private connectivity (no public endpoints)
- Test migrations in non-production first
- Validate data integrity at every step
- Keep replication lag under 5 seconds
- Update connection strings via configuration management
- Use AWS Secrets Manager for credentials
- Enable SSL/TLS for all connections
- Monitor replication continuously
- Have rollback plan ready
- Document everything
- Communicate proactively with stakeholders

## Common Challenges & Solutions

### Challenge: High replication lag
- Solution: Increase DMS instance size, optimize source queries, batch large transactions

### Challenge: Connection string updates across many EC2 instances
- Solution: Use AWS Systems Manager Parameter Store or Secrets Manager, automate with scripts

### Challenge: SSL/TLS certificate issues
- Solution: Download RDS CA certificates, update application trust stores

### Challenge: Performance differences
- Solution: Adjust parameter groups, right-size instances, optimize queries

### Challenge: Extension compatibility
- Solution: Verify extension availability in RDS/Aurora, find alternatives if needed
