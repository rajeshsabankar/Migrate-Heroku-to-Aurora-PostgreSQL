# AWS MAP Framework - PostgreSQL Database Migration

Documentation for migrating PostgreSQL databases from 3rd-party cloud to AWS RDS/Aurora PostgreSQL.

## Migration Context
- Source: PostgreSQL databases on 3rd-party platforms (GCP Cloud SQL, Azure Database, Heroku Postgres, Neon, Supabase, on-premises, etc.)
- Target: AWS RDS PostgreSQL or Amazon Aurora PostgreSQL
- Applications: Already running on AWS EC2 instances
- Focus: Database migration with minimal application disruption

## Migration Phases

1. **[Assess Phase](01-assess-phase.md)** - Database discovery, compatibility assessment, and TCO analysis
2. **[Mobilize Phase](02-mobilize-phase.md)** - Target environment setup and pilot database migrations
3. **[Migrate Phase](03-migrate-phase.md)** - Large-scale database migration execution
4. **[Modernize Phase](04-modernize-phase.md)** - Database optimization and AWS-native feature adoption

## Quick Reference

### Assess (3-6 weeks)
Discover PostgreSQL databases, assess compatibility, establish performance baselines, and build migration business case.

### Mobilize (6-10 weeks)
Set up RDS/Aurora environment, configure DMS, execute 2-5 pilot migrations, and validate runbooks.

### Migrate (8-24 weeks)
Execute wave-based database migrations using DMS or native PostgreSQL tools with minimal downtime.

### Modernize (Ongoing)
Optimize databases with Aurora features, implement HA/DR, enhance performance, and reduce costs.

## Key Success Factors
- Always use private connectivity (no public database endpoints)
- **All resources must be in the user's chosen AWS region** — confirm region during intake before provisioning
- Application may run on EC2 behind an ALB, or other hosting — confirm during intake
- Test migrations in non-production environments first
- Validate data integrity at every step
- Update EC2 application connection strings via automation
- Use AWS Secrets Manager for database credentials
- Enable SSL/TLS for all database connections
- Monitor replication lag continuously during migration
- Have rollback procedures ready and tested

## EC2-to-Aurora Connectivity Prerequisites

Before running any migration or restore commands from EC2, ensure:

1. **Security Group**: Aurora's security group must allow inbound TCP 5432 from the EC2 security group
   ```bash
   aws ec2 authorize-security-group-ingress \
     --group-id <aurora-sg-id> \
     --protocol tcp --port 5432 \
     --source-group <ec2-sg-id> \
     --region <aws-region>
   ```

2. **Developer Laptop Access** (if running pg_restore locally instead of from EC2):
   **NEVER open 0.0.0.0/0.** Auto-detect the developer's IP and add a scoped rule:
   ```bash
   DEVELOPER_IP=$(curl -s https://checkip.amazonaws.com)
   aws ec2 authorize-security-group-ingress \
     --group-id <aurora-sg-id> \
     --protocol tcp --port 5432 \
     --cidr ${DEVELOPER_IP}/32 \
     --region <aws-region>
   ```
   Remind the user to remove this rule after migration is complete.

3. **Application Access**: If the user has an application that needs to connect to the DB, ask them for the app's IP or security group and open access accordingly. Remind the user: "Your application needs port 5432 open to the Aurora cluster — let me know your app's network details."

4. **IAM Policy**: The EC2 instance role must have `SecretsManagerReadWrite` to retrieve the Aurora master password
   ```bash
   aws iam attach-role-policy \
     --role-name <ec2-instance-role-name> \
     --policy-arn arn:aws:iam::aws:policy/SecretsManagerReadWrite
   ```

5. **PostgreSQL Client**: Install pg tools on the EC2 instance
   ```bash
   yum install -y postgresql17
   ```

6. **Retrieve Password on EC2**: Use this pattern to connect from EC2
   ```bash
   export PGPASSWORD=$(aws secretsmanager get-secret-value \
     --secret-id "<rds-secret-id>" --region <aws-region> \
     --query SecretString --output text | python3 -c "import sys,json; print(json.load(sys.stdin)['password'])")
   psql "host=<aurora-endpoint> port=5432 dbname=<db> user=postgres sslmode=require"
   ```

## MCP Server Known Limitations
- The postgres MCP server injection filter blocks `CREATE FUNCTION` with `$$` delimiters
- For trigger functions and stored procedures, prepare a `.sql` file and run via psql manually (see `scripts/003_create_triggers.sql`)
- Multi-statement queries separated by `;` may be flagged — use single statements per MCP call
- When polling `get_job_status` for cluster creation, check every 60–90 seconds (not faster)

## AWS Services Used
- Amazon RDS PostgreSQL
- Amazon Aurora PostgreSQL
- AWS Database Migration Service (DMS)
- AWS Schema Conversion Tool (SCT)
- AWS Secrets Manager
- Amazon CloudWatch
- AWS Systems Manager Parameter Store
- Amazon RDS Proxy

## DMS Naming Convention
All DMS resources follow a consistent naming pattern ([AWS docs](https://docs.aws.amazon.com/dms/latest/userguide/data-migrations.html)):

| Resource | Naming Pattern |
|----------|---------------|
| Secrets Manager (source) | `dms-source-<project-name>-<db-name>` |
| Secrets Manager (target) | `dms-target-<project-name>-<db-name>` |
| Subnet group | `dms-subnet-<project-name>` |
| Instance profile | `dms-ip-<project-name>` |
| Source data provider | `dms-dp-source-<db-name>` |
| Target data provider | `dms-dp-target-<db-name>` |
| Migration project | `dms-mp-<project-name>-<db-name>` |
| Data migration | `dms-dm-<project-name>-<db-name>` |

## RDS/Aurora Naming Convention

| Resource | Naming Pattern |
|----------|---------------|
| Custom parameter group | `<project-name>-<db-name>-pg` |
| Custom cluster parameter group | `<project-name>-<db-name>-cluster-pg` |

## Migration Approaches
- **AWS DMS with CDC**: Minimal downtime, continuous replication (recommended)
- **Native PostgreSQL Logical Replication**: Built-in feature, real-time sync
- **Backup/Restore (pg_dump/pg_restore)**: Simple, requires downtime window
- **Snapshot and Restore**: Fast for large databases, longer downtime

## Security Best Practices
- Never make production RDS/Aurora instances publicly accessible — keep them in private subnets
- For local-machine migrations, use SSM Session Manager port forwarding through a bastion (recommended) or temporarily make the DB public for dev/test only and revert immediately after
- Never use 0.0.0.0/0 ingress rules on database security groups
- Always connect from EC2 via private subnets when possible
- Use security groups to restrict access — scope to specific source security groups or IPs
- Remind users to open port 5432 for their application's IP/security group if an app needs DB access
- Clean up migration-only resources (bastion instances, temporary ingress rules) after migration
- Enable encryption at rest and in transit
- Implement IAM database authentication
- Rotate credentials using AWS Secrets Manager
- Enable audit logging with pgAudit extension

## Resources
- [AWS Database Migration Service](https://aws.amazon.com/dms/)
- [Amazon RDS for PostgreSQL](https://aws.amazon.com/rds/postgresql/)
- [Amazon Aurora PostgreSQL](https://aws.amazon.com/rds/aurora/postgresql-features/)
- [AWS Schema Conversion Tool](https://aws.amazon.com/dms/schema-conversion-tool/)
- [PostgreSQL on AWS Best Practices](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_PostgreSQL.html)
