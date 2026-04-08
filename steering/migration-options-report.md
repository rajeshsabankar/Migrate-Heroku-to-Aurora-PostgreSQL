# Heroku to Aurora PostgreSQL Migration — Options Report

## Executive Summary

This report evaluates four migration approaches for moving PostgreSQL databases from Heroku Postgres to Amazon Aurora PostgreSQL. The analysis considers database size, downtime tolerance, infrastructure requirements, cost, and Heroku-specific constraints.

### Key Finding

**Heroku Postgres does NOT support logical replication to external targets**, eliminating AWS DMS Homogeneous Migration and Native PostgreSQL Logical Replication as viable options.

### Recommended Approach by Database Size

| Database Size | Recommended Approach | Downtime | Cost | Complexity |
|---------------|---------------------|----------|------|------------|
| **< 100 GB** | pg_dump/pg_restore | 10-30 min | $0 | Low |
| **100-500 GB** | Heroku Fork → pg_dump | 5-10 min cutover | $10-50 | Medium |
| **500 GB+** | Bucardo (trigger-based) | Minimal | $15-35 | High |

### Quick Decision Matrix

- **Need simplicity + acceptable downtime?** → Use **Approach 1** (pg_dump/pg_restore)
- **Need minimal downtime + no Kafka?** → Use **Approach 4** (Bucardo)
- **Already have Heroku Private Space + Kafka?** → Use **Approach 3** (Heroku Data Connectors)
- **Need to dump without impacting prod?** → Use **Approach 2** (Heroku Fork)

---

## Detailed Approach Comparison

### Approach 1: pg_dump/pg_restore

**Overview:** Traditional backup and restore using Heroku's managed backup system.

**Best For:**
- Databases < 100 GB
- Non-production or development databases
- Simple schemas without complex dependencies
- Teams comfortable with downtime windows

**Prerequisites:**
- ✅ Heroku CLI installed and authenticated
- ✅ Host with network access to Aurora (EC2, local machine, etc.)
- ✅ PostgreSQL client tools (pg_restore)
- ✅ Aurora cluster provisioned

**Process:**
1. Capture Heroku backup: `heroku pg:backups:capture -a <app>`
2. Download backup: `heroku pg:backups:download -a <app> -o /tmp/dump.backup`
3. Transfer to host with Aurora access (if needed)
4. Restore to Aurora: `pg_restore --no-owner --no-acl -h <aurora-endpoint> -d <db> /tmp/dump.backup`
5. Update application connection strings
6. Restart application

**Downtime:**
- Backup capture: 1-5 minutes (depends on size)
- Download: ~10 MB/s bandwidth (850 MB = ~85 seconds)
- Restore: 2-10 minutes (depends on size and Aurora instance type)
- **Total: 10-30 minutes**

**Cost:**
- Infrastructure: $0 (uses existing resources)
- Data transfer: $0 (Heroku backup download is free)
- **Total: $0**

**Pros:**
- Simple, well-documented process
- No additional infrastructure required
- Heroku backup system is reliable
- Can be automated with scripts
- Works with all Heroku plans (Essential, Standard, Premium)

**Cons:**
- Requires full downtime window
- Not suitable for very large databases (> 100 GB)
- Backup bandwidth limited to 10 MB/s

**Compatibility:**
- ✅ All Heroku Postgres plans
- ✅ All database sizes (practical limit: < 100 GB)
- ✅ All table structures

---

### Approach 2: Heroku Fork → pg_dump

**Overview:** Create a Heroku Postgres fork (snapshot), dump from the fork without impacting production.

**Best For:**
- Databases 100-500 GB
- Production databases where dump process would impact performance
- Teams needing to test migration without affecting prod
- Scenarios where you need multiple migration attempts

**Prerequisites:**
- ✅ Heroku plan supports Fork (Standard, Premium, Enterprise)
- ✅ Sufficient Heroku credits for fork duration
- ✅ Host with network access to Aurora
- ✅ PostgreSQL client tools

