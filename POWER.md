---
name: "heroku-to-apg-migration"
displayName: "Heroku to Aurora PostgreSQL Migration"
description: "Migrate PostgreSQL databases from Heroku Postgres to Amazon Aurora PostgreSQL using AWS MAP Framework methodology — includes IaC template generation (CDK, Terraform, CloudFormation), SSM-based remote execution, pg_dump/pg_restore and DMS migration paths, post-migration validation, and application cutover automation."
keywords: ["heroku", "aurora", "postgresql", "postgres", "migration", "migrate", "database", "replicate", "replication", "dms", "pg_dump", "pg_restore", "aws", "rds", "transfer", "move database", "database migration", "heroku postgres", "copy database", "db migration", "cutover", "switchover", "move off heroku", "leave heroku", "heroku export", "import database", "restore aurora", "heroku to aws", "heroku to amazon", "migrate postgres", "database copy", "switch database"]
author: "Rajesh Kumar Sabankar, Aidin Khosrowshahi"
---

# Heroku to Aurora PostgreSQL Migration

## Overview

This power automates migrating a PostgreSQL database from Heroku Postgres to Amazon Aurora PostgreSQL. It covers the full migration lifecycle — assessment, target provisioning, data migration, application cutover, and post-migration validation.

The agent executes each step automatically using the Postgres MCP server (for Aurora operations) and shell commands (for Heroku CLI, AWS CLI, SSM). The user only needs to provide details and confirm at critical decision points.

## Getting Started — MANDATORY Intake Flow

**CRITICAL: You MUST complete ALL 4 steps below before calling ANY MCP tools or executing ANY shell commands. Do NOT assume any values. Do NOT use hardcoded defaults. Do NOT skip steps. Ask the user and wait for their response at each step.**

**NEVER auto-detect or assume: AWS region, cluster name, database name, Heroku app name, or any project-specific values.**

### Step 1: Source Database Details (Heroku)

Ask the user for ALL of the following. Do not proceed until you have answers:
- **Heroku app name** (e.g., `my-app-db`) — used for `heroku pg:backups` commands
- **Heroku Postgres plan** (e.g., Essential-0, Standard-0, Premium-4)
- **PostgreSQL version** on Heroku (e.g., 14, 15, 16, 17)
- **Database size** (suggest: `heroku pg:info -a <app-name>`) — determines migration approach:
  - < 100 GB → pg_dump/pg_restore
  - 100 GB–500 GB → DMS Homogeneous Migration
  - 500 GB+ → Snapshot + DMS CDC
- **Number of tables, indexes, triggers, extensions**
- **Any Heroku-specific features** in use (e.g., pg:credentials, followers, dataclips)

### Step 2: Application Details

Ask the user for ALL of the following. Do not proceed until you have answers:
- **Application framework/language** (e.g., Next.js, Rails, Django, Spring Boot)
- **How the app connects to the database** (e.g., DATABASE_URL env var, ORM config, connection pool)
- **Where the app is hosted** (e.g., Heroku dynos, EC2, ECS, Lambda)
- **EC2 instance ID** (if on EC2) — needed for SSM commands
- **Application config file path** (e.g., `.env.local`, `config/database.yml`)
- **Any connection pooling** in use (e.g., PgBouncer, built-in pool, RDS Proxy)

### Step 3: Target Database Details (Aurora PostgreSQL)

