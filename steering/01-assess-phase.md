# Assess Phase - PostgreSQL Database Migration

## Overview
The Assess phase builds a business case for migrating PostgreSQL databases from 3rd-party cloud providers to AWS RDS/Aurora PostgreSQL, evaluating current database environment and application readiness.

## Migration Context
- Source: PostgreSQL databases hosted on 3rd-party platforms (GCP Cloud SQL, Azure Database, Heroku Postgres, Neon, Supabase, on-premises, etc.)
- Target: AWS RDS PostgreSQL or Amazon Aurora PostgreSQL
- Applications: Already running on AWS EC2 instances
- Focus: Database migration with minimal application disruption

## Key Activities

### 1. Database Discovery & Inventory
- Identify all PostgreSQL database instances and versions
- Document database sizes, schemas, and object counts
- Map database-to-application dependencies
- Identify database users, roles, and permissions
- Document extensions and custom functions in use
- Tools: pg_dump `--schema-only`, custom discovery scripts

### 2. Application-Database Mapping
- Map EC2 applications to their PostgreSQL databases
- Document connection strings and authentication methods
- Identify connection pooling configurations
- Review application database access patterns
- Assess read/write workload distribution

### 3. Performance Baseline & Sizing
- Collect database performance metrics (CPU, memory, IOPS, connections)
- Analyze query performance and slow query logs
- Document peak usage patterns and growth trends
- Determine appropriate RDS/Aurora instance types
- Calculate storage requirements (data + indexes + growth)
- Tools: CloudWatch, database monitoring tools, AWS Compute Optimizer

### 4. Compatibility Assessment
- Verify PostgreSQL version compatibility with RDS/Aurora
- Identify unsupported extensions or features
- Review custom functions and stored procedures
- Assess replication configurations
- Document any 3rd-party tools or integrations
- Tools: pg_dump `--schema-only` for schema analysis, manual review

### 5. Network & Security Assessment
- Document current network architecture
- Plan VPC connectivity from EC2 to RDS/Aurora
- Review security groups and network ACLs
- Assess encryption requirements (in-transit and at-rest)
- Document compliance requirements (HIPAA, PCI-DSS, etc.)
- Plan private connectivity (avoid public endpoints)

### 6. TCO Analysis
- Calculate current 3rd-party cloud database costs
- Project AWS RDS/Aurora costs (On-Demand, Reserved Instances)
- Include data transfer costs
- Compare licensing costs (if applicable)
- Factor in operational overhead reduction
- Tools: AWS Pricing Calculator, Migration Evaluator

### 7. Migration Strategy Selection
- Evaluate migration approaches:
  - AWS DMS Homogeneous Migration (recommended) - serverless, minimal downtime, cost-effective
  - Native PostgreSQL logical replication - for teams with PostgreSQL expertise
  - pg_dump/pg_restore - for smaller databases or schema-only migration
- Schema migration: pg_dump `--schema-only` (no SCT needed for PostgreSQL-to-PostgreSQL)
- Assess downtime tolerance per application
- Identify pilot database candidates (see Mobilize phase for selection criteria)

### 8. DMS Resource Planning
Plan DMS resources using the naming convention ([AWS docs](https://docs.aws.amazon.com/dms/latest/userguide/data-migrations.html)):
- Secrets Manager secrets: `dms-source-<project-name>-<db-name>`, `dms-target-<project-name>-<db-name>`
- Subnet group: `dms-subnet-<project-name>`
- Instance profile: `dms-ip-<project-name>`
- Data providers: `dms-dp-source-<db-name>`, `dms-dp-target-<db-name>`
- Migration project: `dms-mp-<project-name>-<db-name>`
- Data migration: `dms-dm-<project-name>-<db-name>`

### 9. Infrastructure as Code Decision
- Use AWS CloudFormation for all resource provisioning (consistent across all phases)
- Define CloudFormation templates for:
  - RDS/Aurora PostgreSQL instances
  - Custom parameter groups and cluster parameter groups
  - Security groups and DB subnet groups
  - DMS resources (subnet groups, instance profiles, data providers)
  - Secrets Manager secrets
- Benefits: Repeatable deployments, version control, drift detection

### 10. Risk Assessment
- Identify migration risks and dependencies
- Document rollback procedures
- Assess data validation requirements
- Plan for application connection string updates
- Review backup and recovery strategies

## Deliverables
- PostgreSQL database inventory with versions and sizes
- Application-to-database dependency map
- Performance baseline report
- Compatibility assessment report
- Network architecture diagram (EC2 to RDS/Aurora)
- TCO comparison (3rd-party cloud vs AWS)
- Migration strategy recommendation per database
- DMS resource naming plan
- Risk assessment and mitigation plan
- Pilot database selection

## Success Criteria
- Complete database inventory documented
- Performance baselines established
- Compatibility issues identified and documented
- Network connectivity plan validated
- TCO analysis shows cost benefits
- Executive approval for migration
- Pilot databases selected

## Timeline
Typically 3-6 weeks depending on database portfolio size

## Next Steps
Proceed to Mobilize phase to set up target environment and execute pilot migrations
