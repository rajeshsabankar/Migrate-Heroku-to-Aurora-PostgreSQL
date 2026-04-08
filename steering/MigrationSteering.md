# Migration Strategy — Heroku PostgreSQL to Aurora PostgreSQL

## IMPORTANT: User Input Required

This steering file is a reference template. All values in `<angle-brackets>` MUST be provided by the user. Do NOT assume or fill in defaults for region, cluster name, database name, Heroku app name, or any other project-specific values. Always ask the user first.

## Migration Context Template

Gather these details from the user before proceeding:

- Source: Heroku Postgres (`<heroku-plan>`, PG `<version>`, `<size>`, `<table-count>` tables)
- Target: Aurora PostgreSQL `<engine-version>` (cluster: `<cluster-identifier>`, `<aws-region>`)
- App: `<framework>` on `<hosting>` (e.g., EC2, ECS, Lambda, Heroku)
- Approach: determined by database size (see below)

## Migration Approach Selection by Database Size

**IMPORTANT: Heroku Postgres Limitation**

Heroku Postgres does NOT support logical replication to external targets ([Heroku docs](https://help.heroku.com/RQXS6YPK/does-heroku-postgres-support-logical-replication)). This eliminates DMS Homogeneous Migration and Native Logical Replication as options for Heroku → Aurora migrations.

| Approach | Best For | Downtime | Tools | Heroku Support |
|----------|----------|----------|-------|----------------|
| pg_dump/pg_restore | < 100 GB, simple schemas | Hours (full downtime) | pg_dump, pg_restore, heroku pg:backups | ✅ Supported |
| Heroku Fork → pg_dump | Any size, dump from fork | Hours (fork doesn't impact prod) | heroku pg:copy, pg_dump, pg_restore | ✅ Supported |
| Heroku Data Connectors (CDC) | Real-time streaming via Kafka | Near-zero (continuous) | Heroku Streaming Data Connectors, Kafka | ✅ Supported (requires Private Space + Kafka) |
| Bucardo (Trigger-Based) | 100 GB+, minimal downtime | Minimal (continuous replication) | Bucardo on EC2, trigger-based replication | ⚠️ Possible (complex setup) |
| DMS Homogeneous Migration | N/A | N/A | N/A | ❌ Not supported (requires logical replication) |
| Native Logical Replication | N/A | N/A | N/A | ❌ Not supported (Heroku blocks external replication) |

### Approach 1: pg_dump/pg_restore (Recommended for < 100 GB)
- Best for small databases < 100 GB or non-production
- Simple, no additional AWS services needed
- Requires downtime window for the full dump/restore cycle
- Heroku backup bandwidth: 10 MB/s
- Steps:
  1. `heroku pg:backups:capture -a <heroku-app>` → creates backup on Heroku
  2. `heroku pg:backups:download -a <heroku-app> -o /tmp/dump.backup` → downloads backup
  3. Transfer to host with Aurora access (EC2 via SSM or S3)
  4. `pg_restore --no-owner --no-acl -h <aurora-endpoint> -U postgres -d <db> /tmp/dump.backup`
  5. Update app connection strings and restart

### Approach 2: Heroku Fork → pg_dump (For larger databases, no prod impact)
- Create a Heroku Postgres fork (snapshot) of the production database
- Dump from the fork without impacting production traffic
- Heroku fork bandwidth: 10 MB/s
- Steps:
  1. `heroku addons:create heroku-postgresql:<plan> --fork <source-db> --app <app>` → creates fork
  2. Wait for fork to complete (Heroku will notify)
  3. `pg_dump` from fork → exports data
  4. `pg_restore` to Aurora → imports data
  5. Brief cutover window to switch connection strings (5-10 minutes)
- Downtime: Only during final cutover
- Cost: Heroku charges for the fork duration

### Approach 3: Heroku Data Connectors (CDC via Kafka)
- For real-time streaming of database changes to Kafka, then consume to Aurora
- Uses Change Data Capture (CDC) to stream Postgres events to Kafka topics
- Near-zero downtime migration with continuous replication

#### Prerequisites Validation (MUST CHECK BEFORE PROCEEDING)

**Before suggesting this approach, verify the following with the user:**

1. **Heroku Space Type:**
   ```bash
   heroku spaces:info <space-name>
   ```
   - Must show: `Space: private` or `Space: shield`
   - If app is NOT in a Private/Shield Space → **Approach 3 NOT available**

2. **Heroku Postgres Plan:**
   ```bash
   heroku pg:info -a <app-name>
   ```
   - Look for: `Plan: private-*` or `Plan: shield-*`
   - If plan is Standard/Premium/Essential → **Approach 3 NOT available**

3. **Apache Kafka Provisioned:**
   ```bash
   heroku addons -a <app-name> | grep kafka
   ```
   - Must show: `heroku-kafka (private-* or shield-*)`
   - If no Kafka or not Private/Shield → **Approach 3 NOT available**

4. **Same Private Space:**
   - Both Postgres and Kafka must be in the SAME Private Space
   - Verify via: `heroku addons:info <postgres-addon>` and `heroku addons:info <kafka-addon>`

5. **Database Requirements:**
   - Database encoding: UTF-8 (check via `SHOW server_encoding;`)
   - Tables must have primary keys (check via schema inspection)
   - Tables must not be partitioned (check via `\d+ table_name`)

**If ANY prerequisite fails, DO NOT suggest Approach 3. Recommend Approach 1 or 4 instead.**

#### Cost Estimate (Prorated to the Second)
- Standard Private Space: ~$1.39/hour (max $1,000/month)
- Private Heroku Postgres: ~$0.28/hour (~$200/month)
- Private Apache Kafka: ~$0.14/hour (~$100/month)
- **Total for 2-3 day migration: ~$60-100**
- Resources can be deleted after migration to stop charges
- **Steps:**
  1. Create app in Private/Shield Space
  2. Provision Private Heroku Postgres and Private Kafka add-ons
  3. Install Heroku CLI data plugin: `heroku plugins:install data`
  4. Create streaming connector:
     ```bash
     heroku data:connectors:create \
       --source <postgres-addon> \
       --store <kafka-addon> \
       --table public.table1 --table public.table2
     ```
  5. Build Kafka consumer to write changes to Aurora
  6. Perform initial full load (pg_dump → Aurora)
  7. Start Kafka consumer to apply ongoing changes
  8. Brief cutover window to switch app to Aurora
- **Limitations:**
  - Complex setup (requires Kafka infrastructure and consumer development)
  - Only works in Heroku Private/Shield Spaces (not available on standard plans)
  - Not a direct Postgres-to-Postgres replication
  - Connector can't keep up with high volume from many tables
- **Reference:** [Heroku Streaming Data Connectors](https://devcenter.heroku.com/articles/heroku-data-connectors)

### Approach 4: Bucardo (Trigger-Based Replication)
- For databases 100 GB+ requiring minimal downtime without Kafka infrastructure
- Trigger-based asynchronous replication (not logical replication)
- Works with legacy PostgreSQL (< 9.4) or when logical replication unavailable

#### Prerequisites Validation (MUST CHECK BEFORE PROCEEDING)

**Before suggesting this approach, validate table compatibility:**

1. **Check Primary Keys (REQUIRED for delta replication):**
   ```sql
   SELECT 
     t.table_schema,
     t.table_name,
     CASE WHEN pk.constraint_name IS NOT NULL THEN 'HAS PRIMARY KEY' ELSE 'MISSING PRIMARY KEY' END as pk_status
   FROM information_schema.tables t
   LEFT JOIN information_schema.table_constraints pk 
     ON t.table_schema = pk.table_schema 
     AND t.table_name = pk.table_name 
     AND pk.constraint_type = 'PRIMARY KEY'
   WHERE t.table_schema NOT IN ('pg_catalog', 'information_schema')
     AND t.table_type = 'BASE TABLE'
   ORDER BY t.table_schema, t.table_name;
   ```

2. **Generate Compatibility Report:**
   ```
   Compatible tables (have primary key):
   - Can use Bucardo for full load + delta replication
   
   Incompatible tables (no primary key):
   - Can use Bucardo for initial full load only
   - Delta changes will NOT replicate
   - Options: Add primary key OR use pg_dump/pg_restore for these tables
   ```

3. **Present Report to User:**
   - Show which tables are compatible
   - Show which tables need primary keys added
   - Ask user if they want to proceed or add primary keys first
   - If > 50% of tables lack primary keys → **Recommend Approach 1 instead**

**Example Validation Output:**
```
Bucardo Compatibility Check:
✅ Compatible (7 tables): users, sessions, aws_services, service_ratings, feature_requests, feature_upvotes, missing_features
❌ Incompatible (0 tables): None

Recommendation: All tables compatible. Bucardo can replicate all delta changes.
```

#### Infrastructure Requirements
- **EC2 instance for Bucardo** — t3.small or larger (Ubuntu 20.04+ or RHEL 7+)
- **PostgreSQL client tools** — Install on EC2
- **Network access** — EC2 must reach both Heroku (public) and Aurora (private VPC)
- **Estimated cost:** ~$15-35 for migration duration (can terminate EC2 after cutover)
- **Steps:**
  1. **Set up Bucardo server on EC2:**
     - Install Bucardo 5.4.1+ and dependencies (plperl, DBD::Pg, DBIx::Safe)
     - Create Bucardo superuser and repository database
     - Run `bucardo install` to initialize
  2. **Create security definer function** (workaround for RDS/Aurora lack of superuser):
     ```sql
     CREATE OR REPLACE FUNCTION rds_session_replication_role(role text)
     RETURNS text LANGUAGE plpgsql SECURITY DEFINER AS $$
     BEGIN
       EXECUTE 'SET session_replication_role = ' || quote_literal(role);
       RETURN role;
     END $$;
     ```
  3. **Perform initial full load:**
     - `pg_dump` from Heroku → `pg_restore` to Aurora
  4. **Configure Bucardo replication:**
     ```bash
     bucardo add db heroku_db dbhost=<heroku-endpoint> dbname=<db> dbuser=<user>
     bucardo add db aurora_db dbhost=<aurora-endpoint> dbname=<db> dbuser=postgres
     bucardo add table table1 table2 table3 herd=herd1 db=heroku_db
     bucardo add dbgroup heroku_to_aurora heroku_db:source aurora_db:target
     bucardo add sync sync1 relgroup=herd1 db=heroku_db,aurora_db
     bucardo start
     ```
  5. **Notify user about Bucardo triggers (MUST DO BEFORE `bucardo start`):**
     
     Bucardo creates trigger-based tracking objects on the **source** database. Before starting replication, present the following to the user and get explicit confirmation:
     
     ```
     ⚠️  Bucardo will create the following objects on your Heroku source database:
     
     Schema: bucardo
       - bucardo_delta_names          (tracking table)
       - bucardo_delta_targets        (tracking table)
       - bucardo_sequences            (tracking table)
       - bucardo_truncate_trigger     (tracking table)
       - bucardo_truncate_trigger_log (tracking table)
     
     Per-table delta/stage/track tables:
       - delta_public.<table_name>    (1 per table — captures row changes)
       - stage_public.<table_name>    (1 per table — staging for sync)
       - track_public.<table_name>    (1 per table — tracks sync progress)
     
     Per-table triggers:
       - bucardo_delta on each table  (AFTER INSERT/UPDATE/DELETE trigger)
     
     For <N> tables, this creates ~3N tracking tables + N triggers on the source.
     These are required for Bucardo to detect and replicate changes.
     They add minimal overhead but will be visible in schema inspection tools.
     ```
     
     Ask: "Bucardo needs to create these tracking triggers and tables on your Heroku source database. Proceed?"
     
     **Only start Bucardo after the user confirms.**
  5. **Monitor replication:**
     ```bash
     bucardo status sync1
     tail -f /var/log/bucardo/log.bucardo
     ```
  6. **Cutover:** Stop writes to Heroku, wait for Bucardo to catch up, switch app to Aurora
- **Limitations:**
  - Requires EC2 infrastructure for Bucardo server
  - More complex setup than native tools
  - Trigger-based (adds overhead to source database)
  - Requires manual monitoring and management
- **Reference:** [AWS Blog: Migrating with Bucardo](https://aws.amazon.com/blogs/database/migrating-legacy-postgresql-databases-to-amazon-rds-or-aurora-postgresql-using-bucardo/)

### Post-Load Steps (All Approaches)
1. Create indexes on target (skipped during load for performance)
2. Create triggers on target
3. Gather statistics: `ANALYZE VERBOSE;`
4. Validate row counts and object counts between source and target

## Migration Flow — pg_dump/pg_restore (Approach 1)

1. Capture Heroku backup: `heroku pg:backups:capture -a <heroku-app-name>`
2. Download dump locally: `heroku pg:backups:download -a <heroku-app-name> -o /tmp/heroku_dump.backup`
3. Transfer dump to the host with Aurora network access (e.g., EC2 via SSM)
4. Drop existing schema on target: `DROP SCHEMA public CASCADE; CREATE SCHEMA public;`
5. Restore: `pg_restore --no-owner --no-acl -h <aurora-endpoint> -U postgres -d <database-name> /tmp/heroku_dump.backup`
6. Gather statistics: `ANALYZE VERBOSE;`
7. Validate row counts: `SELECT schemaname, relname, n_live_tup FROM pg_stat_user_tables;`
8. Update application connection config to point to Aurora
9. Restart application and verify health

## Connectivity Prerequisites

**CRITICAL: NEVER open 0.0.0.0/0 on port 5432. NEVER make production databases publicly accessible.**

Production databases should stay in private subnets. For the migration restore step, use one of these methods:

### Method 1: SSM Session Manager Port Forwarding (recommended)

Keeps the database fully private. The developer tunnels through a bastion in the VPC:

```bash
# Start port-forwarding session (bastion must have SSM agent)
aws ssm start-session \
  --target <bastion-instance-id> \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters '{"host":["<aurora-endpoint>"],"portNumber":["5432"],"localPortNumber":["15432"]}' \
  --region <aws-region>

# pg_restore connects to localhost:15432 which tunnels to Aurora
pg_restore --no-owner --no-acl -h localhost -p 15432 -U postgres -d <database> /tmp/dump.backup
```

Aurora SG needs inbound TCP 5432 from the bastion SG only:
```bash
aws ec2 authorize-security-group-ingress \
  --group-id <aurora-sg-id> \
  --protocol tcp --port 5432 \
  --source-group <bastion-sg-id> \
  --region <aws-region>
```

### Method 2: Temporarily public (dev/test only)

⚠️ Only for non-production, throwaway databases. Auto-detect developer IP and scope the rule:
```bash
DEVELOPER_IP=$(curl -s https://checkip.amazonaws.com)
aws ec2 authorize-security-group-ingress \
  --group-id <aurora-sg-id> \
  --protocol tcp --port 5432 \
  --cidr ${DEVELOPER_IP}/32 \
  --region <aws-region>
```
Revert both public accessibility and the ingress rule immediately after migration.

### EC2 bastion / application access

- Aurora SG must allow inbound TCP 5432 from the EC2/app security group
- EC2 instance role needs `SecretsManagerReadWrite` for password retrieval
- Install PostgreSQL client tools on EC2: `yum install -y postgresql17`
- Retrieve password: `aws secretsmanager get-secret-value --secret-id <rds-secret-id> --region <aws-region>`

### Post-migration cleanup

- Terminate the bastion instance if it was created just for migration
- Or revoke the developer IP rule and revert public accessibility if Method 2 was used

## MCP Server Limitations
- Injection filter blocks `CREATE FUNCTION` with `$$` delimiters — use psql for triggers
- Injection filter blocks `DROP TABLE/DATABASE/SCHEMA` — use psql or SSM commands
- Multi-statement queries with `;` may be flagged — use single statements per MCP call
- Poll `get_job_status` every 60–90 seconds for cluster creation (not faster)

## Connection Configuration Patterns

### Pattern 1: Environment Variables (PG* vars)

```env
PGHOST=<aurora-cluster-endpoint>
PGPORT=5432
PGDATABASE=<database-name>
PGUSER=<username>
PGPASSWORD=<password-from-secrets-manager>
PGSSLMODE=require
```

### Pattern 2: DATABASE_URL (Single Connection String)

```env
DATABASE_URL=postgresql://<username>:<password>@<aurora-endpoint>:5432/<database-name>?sslmode=require
```

### Pattern 3: MCP Server Connection (Kiro Power)

Connect at runtime via `connect_to_database`:
```
region: "<aws-region>"
database_type: "APG"
connection_method: "rdsapi"
cluster_identifier: "<cluster-identifier>"
db_endpoint: ""
port: 5432
database: "<database-name>"
```

The `rdsapi` method uses IAM credentials from your AWS CLI profile — no password needed.

## Migration Cutover Checklist

1. Update application connection config to point to Aurora endpoint
2. Stop the application (or put in maintenance mode)
3. Perform final data sync if using CDC/replication
4. Restart the application with new connection config
5. Verify application health and data integrity
6. Monitor for errors in application logs

## Data Validation (Post-Migration)

After migration, verify:
- Table counts match between source and target
- Row counts match for each table
- Enum types and custom types are present
- Indexes are created and being used
- Triggers and functions are in place
- Application can read and write successfully