Ask the user for ALL of the following. **Explicitly confirm the AWS region**:
- **AWS Region** — ask: "Which AWS region would you like to use for Aurora?" and confirm their choice
- **Cluster identifier** — a name for the Aurora cluster
- **Database name** — the database to create on the target
- **Aurora PostgreSQL engine version** — recommend matching or exceeding Heroku PG version
- **Instance type preference** — provisioned or Serverless v2
- **Whether an existing Aurora cluster should be used** — or create new
- **Provisioning method** — ask: "How would you like to create the Aurora cluster?"
  1. **CLI/API** — Direct AWS CLI commands (fastest, good for one-off migrations)
  2. **Infrastructure as Code** — Generate a template using one of:
     - **AWS CDK (Python)** — recommended if already using CDK
     - **Terraform** — recommended if already using Terraform
     - **CloudFormation (YAML)** — recommended for standalone templates

  If the user picks IaC, generate the template file(s) in the workspace, explain how to deploy, and offer to deploy it for them via CLI (`cdk deploy`, `terraform apply`, or `aws cloudformation deploy`). Do NOT silently default to CLI — always ask.

### Step 4: Confirm Migration Plan

Present this summary and get explicit user confirmation:
```
Source: Heroku Postgres (<plan>) — <app-name> — PG <version> — <size>
Target: Aurora PostgreSQL <version> — <cluster-id> — <region>
Database: <database-name>
Provisioning: <CLI/API | CDK | Terraform | CloudFormation>
Approach: <pg_dump/pg_restore | DMS | Logical Replication>
Application: <framework> on <hosting> (instance: <id>)
```

Ask: "Does this look correct? Ready to proceed?"

**Only after the user confirms should you begin execution.**

## Automated Execution — Agent Behavior

**CRITICAL: After the user confirms the migration plan, the agent MUST execute each step automatically. Do NOT list steps for the user to run manually. Do NOT say "you can run..." or "next steps are...". EXECUTE the commands yourself.**

### Execution Tools Available

1. **Postgres MCP Server** — for Aurora database operations:
   - `create_cluster` → provision Aurora cluster
   - `connect_to_database` → establish connection
   - `run_query` → execute SQL (schema, data, validation)
   - `get_job_status` → monitor async operations

2. **Shell commands (executeBash)** — for everything else:
   - `heroku pg:backups:capture` / `heroku pg:backups:download` → export from Heroku
   - `aws ssm send-command` → run commands on EC2 (pg_restore, config updates, app restart)
   - `aws rds describe-db-clusters` → get Aurora endpoints
   - `aws secretsmanager get-secret-value` → retrieve passwords
   - `aws elbv2 describe-target-health` → verify ALB health
   - `aws ec2 describe-instances` → find EC2 details
   - `aws s3 cp` → transfer dump files via S3
   - `aws s3 mb` / `aws s3 rb` → create and remove temporary S3 buckets

### Context Detection — Try Power vs Workspace

**Before starting execution, check if shell tools (executeBash) are available.**

- If `executeBash` IS available (workspace context): Execute ALL migration steps automatically as described below. Run heroku CLI, aws CLI, and SSM commands directly. Do NOT list commands for the user to run manually.
- If `executeBash` is NOT available (Try Power / standalone context): Tell the user: "Full automated migration requires running this power from your workspace where I have access to shell commands (heroku CLI, aws CLI, SSM). In this preview, I can only perform Aurora database operations via the MCP server (create cluster, run queries, validate schema). To run the complete automated migration, activate this power from your project workspace." Then offer to demo what you CAN do: create cluster, connect, run schema queries, etc.

### Automated Migration Flow (pg_dump/pg_restore)

**Phase 0: Prerequisites Check**
- Execute: `aws --version` — verify AWS CLI is installed
- Execute: `aws sts get-caller-identity` — verify AWS credentials are configured
- Execute: `which pg_dump && pg_dump --version` — verify pg_dump is installed; check version matches source PG version. If not, look for a matching version (e.g., `/opt/homebrew/opt/postgresql@17/bin/pg_dump` on macOS via Homebrew) or install one.
- If user has a Heroku app name:
  - Execute: `heroku --version` — verify Heroku CLI is installed
  - Execute: `heroku auth:whoami` — verify Heroku is authenticated
- If user only has direct connection credentials: Heroku CLI is not required — skip Heroku checks.
- If any required tool is missing, report which ones and stop. Do not proceed with a partial toolchain.