**Process:**
1. Create fork: `heroku addons:create heroku-postgresql:<plan> --fork DATABASE_URL --app <app>`
2. Wait for fork to complete (Heroku notifies via email)
3. Dump from fork: `pg_dump -Fc <fork-url> > /tmp/dump.backup`
4. Restore to Aurora: `pg_restore --no-owner --no-acl -h <aurora-endpoint> -d <db> /tmp/dump.backup`
5. Update application connection strings
6. Restart application
7. Delete fork: `heroku addons:destroy <fork-addon>`

**Downtime:**
- Fork creation: 0 minutes (doesn't impact prod)
- Dump from fork: 0 minutes (doesn't impact prod)
- Restore: 5-30 minutes (depends on size)
- Cutover: 5-10 minutes (connection string update + restart)
- **Total: 5-10 minutes** (only during cutover)

**Cost:**
- Fork: Prorated to the second (e.g., Standard 0 = ~$2/hour)
- For 24-hour fork duration: ~$50
- Data transfer: $0
- **Total: $10-50** (depends on fork duration and plan)

**Pros:**
- No impact on production during dump
- Can test migration multiple times
- Shorter cutover window than Approach 1
- Works with Standard, Premium, Enterprise plans

**Cons:**
- Requires Heroku credits for fork
- Fork is a point-in-time snapshot (changes after fork not included)
- Still requires downtime during cutover
- Fork creation time varies (can take hours for large databases)

**Compatibility:**
- ✅ Standard, Premium, Enterprise plans
- ❌ Essential plans (Fork not supported)
- ✅ All database sizes
- ✅ All table structures

---

### Approach 3: Heroku Data Connectors (CDC via Kafka)

**Overview:** Real-time Change Data Capture streaming to Kafka, then consume to Aurora.

**Best For:**
- Organizations already using Heroku Private Spaces
- Real-time data streaming requirements
- Near-zero downtime migrations
- Teams with Kafka expertise

**Prerequisites Validation (MUST CHECK BEFORE PROCEEDING):**

Run these commands and verify ALL conditions are met:

1. **Verify Private/Shield Space:**
   ```bash
   heroku spaces:info <space-name>
   ```
   Expected: `Space: private` or `Space: shield`
   
   ❌ **If app is NOT in Private/Shield Space → STOP. Approach 3 NOT available.**

2. **Verify Private Heroku Postgres:**
   ```bash
   heroku pg:info -a <app-name>
   ```
   Expected: `Plan: private-*` or `Plan: shield-*`
   
   ❌ **If plan is Standard/Premium/Essential → STOP. Approach 3 NOT available.**

3. **Verify Private Apache Kafka:**
   ```bash
   heroku addons -a <app-name> | grep kafka
   ```
   Expected: `heroku-kafka (private-* or shield-*)`
   
   ❌ **If no Kafka or not Private/Shield → STOP. Approach 3 NOT available.**

4. **Verify Same Space:**
   ```bash
   heroku addons:info <postgres-addon> | grep Space
   heroku addons:info <kafka-addon> | grep Space
   ```
   Expected: Both show the same Space name
   
   ❌ **If different Spaces → STOP. Approach 3 NOT available.**

5. **Verify Database Requirements:**
   ```sql
   -- Check encoding
   SHOW server_encoding; -- Must be UTF8
   
   -- Check primary keys
   SELECT t.table_name
   FROM information_schema.tables t
   LEFT JOIN information_schema.table_constraints pk 
     ON t.table_name = pk.table_name AND pk.constraint_type = 'PRIMARY KEY'
   WHERE t.table_schema = 'public' AND t.table_type = 'BASE TABLE' AND pk.constraint_name IS NULL;
   ```
   Expected: No tables without primary keys
   
   ❌ **If tables lack primary keys → Add primary keys first OR use different approach.**

**If ALL prerequisites pass, proceed with setup. Otherwise, recommend Approach 1 or 4.**
# Heroku to Aurora PostgreSQL Migration — Options Report

## Executive Summary

This report evaluates four migration approaches for moving PostgreSQL databases from Heroku Postgres to Amazon Aurora PostgreSQL. The analysis considers database size, downtime tolerance, infrastructure requirements, cost, and Heroku-specific constraints.

### Key Finding

**Heroku Postgres does NOT support logical replication to external targets**, eliminating AWS DMS Homogeneous Migration and Native PostgreSQL Logical Replication as viable options.

### Recommended Approach by Database Size

| Database Size | Recommended Approach | Downtime | Cost | Complexity |
|---------------|---------------------|----------|------|------------|
| **< 100 GB** | pg_dump/pg_restore | 10-30 min | $0 | Low |
| **100-500 GB** | Heroku Fork → pg_dump | 5-10 min cutover | $10-50 | Medium |
| **500 GB+** | Bucardo (trigger-based) | Minimal | $15-35 | High |

### Quick Decision Matrix

- **Need simplicity + acceptable downtime?** → Use **Approach 1** (pg_dump/pg_restore)
- **Need minimal downtime + no Kafka?** → Use **Approach 4** (Bucardo)
- **Already have Heroku Private Space + Kafka?** → Use **Approach 3** (Heroku Data Connectors)
- **Need to dump without impacting prod?** → Use **Approach 2** (Heroku Fork)

---

## Detailed Approach Comparison

### Approach 1: pg_dump/pg_restore

**Overview:** Traditional backup and restore using Heroku's managed backup system.

**Best For:**
- Databases < 100 GB
- Non-production or development databases
- Simple schemas without complex dependencies
- Teams comfortable with downtime windows

**Prerequisites:**
- ✅ Heroku CLI installed and authenticated
- ✅ Host with network access to Aurora (EC2, local machine, etc.)
- ✅ PostgreSQL client tools (pg_restore)
- ✅ Aurora cluster provisioned

**Process:**
1. Capture Heroku backup: `heroku pg:backups:capture -a <app>`
2. Download backup: `heroku pg:backups:download -a <app> -o /tmp/dump.backup`
3. Transfer to host with Aurora access (if needed)
4. Restore to Aurora: `pg_restore --no-owner --no-acl -h <aurora-endpoint> -d <db> /tmp/dump.backup`
5. Update application connection strings
6. Restart application

**Downtime:**
- Backup capture: 1-5 minutes (depends on size)
- Download: ~10 MB/s bandwidth (850 MB = ~85 seconds)
- Restore: 2-10 minutes (depends on size and Aurora instance type)
- **Total: 10-30 minutes**

**Cost:**
- Infrastructure: $0 (uses existing resources)
- Data transfer: $0 (Heroku backup download is free)
- **Total: $0**

**Pros:**
- Simple, well-documented process
- No additional infrastructure required
- Heroku backup system is reliable
- Can be automated with scripts
- Works with all Heroku plans (Essential, Standard, Premium)

**Cons:**
- Requires full downtime window
- Not suitable for very large databases (> 100 GB)
- Backup bandwidth limited to 10 MB/s

**Compatibility:**
- ✅ All Heroku Postgres plans
- ✅ All database sizes (practical limit: < 100 GB)
- ✅ All table structures

---

### Approach 2: Heroku Fork → pg_dump

**Overview:** Create a Heroku Postgres fork (snapshot), dump from the fork without impacting production.

**Best For:**
- Databases 100-500 GB
- Production databases where dump process would impact performance
- Teams needing to test migration without affecting prod
- Scenarios where you need multiple migration attempts

**Prerequisites:**
- ✅ Heroku plan supports Fork (Standard, Premium, Enterprise)
- ✅ Sufficient Heroku credits for fork duration
- ✅ Host with network access to Aurora
- ✅ PostgreSQL client tools

**Process:**
1. Create fork: `heroku addons:create heroku-postgresql:<plan> --fork DATABASE_URL --app <app>`
2. Wait for fork to complete (Heroku notifies via email)
3. Dump from fork: `pg_dump -Fc <fork-url> > /tmp/dump.backup`
4. Restore to Aurora: `pg_restore --no-owner --no-acl -h <aurora-endpoint> -d <db> /tmp/dump.backup`
5. Update application connection strings
6. Restart application
7. Delete fork: `heroku addons:destroy <fork-addon>`

**Downtime:**
- Fork creation: 0 minutes (doesn't impact prod)
- Dump from fork: 0 minutes (doesn't impact prod)
- Restore: 5-30 minutes (depends on size)
- Cutover: 5-10 minutes (connection string update + restart)
- **Total: 5-10 minutes** (only during cutover)

**Cost:**
- Fork: Prorated to the second (e.g., Standard 0 = ~$2/hour)
- For 24-hour fork duration: ~$50
- Data transfer: $0
- **Total: $10-50** (depends on fork duration and plan)

**Pros:**
- No impact on production during dump
- Can test migration multiple times
- Shorter cutover window than Approach 1
- Works with Standard, Premium, Enterprise plans

**Cons:**
- Requires Heroku credits for fork
- Fork is a point-in-time snapshot (changes after fork not included)
- Still requires downtime during cutover
- Fork creation time varies (can take hours for large databases)

**Compatibility:**
- ✅ Standard, Premium, Enterprise plans
- ❌ Essential plans (Fork not supported)
- ✅ All database sizes
- ✅ All table structures

---

### Approach 3: Heroku Data Connectors (CDC via Kafka)

**Overview:** Real-time Change Data Capture streaming to Kafka, then consume to Aurora.

**Best For:**
- Organizations already using Heroku Private Spaces
- Real-time data streaming requirements
- Near-zero downtime migrations
- Teams with Kafka expertise

**Prerequisites Validation (MUST CHECK BEFORE PROCEEDING):**

Run these commands and verify ALL conditions are met:

1. **Verify Private/Shield Space:**
   ```bash
   heroku spaces:info <space-name>
   ```
   Expected: `Space: private` or `Space: shield`
   
   ❌ **If app is NOT in Private/Shield Space → STOP. Approach 3 NOT available.**

2. **Verify Private Heroku Postgres:**
   ```bash
   heroku pg:info -a <app-name>
   ```
   Expected: `Plan: private-*` or `Plan: shield-*`
   
   ❌ **If plan is Standard/Premium/Essential → STOP. Approach 3 NOT available.**

3. **Verify Private Apache Kafka:**
   ```bash
   heroku addons -a <app-name> | grep kafka
   ```
   Expected: `heroku-kafka (private-* or shield-*)`
   
   ❌ **If no Kafka or not Private/Shield → STOP. Approach 3 NOT available.**

4. **Verify Same Space:**
   ```bash
   heroku addons:info <postgres-addon> | grep Space
   heroku addons:info <kafka-addon> | grep Space
   ```
   Expected: Both show the same Space name
   
   ❌ **If different Spaces → STOP. Approach 3 NOT available.**

5. **Verify Database Requirements:**
   ```sql
   -- Check encoding
   SHOW server_encoding; -- Must be UTF8
   
   -- Check primary keys
   SELECT t.table_name
   FROM information_schema.tables t
   LEFT JOIN information_schema.table_constraints pk 
     ON t.table_name = pk.table_name AND pk.constraint_type = 'PRIMARY KEY'
   WHERE t.table_schema = 'public' AND t.table_type = 'BASE TABLE' AND pk.constraint_name IS NULL;
   ```
   Expected: No tables without primary keys
   
   ❌ **If tables lack primary keys → Add primary keys first OR use different approach.**

**If ALL prerequisites pass, proceed with setup. Otherwise, recommend Approach 1 or 4.**

**Process:**
1. Install Heroku CLI data plugin: `heroku plugins:install data`
2. Create streaming connector:
   ```bash
   heroku data:connectors:create \
     --source <postgres-addon> \
     --store <kafka-addon> \
     --table public.table1 --table public.table2
   ```
3. Wait for connector provisioning (~15-20 minutes)
4. Build Kafka consumer to write changes to Aurora
5. Perform initial full load (pg_dump → Aurora)
6. Start Kafka consumer to apply ongoing changes
7. Monitor replication lag
8. Brief cutover window to switch app to Aurora

**Downtime:**
- Initial load: 0 minutes (doesn't impact prod)
- CDC replication: 0 minutes (continuous)
- Cutover: 2-5 minutes (connection string update)
- **Total: 2-5 minutes**

**Cost (Prorated to the Second):**
- Standard Private Space: ~$1.39/hour (max $1,000/month)
- Private Heroku Postgres: ~$0.28/hour (~$200/month)
- Private Apache Kafka: ~$0.14/hour (~$100/month)
- **For 2-3 day migration: ~$60-100**
- Resources can be deleted after migration to stop charges

**Pros:**
- Near-zero downtime
- Real-time replication
- Can validate data before cutover
- Kafka topics can be reused for other purposes

**Cons:**
- Requires Heroku Private Space infrastructure (~$1,300/month if not already provisioned)
- Complex setup (CDC → Kafka → consumer → Aurora)
- Requires Kafka consumer development
- Not a direct Postgres-to-Postgres replication
- Connector can't keep up with high volume from many tables
- Only works in Heroku Private/Shield Spaces

**Compatibility:**
- ❌ Essential plans (no Private Space support)
- ❌ Standard plans (no Private Space support)
- ✅ Private/Shield Postgres in Private/Shield Spaces only
- ✅ Tables must have primary keys
- ✅ Tables must not be partitioned
- ✅ Database encoding must be UTF-8

**Reference:** [Heroku Streaming Data Connectors](https://devcenter.heroku.com/articles/heroku-data-connectors)

---

### Approach 4: Bucardo (Trigger-Based Replication)

**Overview:** Trigger-based asynchronous replication using Bucardo on EC2.

**Best For:**
- Databases 100 GB+ requiring minimal downtime
- Teams without Kafka infrastructure
- Legacy PostgreSQL (< 9.4) migrations
- Scenarios where logical replication is unavailable

**Prerequisites Validation (MUST CHECK BEFORE PROCEEDING):**

**Step 1: Check Table Compatibility**

Run this query on the Heroku database to identify tables with/without primary keys:

```sql
SELECT 
  t.table_schema,
  t.table_name,
  CASE WHEN pk.constraint_name IS NOT NULL THEN 'COMPATIBLE' ELSE 'INCOMPATIBLE' END as bucardo_status,
  CASE WHEN pk.constraint_name IS NOT NULL THEN 'Full load + delta replication' ELSE 'Full load only (no delta)' END as replication_mode
FROM information_schema.tables t
LEFT JOIN information_schema.table_constraints pk 
  ON t.table_schema = pk.table_schema 
  AND t.table_name = pk.table_name 
  AND pk.constraint_type = 'PRIMARY KEY'
WHERE t.table_schema NOT IN ('pg_catalog', 'information_schema')
  AND t.table_type = 'BASE TABLE'
ORDER BY bucardo_status DESC, t.table_name;
```

**Step 2: Generate Compatibility Report**

Present this report to the user:

```
Bucardo Table Compatibility Report:

✅ COMPATIBLE TABLES (have primary key):
  - <table1>
  - <table2>
  - <table3>
  → These tables support full load + delta replication

❌ INCOMPATIBLE TABLES (no primary key):
  - <table4>
  - <table5>
  → These tables support full load only (delta changes will NOT replicate)

Options for incompatible tables:
1. Add primary keys before migration
2. Use pg_dump/pg_restore for these specific tables
3. Accept that delta changes won't replicate (full load only)

Recommendation:
- If > 50% of tables are incompatible → Use Approach 1 (pg_dump/pg_restore) instead
- If < 50% incompatible → Proceed with Bucardo, handle incompatible tables separately
```

**Step 3: Infrastructure Requirements**

- ✅ EC2 instance for Bucardo server (t3.small or larger, Ubuntu 20.04+ or RHEL 7+)
- ✅ Network access from EC2 to both Heroku (public) and Aurora (private VPC)
- ✅ PostgreSQL client tools on EC2
- ✅ Estimated cost: ~$15-35 for migration duration

**If table compatibility is acceptable, proceed with setup. Otherwise, recommend Approach 1.**

**Process:**
1. **Set up Bucardo server on EC2:**
   - Launch EC2 instance (Ubuntu 20.04, t3.small)
   - Install Bucardo 5.4.1+ and dependencies:
     ```bash
     apt-get install postgresql-plperl-14 libdbd-pg-perl libboolean-perl \
       build-essential libdbd-mock-perl libanyevent-dbd-pg-perl \
       libpg-hstore-perl libpgobject-perl
     wget http://bucardo.org/downloads/Bucardo-5.4.1.tar.gz
     tar xvfz Bucardo-5.4.1.tar.gz && cd Bucardo-5.4.1
     perl Makefile.PL && make && sudo make install
     ```
   - Create Bucardo superuser and repository:
     ```sql
     CREATE USER bucardo SUPERUSER;
     CREATE DATABASE bucardo OWNER bucardo;
     ```
   - Initialize: `sudo bucardo install`

2. **Create security definer function** (workaround for Aurora lack of superuser):
   ```sql
   -- Run on Aurora
   CREATE OR REPLACE FUNCTION rds_session_replication_role(role text)
   RETURNS text LANGUAGE plpgsql SECURITY DEFINER AS $$
   BEGIN
     EXECUTE 'SET session_replication_role = ' || quote_literal(role);
     RETURN role;
   END $$;
   
   GRANT EXECUTE ON FUNCTION rds_session_replication_role(text) TO postgres;
   ```

3. **Perform initial full load:**
   ```bash
   pg_dump -Fc -h <heroku-endpoint> -U <user> <db> > /tmp/dump.backup
   pg_restore --no-owner --no-acl -h <aurora-endpoint> -U postgres -d <db> /tmp/dump.backup
   ```

4. **Configure Bucardo replication:**
   ```bash
   # Add databases
   bucardo add db heroku_db dbhost=<heroku-endpoint> dbname=<db> dbuser=<user> dbpass=<pass>
   bucardo add db aurora_db dbhost=<aurora-endpoint> dbname=<db> dbuser=postgres dbpass=<pass>
   
   # Add tables to herd (only compatible tables with primary keys)
   bucardo add table table1 table2 table3 herd=herd1 db=heroku_db
   
   # Add database group
   bucardo add dbgroup heroku_to_aurora heroku_db:source aurora_db:target
   
   # Create and start sync
   bucardo add sync sync1 relgroup=herd1 db=heroku_db,aurora_db
   bucardo start
   ```

5. **Monitor replication:**
   ```bash
   bucardo status sync1
   tail -f /var/log/bucardo/log.bucardo
   ```

6. **Cutover:**
   - Stop writes to Heroku
   - Wait for Bucardo to catch up (check lag)
   - Update app connection strings to Aurora
   - Restart application
   - Verify functionality

7. **Cleanup:**
   - Stop Bucardo: `bucardo stop`
   - Terminate EC2 instance

**Downtime:**
- Initial load: 0 minutes (doesn't impact prod)
- Replication: 0 minutes (continuous)
- Cutover: 5-15 minutes (stop writes + catch up + switch)
- **Total: 5-15 minutes**

**Cost:**
- EC2 t3.small: ~$0.02/hour (~$15 for 3-day migration)
- Data transfer (Heroku → EC2 → Aurora): ~$10-20 one-time
- **Total: ~$15-35**

**Pros:**
- Minimal downtime (continuous replication)
- No Kafka infrastructure required
- Works with all Heroku plans (Essential, Standard, Premium)
- Can validate data before cutover
- Proven for large database migrations

**Cons:**
- Requires EC2 infrastructure setup
- Complex Bucardo configuration
- Trigger-based (adds overhead to source database)
- Tables without primary keys can't replicate delta changes
- Requires manual monitoring and management
- Security definer function workaround needed for Aurora

**Compatibility:**
- ✅ All Heroku Postgres plans
- ✅ Databases 100 GB+ (practical for minimal downtime)
- ⚠️ Tables MUST have primary keys for delta replication
- ⚠️ Tables without primary keys: full load only (no delta)

**Reference:** [AWS Blog: Migrating with Bucardo](https://aws.amazon.com/blogs/database/migrating-legacy-postgresql-databases-to-amazon-rds-or-aurora-postgresql-using-bucardo/)

---

## Approach Selection Flowchart

```
START: Heroku → Aurora PostgreSQL Migration

├─ Database Size < 100 GB?
│  ├─ YES → Use Approach 1 (pg_dump/pg_restore)
│  │        Cost: $0, Downtime: 10-30 min
│  │
│  └─ NO → Continue to next check
│
├─ Already have Heroku Private Space + Private Kafka?
│  ├─ YES → Verify prerequisites for Approach 3
│  │        ├─ All prerequisites met? → Use Approach 3 (Heroku Data Connectors)
│  │        │                           Cost: ~$60-100, Downtime: 2-5 min
│  │        └─ Prerequisites not met? → Continue to next check
│  │
│  └─ NO → Continue to next check
│
├─ Database Size 100-500 GB + Can afford downtime during dump?
│  ├─ YES → Use Approach 2 (Heroku Fork → pg_dump)
│  │        Cost: $10-50, Downtime: 5-10 min cutover
│  │
│  └─ NO → Continue to next check
│
└─ Database Size 500 GB+ + Need minimal downtime?
   ├─ YES → Check table compatibility for Approach 4
   │        ├─ Run primary key check query
   │        ├─ Generate compatibility report
   │        ├─ > 50% tables incompatible? → Use Approach 1 or 2
   │        └─ < 50% incompatible? → Use Approach 4 (Bucardo)
   │                                  Cost: $15-35, Downtime: 5-15 min
   │
   └─ NO → Use Approach 1 (pg_dump/pg_restore)
            Cost: $0, Downtime: 10-30 min
```

---

## Cost-Benefit Analysis

| Approach | Setup Time | Migration Time | Total Cost | Downtime | Complexity | ROI |
|----------|-----------|----------------|------------|----------|------------|-----|
| **1. pg_dump/pg_restore** | 0 hours | 1-4 hours | $0 | 10-30 min | Low | ⭐⭐⭐⭐⭐ Best for < 100 GB |
| **2. Heroku Fork** | 1 hour | 1-2 days | $10-50 | 5-10 min | Medium | ⭐⭐⭐⭐ Good for 100-500 GB |
| **3. Heroku CDC** | 4-8 hours | 2-3 days | $60-100 | 2-5 min | High | ⭐⭐ Only if already have Private Space |
| **4. Bucardo** | 4-6 hours | 2-3 days | $15-35 | 5-15 min | High | ⭐⭐⭐ Good for 500 GB+ |

---

## Risk Assessment

| Risk | Approach 1 | Approach 2 | Approach 3 | Approach 4 |
|------|-----------|-----------|-----------|-----------|
| **Data loss** | Low | Low | Very Low | Low |
| **Extended downtime** | Medium | Low | Very Low | Low |
| **Migration failure** | Low | Low | Medium | Medium |
| **Cost overrun** | None | Low | Medium | Low |
| **Complexity issues** | Low | Low | High | High |
| **Rollback difficulty** | Low | Low | Medium | Medium |

---

## Recommendations by Scenario

### Scenario 1: Small Database (< 100 GB), Non-Critical App
**Recommended:** Approach 1 (pg_dump/pg_restore)
- **Why:** Simple, $0 cost, 10-30 min downtime is acceptable
- **Alternative:** None needed

### Scenario 2: Medium Database (100-500 GB), Production App
**Recommended:** Approach 2 (Heroku Fork → pg_dump)
- **Why:** No prod impact during dump, short cutover, reasonable cost
- **Alternative:** Approach 4 if downtime must be < 10 minutes

### Scenario 3: Large Database (500 GB+), Mission-Critical App
**Recommended:** Approach 4 (Bucardo)
- **Why:** Minimal downtime, no Kafka infrastructure needed, proven for large migrations
- **Alternative:** Approach 3 if already have Private Space + Kafka

### Scenario 4: Already Using Heroku Private Space + Kafka
**Recommended:** Approach 3 (Heroku Data Connectors)
- **Why:** Leverage existing infrastructure, near-zero downtime
- **Alternative:** Approach 4 if Kafka consumer development is too complex

---

## Post-Migration Validation Checklist

Regardless of approach, validate these after migration:

- [ ] Row counts match between source and target
- [ ] Object counts match (tables, views, functions, indexes, triggers)
- [ ] Application connects successfully to Aurora
- [ ] Application functionality works end-to-end
- [ ] Query performance meets or exceeds baseline
- [ ] No connection errors in application logs
- [ ] Backup and restore procedures tested
- [ ] Monitoring and alerting operational
- [ ] Source database can be safely decommissioned

---

## Next Steps

1. Determine your database size and downtime tolerance
2. Follow the flowchart to select the appropriate approach
3. Validate prerequisites for your selected approach
4. Review the detailed process steps in the corresponding section
5. Execute migration in a test environment first (if possible)
6. Schedule production migration window
7. Execute migration following the documented process
8. Validate post-migration checklist
9. Decommission Heroku database after validation period

---

**Document Version:** 1.0  
**Last Updated:** March 2026  
**Author:** Platform Team
