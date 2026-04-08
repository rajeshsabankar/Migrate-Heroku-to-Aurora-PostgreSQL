# Mobilize Phase - PostgreSQL Database Migration

## Overview
The Mobilize phase establishes the target AWS database environment, validates migration tools and processes, and executes pilot database migrations to build team expertise.

## Migration Context
- Source: PostgreSQL databases on 3rd-party platforms (GCP Cloud SQL, Azure Database, Heroku Postgres, Neon, Supabase, on-premises, etc.)
- Target: AWS RDS PostgreSQL or Amazon Aurora PostgreSQL
- Applications: Running on AWS EC2 (no application migration needed)
- Focus: Database infrastructure setup and pilot migrations

## Key Activities

### 1. Target Environment Setup

#### RDS/Aurora PostgreSQL Provisioning
- Create RDS PostgreSQL or Aurora PostgreSQL clusters in existing VPC (use default VPC if not specified)
- Configure custom parameter groups (not default): `<project-name>-<db-name>-pg`
- Configure custom cluster parameter groups (Aurora): `<project-name>-<db-name>-cluster-pg`
- Set up option groups (if needed)
- Configure automated backups and retention policies
- Enable Performance Insights and Enhanced Monitoring
- Set up Multi-AZ for high availability

#### Network Configuration
- Create DB subnet groups in appropriate VPCs
- Configure security groups for EC2-to-RDS connectivity
- Ensure private connectivity (no public endpoints)
- Set up VPC peering or Transit Gateway (if needed)
- Configure DNS for database endpoints
- Test connectivity from EC2 instances

#### Security & Encryption
- Enable encryption at rest using AWS KMS
- Configure SSL/TLS for encryption in transit
- Set up IAM database authentication (optional)
- Store credentials in AWS Secrets Manager using naming convention:
  - Source: `dms-source-<project-name>-<db-name>`
  - Target: `dms-target-<project-name>-<db-name>`
- Enable audit logging (pgAudit extension)
- Set up AWS CloudTrail for API auditing

### 2. Migration Tools Setup

#### AWS Database Migration Service (DMS)
- Use DMS Homogeneous Migration feature for PostgreSQL-to-PostgreSQL (serverless, lower cost, no SCT needed)
- Setup follows the DMS naming convention ([AWS docs](https://docs.aws.amazon.com/dms/latest/userguide/data-migrations.html)):
  1. Create subnet group: `dms-subnet-<project-name>`
  2. Create instance profile: `dms-ip-<project-name>`
  3. Create source data provider: `dms-dp-source-<db-name>`
  4. Create target data provider: `dms-dp-target-<db-name>`
  5. Create migration project: `dms-mp-<project-name>-<db-name>`
  6. Create data migration: `dms-dm-<project-name>-<db-name>`
- Test connectivity to source and target

#### Schema Migration Approach
**Use pg_dump for schema migration (recommended for PostgreSQL-to-PostgreSQL):**
- `pg_dump --schema-only` for schema export
- Native, simpler, no additional tools required
- Handles all standard PostgreSQL objects

**SCT is NOT needed** for PostgreSQL-to-PostgreSQL (homogeneous) migrations.

#### Native PostgreSQL Tools
- Set up pg_dump/pg_restore for schema and smaller databases
- Configure logical replication (if using native approach)
- Prepare data validation scripts
- Set up monitoring and alerting

### 3. Pilot Database Migrations

**Pilot migrations are recommended when:**
- Migrating 10+ databases (validate process before scale)
- Team lacks experience with AWS DMS or RDS/Aurora
- Complex database schemas or large data volumes
- Need to establish migration duration baselines
- Testing new migration tools or approaches
- Validating application connectivity patterns

**Skip pilot migrations when:**
- Migrating only 1-5 databases (go directly to production migration)
- Team has proven AWS DMS/RDS experience
- Simple, small databases with low risk
- Time constraints require immediate migration

#### Pilot Selection Criteria (if doing pilots)

**Who defines complexity:** Database owner/DBA and application team jointly assess each database using the criteria below.

**Database Complexity Classification:**

| Factor | Low | Medium | High |
|--------|-----|--------|------|
| Size | < 50 GB | 50-500 GB | > 500 GB |
| Tables | < 50 | 50-200 | > 200 |
| Extensions | Standard only | Few custom | Many custom/unsupported |
| Connections | < 50 concurrent | 50-200 | > 200 |
| Dependencies | Single app | 2-3 apps | 4+ apps or cross-team |
| Downtime tolerance | Hours | < 1 hour | Near-zero |

**How to select pilot databases:**
1. Database owner provides the list of all databases with above metrics
2. DBA classifies each database as Low/Medium/High complexity
3. Application team confirms criticality (non-critical, important, critical)
4. Select 2-5 databases that are non-critical AND span Low-to-Medium complexity
5. Include at least one database from each source platform (if migrating from multiple)
6. Avoid databases with active compliance audits or regulatory constraints

#### Pilot Migration Execution
- Execute schema migration using pg_dump
- Perform full load using DMS Homogeneous Migration
- Enable CDC for ongoing replication
- Validate data consistency and integrity
- Test application connectivity from EC2
- Measure migration performance and duration
- Document issues and resolutions

#### Application Testing
- Update EC2 application connection strings (test environment)
- Validate application functionality
- Perform load testing
- Verify query performance
- Test failover scenarios
- Validate backup and restore procedures

### 4. Migration Runbook Development

#### Standard Operating Procedures
- Pre-migration checklist
- Migration execution steps
- Data validation procedures
- Application cutover process
- Rollback procedures
- Post-migration verification

#### Automation Scripts
- Connection string update scripts
- Data validation queries
- Performance monitoring scripts
- Cutover automation
- Rollback automation

### 5. Monitoring & Alerting Setup

#### CloudWatch Configuration
- Database performance metrics
- Connection count monitoring
- Storage utilization alerts
- Replication lag monitoring (DMS)
- Error log monitoring

#### Performance Insights
- Enable Performance Insights
- Configure retention period
- Set up performance baselines
- Create performance dashboards

## Deliverables
- Operational RDS/Aurora PostgreSQL environment
- Configured DMS replication infrastructure (using Homogeneous Migration)
- Pilot migration completion reports (if pilots executed)
- Validated migration runbooks and procedures
- Data validation scripts and tools
- Application connectivity test results
- Migration automation scripts
- Monitoring and alerting dashboards
- Detailed wave plan for remaining databases

## Success Criteria
- Target RDS/Aurora environment operational and secure
- Private connectivity from EC2 to RDS validated
- Pilot databases successfully migrated (if pilots executed)
- Application functionality validated on target databases
- Data integrity verified (100% match)
- Migration runbooks tested and documented
- Team confident in migration process
- Downtime windows meet business requirements
- Rollback procedures validated

## Timeline
Typically 6-10 weeks

## Key Considerations
- Use existing VPC (default VPC if not specified)
- Use DMS Homogeneous Migration for PostgreSQL-to-PostgreSQL (serverless, cost-effective, no SCT needed)
- Use pg_dump `--schema-only` for schema migration
- Follow DMS naming convention: `dms-<resource>-<project-name>-<db-name>`
- Pilot migrations recommended for 10+ databases or complex scenarios
- Always use private connectivity (DB subnet groups, security groups)
- Never expose RDS/Aurora instances to public internet
- Test SSL/TLS connections from EC2 applications
- Validate parameter group settings match source configuration
- Ensure adequate DMS replication instance sizing
- Plan for minimal application downtime during cutover

## Next Steps
Proceed to Migrate phase for large-scale database migration execution