**Phase 1: Provision Target** (if new cluster needed)

The provisioning method depends on the user's choice from Step 3:

**Option A: CLI/API (default for quick migrations)**
- Execute: `create_cluster` with user-confirmed region and cluster identifier (or use `aws rds create-db-cluster` + `aws rds create-db-instance` via CLI)
- **Always keep the DB instance private** (`PubliclyAccessible: false`, the default) — production databases should never be in public subnets.
- Execute: Poll `get_job_status` every 60s until COMPLETED
- Execute: `aws rds describe-db-clusters` to get the cluster endpoint
- Execute: `connect_to_database` then `run_query("CREATE DATABASE <db-name>;")`

**Option B: Infrastructure as Code**
- Generate the IaC template based on user's choice (CDK/Terraform/CloudFormation) and save to workspace
- The template MUST include:
  - Aurora PostgreSQL cluster (engine version matching source)
  - Serverless v2 or provisioned instance (per user choice)
  - Security group with NO default ingress (ingress added separately — see Phase 1b)
  - Secrets Manager for master password (`manage_master_user_password: true`)
  - DB subnet group using default VPC subnets
  - **Do NOT set `PubliclyAccessible: true`** — the DB stays private. Developer access is handled via SSM port forwarding (see Phase 1b).
- Offer to deploy: `cdk deploy` / `terraform init && terraform apply` / `aws cloudformation deploy --template-file <file> --stack-name <name> --capabilities CAPABILITY_IAM`
- After deployment, retrieve the cluster endpoint and proceed

**Phase 1b: Network Access for pg_restore**

**CRITICAL: NEVER open 0.0.0.0/0 on port 5432. NEVER make production databases publicly accessible.**

After the cluster is provisioned, configure network access for the restore step. Choose the method based on context:

- **If the user has an EC2 instance or existing bastion in the VPC:** use that instance for pg_restore (Path B in Phase 4) — no additional connectivity setup needed beyond SG rules.
- **If the user has no EC2/app (database-only migration from laptop):** ask the user which connectivity method they prefer:

**Method 1: SSM Session Manager Port Forwarding (recommended for production)**

This keeps the database fully private — no public IP, no public subnet exposure. The developer tunnels through SSM to reach the Aurora endpoint.

- Requires an EC2 instance (or Fargate task) in the same VPC with SSM agent running. If none exists, create a small bastion:
  ```bash
  # Launch a minimal bastion (t3.micro, Amazon Linux 2023, SSM-enabled)
  aws ec2 run-instances \
    --image-id resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-arm64 \
    --instance-type t3.micro \
    --iam-instance-profile Name=SSMInstanceProfile \
    --subnet-id <private-subnet-id> \
    --security-group-ids <bastion-sg-id> \
    --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=migration-bastion}]' \
    --region <aws-region>
  ```
  - The bastion SG needs no inbound rules (SSM connects outbound)
  - Aurora SG needs inbound TCP 5432 from the bastion SG:
    ```bash
    aws ec2 authorize-security-group-ingress \
      --group-id <aurora-sg-id> \
      --protocol tcp --port 5432 \
      --source-group <bastion-sg-id> \
      --region <aws-region>
    ```
- Start the port-forwarding session:
  ```bash
  aws ssm start-session \
    --target <bastion-instance-id> \
    --document-name AWS-StartPortForwardingSessionToRemoteHost \
    --parameters '{"host":["<aurora-endpoint>"],"portNumber":["5432"],"localPortNumber":["15432"]}' \
    --region <aws-region>
  ```
- Now pg_restore connects to `localhost:15432` which tunnels to Aurora:
  ```bash
  pg_restore --no-owner --no-acl -h localhost -p 15432 -U postgres -d <database> /tmp/heroku_dump.backup
  ```
- After migration, terminate the bastion if it was created just for this:
  ```bash
  aws ec2 terminate-instances --instance-ids <bastion-instance-id> --region <aws-region>
  ```

**Method 2: Temporarily make DB publicly accessible (quick/dev only)**

⚠️ **Only for non-production, throwaway, or dev/test databases.** Not recommended for production workloads.

- Set `--publicly-accessible` on the DB instance:
  ```bash
  aws rds modify-db-instance \
    --db-instance-identifier <instance-id> \
    --publicly-accessible \
    --apply-immediately \
    --region <aws-region>
  ```
- Auto-detect the developer's public IP and add a scoped ingress rule:
  ```bash
  DEVELOPER_IP=$(curl -s https://checkip.amazonaws.com)
  aws ec2 authorize-security-group-ingress \
    --group-id <aurora-sg-id> \
    --protocol tcp --port 5432 \
    --cidr ${DEVELOPER_IP}/32 \
    --region <aws-region>
  ```
- Tell the user: "I've temporarily made the DB publicly accessible and opened port 5432 to your IP (`<ip>/32`). This will be reverted after migration."
- **After migration, MUST revert:**
  ```bash
  aws rds modify-db-instance \
    --db-instance-identifier <instance-id> \
    --no-publicly-accessible \
    --apply-immediately \
    --region <aws-region>
  aws ec2 revoke-security-group-ingress \
    --group-id <aurora-sg-id> \
    --protocol tcp --port 5432 \
    --cidr ${DEVELOPER_IP}/32 \
    --region <aws-region>
  ```

**For application access (if the user has an app connecting to the DB):**
- Ask the user: "Does your application need to connect to this database? If so, I'll need to open the security group for your app's IP or security group too."
- If app is on EC2/ECS in the same VPC: add ingress from the app's security group
  ```bash
  aws ec2 authorize-security-group-ingress \
    --group-id <aurora-sg-id> \
    --protocol tcp --port 5432 \
    --source-group <app-sg-id> \
    --region <aws-region>
  ```
- If app is external (Heroku dynos, Vercel, etc.): ask for the app's outbound IP range and add a CIDR rule
- Remind the user: "You'll need to ensure your application's IP/security group has access to port 5432 on the Aurora cluster. Let me know your app's network details and I'll configure it."

**Phase 2: Assess Source**
- Execute: `heroku pg:info -a <app-name>` to get database details
- Execute: `heroku pg:psql -a <app-name> -c "SELECT schemaname, relname, n_live_tup FROM pg_stat_user_tables ORDER BY n_live_tup DESC;"` to capture source row counts
- Store source counts for post-migration validation

**Phase 3: Export from Heroku**
- If user has a Heroku app name:
  - Execute: `heroku pg:backups:capture -a <app-name>`
  - Execute: `heroku pg:backups:download -a <app-name> -o /tmp/heroku_dump.backup`
- If user only has direct connection credentials (host/port/user/password):
  - Execute: `pg_dump -Fc --no-owner --no-acl -h <heroku-host> -p <port> -U <user> -d <db> -f /tmp/heroku_dump.backup`
  - **NOTE:** Ensure the local `pg_dump` version matches or exceeds the source PostgreSQL version. If the default `pg_dump` is older, check for a matching version (e.g., `/opt/homebrew/opt/postgresql@17/bin/pg_dump` on macOS) or install one.
- Verify dump file exists and report size

**Phase 4: Transfer Dump and Restore**

Choose the path based on the connectivity method selected in Phase 1b:

**Path A: From developer laptop via SSM port forwarding (recommended)**
- Ensure the SSM port-forwarding session is active (started in Phase 1b Method 1)
- Execute: `aws secretsmanager get-secret-value` to get Aurora password
- Execute: `pg_restore --no-owner --no-acl -h localhost -p 15432 -U postgres -d <database> /tmp/heroku_dump.backup`
  - **NOTE:** Use the matching pg_restore version (same as pg_dump above)
- Skip Phase 5 (already restored)

**Path A2: From developer laptop via temporary public access (dev/test only)**
- Ensure the DB is temporarily publicly accessible and developer IP is in the SG (Phase 1b Method 2)
- Execute: `aws secretsmanager get-secret-value` to get Aurora password
- Execute: `pg_restore --no-owner --no-acl -h <aurora-endpoint> -p 5432 -U postgres -d <database> /tmp/heroku_dump.backup`
  - **NOTE:** Use the matching pg_restore version (same as pg_dump above)
  - If the cluster endpoint DNS hasn't propagated yet (connection timeout), resolve the IP with `dig +short <aurora-endpoint>` and connect to the IP directly as a temporary workaround
- Skip Phase 5 (already restored)

**Path B: Via EC2 (app hosted on EC2 or using EC2 as bastion)**
- Create a temporary S3 bucket for the migration transfer:
  - Execute: `aws s3 mb s3://heroku-migration-<cluster-id>-<timestamp> --region <region>`
  - The bucket name must be globally unique — use cluster identifier + unix timestamp
- Upload dump to S3:
  - Execute: `aws s3 cp /tmp/heroku_dump.backup s3://heroku-migration-<cluster-id>-<timestamp>/heroku_dump.backup`
- Download dump on EC2 via SSM:
  - Execute: `aws ssm send-command` on EC2: `aws s3 cp s3://heroku-migration-<cluster-id>-<timestamp>/heroku_dump.backup /tmp/heroku_dump.backup`
- Install pg client tools on EC2:
  - Execute: `aws ssm send-command` to install: `yum install -y postgresql17`

**Phase 5: Restore to Aurora** (EC2 path only — skip if using Path A above)
- Execute: `aws secretsmanager get-secret-value` to get Aurora password
- Execute: `aws ssm send-command` on EC2:
  ```
  export PGPASSWORD=<password>
  pg_restore --no-owner --no-acl -h <aurora-endpoint> -U postgres -d <database> /tmp/heroku_dump.backup
  ```
- Monitor via `aws ssm get-command-invocation`

**Phase 6: Post-Restore**
- Execute: Connect to Aurora via MCP, run `ANALYZE VERBOSE;`
- Execute: Create triggers via SSM + psql if needed (MCP can't handle CREATE FUNCTION)
- Execute: Validate row counts on target match source from Phase 2

**Phase 7: Application Cutover** ⚠️ ASK USER CONFIRMATION FIRST
- Say: "Migration is complete and validated. Ready to switch the application to Aurora? This will update the live config and restart the app."
- Only after user confirms:
  - Execute: `aws ssm send-command` to write new config file with Aurora connection vars
  - Execute: `aws ssm send-command` to restart application (e.g., `killall -9 node && pm2 start ...`)

**Phase 8: Validation & Cleanup**
- Execute: `aws elbv2 describe-target-health` to verify ALB targets (if applicable)
- Execute: `aws ssm send-command` to curl health endpoint
- Execute: Connect to Aurora via MCP, run validation queries
- Clean up temporary S3 bucket:
  - Execute: `aws s3 rm s3://heroku-migration-<cluster-id>-<timestamp> --recursive`
  - Execute: `aws s3 rb s3://heroku-migration-<cluster-id>-<timestamp>`
- Clean up dump files:
  - Execute: `rm -f /tmp/heroku_dump.backup` (local)
  - Execute: `aws ssm send-command` on EC2: `rm -f /tmp/heroku_dump.backup`
- Clean up migration connectivity:
  - **If SSM port forwarding was used (Method 1):** close the SSM session and terminate the bastion instance if it was created just for migration:
    ```bash
    aws ec2 terminate-instances --instance-ids <bastion-instance-id> --region <aws-region>
    ```
    Also clean up the bastion security group and the Aurora SG ingress rule from it:
    ```bash
    # Remove Aurora SG ingress rule that allowed bastion access
    aws ec2 revoke-security-group-ingress \
      --group-id <aurora-sg-id> \
      --protocol tcp --port 5432 \
      --source-group <bastion-sg-id> \
      --region <aws-region>
    # Wait for bastion to fully terminate, then delete its SG
    aws ec2 wait instance-terminated --instance-ids <bastion-instance-id> --region <aws-region>
    aws ec2 delete-security-group --group-id <bastion-sg-id> --region <aws-region>
    ```
    If IAM role and instance profile were created just for migration, clean those up too:
    ```bash
    aws iam remove-role-from-instance-profile --instance-profile-name SSMInstanceProfile --role-name SSMInstanceRole
    aws iam delete-instance-profile --instance-profile-name SSMInstanceProfile
    aws iam detach-role-policy --role-name SSMInstanceRole --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
    aws iam delete-role --role-name SSMInstanceRole
    ```
  - **If temporary public access was used (Method 2):** revert public accessibility and remove the developer IP rule:
    ```bash
    aws rds modify-db-instance --db-instance-identifier <instance-id> --no-publicly-accessible --apply-immediately --region <aws-region>
    aws ec2 revoke-security-group-ingress --group-id <aurora-sg-id> --protocol tcp --port 5432 --cidr <developer-ip>/32 --region <aws-region>
    ```
- Remind user about application access: "If your application needs ongoing access to this database, make sure its IP or security group is allowed on port 5432."
- Report migration summary to user

### Confirmation Points (ONLY pause here)

- After Step 4 (migration plan) — before any execution begins
- Before Phase 7 (cutover) — this switches live traffic
- If any step fails — report error and ask how to proceed

**All other steps execute automatically without waiting.**

## Available Steering Files

- **setup-and-schema** — Provisioning Aurora cluster, creating database, schema init, app configuration
- **workflows** — Day-to-day database operations, troubleshooting
- **aurora-pg-best-practices** — Schema design, indexing, query optimization, monitoring
- **MigrationSteering** — Migration strategy reference: approach selection, flow templates, validation
- **migration-runbook-README** — AWS MAP Framework overview, connectivity prerequisites
- **01-assess-phase** through **04-modernize-phase** — Detailed runbook phases

## Try It

1. Ensure AWS credentials and Heroku CLI are configured
2. The MCP server starts automatically via `uvx`
3. Say: "I want to migrate my Heroku Postgres database to Aurora PostgreSQL"
4. The agent asks for your source, app, and target details (4 steps)
5. After you confirm the plan, the agent executes the entire migration automatically
6. You only need to confirm once more before the live cutover step

## MCP Server Limitations

- Injection filter blocks `CREATE FUNCTION` with dollar-quote delimiters — use SSM + psql
- Injection filter blocks `DROP TABLE/DATABASE/SCHEMA` — use SSM + psql
- Multi-statement queries may be flagged — use single statements per call
- Poll `get_job_status` every 60–90 seconds (not faster)

## Troubleshooting

### MCP Server Won't Start
- Run `uvx --version` to verify installation
- Run `aws sts get-caller-identity` to verify AWS credentials

### SSM Command Fails
- Run `aws ssm describe-instance-information` to verify EC2 is SSM-managed
- Check EC2 instance role has `AmazonSSMManagedInstanceCore` policy

### pg_restore Fails
- Check PostgreSQL version compatibility between source and target
- Verify postgresql client tools installed on EC2: `which pg_restore`
- Check Aurora SG allows inbound 5432 from EC2 SG

## License and Support

This power integrates with [awslabs.postgres-mcp-server](https://github.com/awslabs/mcp/tree/main/src/postgres-mcp-server), licensed under the [Apache-2.0 License](https://github.com/awslabs/mcp/blob/main/LICENSE).

For issues, questions, or contributions, visit the [GitHub repository](https://github.com/awslabs/mcp/tree/main/src/postgres-mcp-server).

This power does not collect any client-side telemetry.
