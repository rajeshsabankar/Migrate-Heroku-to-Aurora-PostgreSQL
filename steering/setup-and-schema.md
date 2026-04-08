# Setup & Schema Guide

## Important: Infrastructure Context

- **Application region**: Confirm with user during intake — never assume a default region
- Application may run on EC2 behind an ALB, or other hosting — confirm during intake
- Access the app via the appropriate endpoint (ALB DNS, load balancer, etc.)
- EC2 connects to Aurora PostgreSQL via private networking within the VPC
- Never expose Aurora publicly unless required for local-machine migration — use security groups for scoped access only

## Provisioning Method Choice

Before creating the Aurora cluster, ask the user which provisioning method they prefer:

1. **CLI/API** — Direct `aws rds create-db-cluster` commands. Fast, good for one-off migrations.
2. **Infrastructure as Code** — Generate a deployable template:
   - **AWS CDK (Python)** — generates `cdk_aurora_stack.py`
   - **Terraform** — generates `aurora.tf`
   - **CloudFormation** — generates `aurora-stack.yaml`

The IaC template must include:
- Aurora PostgreSQL cluster with Serverless v2 or provisioned instance
- Security group with NO default 0.0.0.0/0 ingress
- Secrets Manager managed master password
- DB subnet group

After generating the template, offer to deploy it for the user.

## Network Access — Security Group Rules

**CRITICAL: NEVER use 0.0.0.0/0 for port 5432. NEVER make production databases publicly accessible.**

Production databases should stay in private subnets with `PubliclyAccessible: false`. For the migration restore step, choose one of these methods:

### Method 1: SSM Session Manager Port Forwarding (recommended)

Keeps the database fully private. The developer tunnels through a bastion in the VPC:
```bash
# Bastion SG needs no inbound rules (SSM connects outbound)
# Aurora SG needs inbound TCP 5432 from bastion SG only:
aws ec2 authorize-security-group-ingress \
  --group-id <aurora-sg-id> \
  --protocol tcp --port 5432 \
  --source-group <bastion-sg-id> \
  --region <aws-region>

# Start port-forwarding session
aws ssm start-session \
  --target <bastion-instance-id> \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters '{"host":["<aurora-endpoint>"],"portNumber":["5432"],"localPortNumber":["15432"]}' \
  --region <aws-region>

# pg_restore connects to localhost:15432
pg_restore --no-owner --no-acl -h localhost -p 15432 -U postgres -d <database> /tmp/dump.backup
```

After migration, terminate the bastion if it was created just for this.

### Method 2: Temporarily public (dev/test only)

⚠️ Only for non-production, throwaway databases.
```bash
# Detect developer IP
DEVELOPER_IP=$(curl -s https://checkip.amazonaws.com)

# Add scoped ingress rule
aws ec2 authorize-security-group-ingress \
  --group-id <aurora-sg-id> \
  --protocol tcp --port 5432 \
  --cidr ${DEVELOPER_IP}/32 \
  --region <aws-region>
```

Revert both public accessibility and the ingress rule immediately after migration.

### For application access

Ask the user if their application needs DB access, then:
- **App in same VPC (EC2/ECS):** Add ingress from the app's security group
  ```bash
  aws ec2 authorize-security-group-ingress \
    --group-id <aurora-sg-id> \
    --protocol tcp --port 5432 \
    --source-group <app-sg-id> \
    --region <aws-region>
  ```
- **App external (Heroku, Vercel, etc.):** Ask for the app's outbound IP range and add a CIDR rule
- Remind the user: "Your application needs port 5432 open to the Aurora cluster. Let me know your app's network details."

## EC2-to-Aurora Connectivity Prerequisites

Before running schema setup, restore, or migration commands from EC2:

1. **Security Group**: Add inbound rule on Aurora's SG allowing TCP 5432 from EC2's SG
   ```bash
   aws ec2 authorize-security-group-ingress \
     --group-id <aurora-sg-id> \
     --protocol tcp --port 5432 \
     --source-group <ec2-sg-id> \
     --region <aws-region>
   ```

2. **IAM Policy**: Attach `SecretsManagerReadWrite` to the EC2 instance role so it can retrieve the Aurora master password
   ```bash
   aws iam attach-role-policy \
     --role-name <ec2-instance-role-name> \
     --policy-arn arn:aws:iam::aws:policy/SecretsManagerReadWrite
   ```

3. **PostgreSQL Client**: Install on EC2
   ```bash
   yum install -y postgresql17
   ```

4. **Connect Pattern**:
   ```bash
   export PGPASSWORD=$(aws secretsmanager get-secret-value \
     --secret-id "<rds-secret-id>" --region <aws-region> \
     --query SecretString --output text | python3 -c "import sys,json; print(json.load(sys.stdin)['password'])")
   psql "host=<aurora-endpoint> port=5432 dbname=<db> user=postgres sslmode=require"
   ```

## MCP Server Known Limitations

- The postgres MCP server injection filter blocks `CREATE FUNCTION` with `$$` or single-quote body delimiters
- For trigger functions and stored procedures, use `scripts/003_create_triggers.sql` via psql manually
- Multi-statement queries separated by `;` may also be flagged — use single statements per MCP call
- When polling `get_job_status` for cluster creation, check every 60–90 seconds (not faster)

## Step 1: Create Aurora PostgreSQL Cluster

### Option A: CLI/API

Use the Aurora PostgreSQL power to create a cluster:

```
create_cluster:
  region: "<aws-region>"
  cluster_identifier: "<cluster-identifier>"
  database: "postgres"
```

Or via AWS CLI:
```bash
aws rds create-db-cluster \
  --db-cluster-identifier <cluster-identifier> \
  --engine aurora-postgresql \
  --engine-version <version> \
  --master-username postgres \
  --manage-master-user-password \
  --serverless-v2-scaling-configuration MinCapacity=0.5,MaxCapacity=4 \
  --region <aws-region>

aws rds create-db-instance \
  --db-instance-identifier <cluster-identifier>-instance-1 \
  --db-cluster-identifier <cluster-identifier> \
  --db-instance-class db.serverless \
  --engine aurora-postgresql \
  --region <aws-region>
```

> **PubliclyAccessible:** Production databases should stay private (`PubliclyAccessible: false`, the default). For the migration restore step, use SSM Session Manager port forwarding to tunnel from your laptop to Aurora through a bastion in the VPC. Only use `--publicly-accessible` for throwaway dev/test databases — and revert it immediately after migration.

Monitor with `get_job_status` every 60–90 seconds until COMPLETED (takes 5–10 minutes).

### Option B: Infrastructure as Code

Generate one of the following templates based on user preference. **Do NOT set `PubliclyAccessible: true`** — the DB stays private. Developer access for migration is handled via SSM port forwarding.

**CDK (Python):**
```python
from aws_cdk import (
    Stack, RemovalPolicy,
    aws_rds as rds,
    aws_ec2 as ec2,
)
from constructs import Construct

class AuroraStack(Stack):
    def __init__(self, scope: Construct, id: str, **kwargs):
        super().__init__(scope, id, **kwargs)

        vpc = ec2.Vpc.from_lookup(self, "Vpc", is_default=True)

        cluster = rds.DatabaseCluster(self, "AuroraCluster",
            engine=rds.DatabaseClusterEngine.aurora_postgres(
                version=rds.AuroraPostgresEngineVersion.VER_17_6  # match source
            ),
            cluster_identifier="<cluster-identifier>",
            default_database_name="postgres",
            credentials=rds.Credentials.from_generated_secret("postgres"),
            serverless_v2_min_capacity=0.5,
            serverless_v2_max_capacity=4,
            vpc=vpc,
            writer=rds.ClusterInstance.serverless_v2("writer"),
            removal_policy=RemovalPolicy.DESTROY,
        )
```

**Terraform:**
```hcl
resource "aws_rds_cluster" "aurora" {
  cluster_identifier      = "<cluster-identifier>"
  engine                  = "aurora-postgresql"
  engine_version          = "<version>"
  master_username         = "postgres"
  manage_master_user_password = true
  database_name           = "postgres"
  serverlessv2_scaling_configuration {
    min_capacity = 0.5
    max_capacity = 4
  }
}

resource "aws_rds_cluster_instance" "writer" {
  identifier         = "<cluster-identifier>-instance-1"
  cluster_identifier = aws_rds_cluster.aurora.id
  instance_class     = "db.serverless"
  engine             = aws_rds_cluster.aurora.engine
  engine_version     = aws_rds_cluster.aurora.engine_version
}
```

**CloudFormation (YAML):**
```yaml
AWSTemplateFormatVersion: '2010-09-09'
Resources:
  AuroraCluster:
    Type: AWS::RDS::DBCluster
    Properties:
      DBClusterIdentifier: <cluster-identifier>
      Engine: aurora-postgresql
      EngineVersion: '<version>'
      MasterUsername: postgres
      ManageMasterUserPassword: true
      DatabaseName: postgres
      ServerlessV2ScalingConfiguration:
        MinCapacity: 0.5
        MaxCapacity: 4

  AuroraInstance:
    Type: AWS::RDS::DBInstance
    Properties:
      DBInstanceIdentifier: <cluster-identifier>-instance-1
      DBClusterIdentifier: !Ref AuroraCluster
      DBInstanceClass: db.serverless
      Engine: aurora-postgresql
```

Save the template to the workspace, then deploy:
- CDK: `cdk deploy`
- Terraform: `terraform init && terraform apply`
- CloudFormation: `aws cloudformation deploy --template-file aurora-stack.yaml --stack-name <stack-name>`

## Step 2: Connect to the Cluster

```
connect_to_database:
  region: "<aws-region>"
  database_type: "APG"
  connection_method: "rdsapi"
  cluster_identifier: "<cluster-identifier>"
  db_endpoint: "" (not needed for rdsapi)
  port: 5432
  database: "postgres"
```

## Step 3: Create Application Database

```sql
CREATE DATABASE <database-name>;
```

Then reconnect targeting the new database:

```
connect_to_database:
  database: "<database-name>"
```

## Step 4: Create Schema

Run the following SQL to create all tables, enums, indexes, and triggers:

```sql
-- Enum types
CREATE TYPE user_role AS ENUM ('customer', 'admin');
CREATE TYPE request_status AS ENUM ('pending', 'under_review', 'planned', 'implemented', 'rejected');
CREATE TYPE impact_level AS ENUM ('low', 'medium', 'high', 'critical');

-- Users
CREATE TABLE IF NOT EXISTS users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  name VARCHAR(255),
  company VARCHAR(255),
  role user_role DEFAULT 'customer',
  is_verified BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Sessions
CREATE TABLE IF NOT EXISTS sessions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  token_hash VARCHAR(255) NOT NULL UNIQUE,
  expires_at TIMESTAMP NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- AWS Services
CREATE TABLE IF NOT EXISTS aws_services (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL UNIQUE,
  slug VARCHAR(255) NOT NULL UNIQUE,
  service_code VARCHAR(50) NOT NULL UNIQUE,
  category VARCHAR(100),
  description TEXT,
  icon_url VARCHAR(500),
  documentation_url VARCHAR(500),
  average_rating DECIMAL(3, 2) DEFAULT 0,
  total_ratings INTEGER DEFAULT 0,
  total_feature_requests INTEGER DEFAULT 0,
  status VARCHAR(50) DEFAULT 'active',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Service Ratings
CREATE TABLE IF NOT EXISTS service_ratings (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  service_id UUID NOT NULL REFERENCES aws_services(id) ON DELETE CASCADE,
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  rating INTEGER NOT NULL CHECK (rating >= 1 AND rating <= 5),
  review_title VARCHAR(255),
  review_text TEXT,
  pros TEXT,
  cons TEXT,
  use_case TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(service_id, user_id)
);

-- Feature Requests
CREATE TABLE IF NOT EXISTS feature_requests (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  service_id UUID NOT NULL REFERENCES aws_services(id) ON DELETE CASCADE,
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  title VARCHAR(255) NOT NULL,
  description TEXT NOT NULL,
  business_impact TEXT,
  dollar_impact DECIMAL(15, 2),
  impact_level impact_level DEFAULT 'medium',
  status request_status DEFAULT 'pending',
  upvotes INTEGER DEFAULT 0,
  admin_notes TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Feature Upvotes
CREATE TABLE IF NOT EXISTS feature_upvotes (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  feature_request_id UUID NOT NULL REFERENCES feature_requests(id) ON DELETE CASCADE,
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(feature_request_id, user_id)
);

-- Missing Features
CREATE TABLE IF NOT EXISTS missing_features (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  service_id UUID NOT NULL REFERENCES aws_services(id) ON DELETE CASCADE,
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  feature_name VARCHAR(255) NOT NULL,
  description TEXT NOT NULL,
  workaround TEXT,
  dollar_impact DECIMAL(15, 2),
  impact_description TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Then create indexes:

```sql
CREATE INDEX IF NOT EXISTS idx_users_email ON users(email);
CREATE INDEX IF NOT EXISTS idx_sessions_user_id ON sessions(user_id);
CREATE INDEX IF NOT EXISTS idx_sessions_token_hash ON sessions(token_hash);
CREATE INDEX IF NOT EXISTS idx_aws_services_slug ON aws_services(slug);
CREATE INDEX IF NOT EXISTS idx_aws_services_code ON aws_services(service_code);
CREATE INDEX IF NOT EXISTS idx_aws_services_category ON aws_services(category);
CREATE INDEX IF NOT EXISTS idx_service_ratings_service ON service_ratings(service_id);
CREATE INDEX IF NOT EXISTS idx_service_ratings_user ON service_ratings(user_id);
CREATE INDEX IF NOT EXISTS idx_feature_requests_service ON feature_requests(service_id);
CREATE INDEX IF NOT EXISTS idx_feature_requests_user ON feature_requests(user_id);
CREATE INDEX IF NOT EXISTS idx_feature_requests_status ON feature_requests(status);
CREATE INDEX IF NOT EXISTS idx_feature_upvotes_request ON feature_upvotes(feature_request_id);
CREATE INDEX IF NOT EXISTS idx_missing_features_service ON missing_features(service_id);
```

Then create the updated_at trigger:

```sql
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = CURRENT_TIMESTAMP;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER users_updated_at BEFORE UPDATE ON users
FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER aws_services_updated_at BEFORE UPDATE ON aws_services
FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER service_ratings_updated_at BEFORE UPDATE ON service_ratings
FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER feature_requests_updated_at BEFORE UPDATE ON feature_requests
FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER missing_features_updated_at BEFORE UPDATE ON missing_features
FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

## Step 5: Seed AWS Services

```sql
INSERT INTO aws_services (name, slug, service_code, category, description, documentation_url) VALUES
('Amazon EC2', 'ec2', 'EC2', 'Compute', 'Secure and resizable compute capacity for virtually any workload', 'https://docs.aws.amazon.com/ec2/'),
('Amazon S3', 's3', 'S3', 'Storage', 'Object storage built to retrieve any amount of data from anywhere', 'https://docs.aws.amazon.com/s3/'),
('Amazon RDS', 'rds', 'RDS', 'Database', 'Managed relational database service for MySQL, PostgreSQL, and more', 'https://docs.aws.amazon.com/rds/'),
('AWS Lambda', 'lambda', 'LAMBDA', 'Compute', 'Run code without thinking about servers or clusters', 'https://docs.aws.amazon.com/lambda/'),
('Amazon DynamoDB', 'dynamodb', 'DYNAMODB', 'Database', 'Fast and flexible NoSQL database service', 'https://docs.aws.amazon.com/dynamodb/'),
('Amazon CloudFront', 'cloudfront', 'CLOUDFRONT', 'Networking', 'Fast content delivery network (CDN) service', 'https://docs.aws.amazon.com/cloudfront/'),
('Amazon VPC', 'vpc', 'VPC', 'Networking', 'Isolated cloud resources in a virtual network', 'https://docs.aws.amazon.com/vpc/'),
('AWS IAM', 'iam', 'IAM', 'Security', 'Securely manage access to AWS services and resources', 'https://docs.aws.amazon.com/iam/'),
('Amazon ECS', 'ecs', 'ECS', 'Containers', 'Highly secure, reliable, and scalable way to run containers', 'https://docs.aws.amazon.com/ecs/'),
('Amazon EKS', 'eks', 'EKS', 'Containers', 'Managed Kubernetes service', 'https://docs.aws.amazon.com/eks/'),
('Amazon SQS', 'sqs', 'SQS', 'Application Integration', 'Fully managed message queuing service', 'https://docs.aws.amazon.com/sqs/'),
('Amazon SNS', 'sns', 'SNS', 'Application Integration', 'Pub/sub messaging and mobile notifications', 'https://docs.aws.amazon.com/sns/'),
('AWS CloudFormation', 'cloudformation', 'CFN', 'Management', 'Model and provision all your cloud infrastructure resources', 'https://docs.aws.amazon.com/cloudformation/'),
('Amazon CloudWatch', 'cloudwatch', 'CW', 'Management', 'Observability of your AWS resources and applications', 'https://docs.aws.amazon.com/cloudwatch/'),
('Amazon Aurora', 'aurora', 'AURORA', 'Database', 'MySQL and PostgreSQL-compatible relational database', 'https://docs.aws.amazon.com/aurora/'),
('AWS Step Functions', 'step-functions', 'SFN', 'Application Integration', 'Visual workflow service for distributed applications', 'https://docs.aws.amazon.com/step-functions/'),
('Amazon API Gateway', 'api-gateway', 'APIGW', 'Networking', 'Create, publish, maintain, monitor, and secure APIs', 'https://docs.aws.amazon.com/apigateway/'),
('AWS Fargate', 'fargate', 'FARGATE', 'Containers', 'Serverless compute for containers', 'https://docs.aws.amazon.com/fargate/'),
('Amazon Kinesis', 'kinesis', 'KINESIS', 'Analytics', 'Real-time data streaming service', 'https://docs.aws.amazon.com/kinesis/'),
('Amazon Redshift', 'redshift', 'REDSHIFT', 'Analytics', 'Fast, simple, cost-effective data warehousing', 'https://docs.aws.amazon.com/redshift/')
ON CONFLICT (service_code) DO NOTHING;
```

## Step 6: Seed Demo Users

```sql
INSERT INTO users (email, password_hash, name, company, role, is_verified) VALUES
('admin@example.com', '$2b$10$dummyhash1', 'Admin User', 'AWS', 'admin', TRUE),
('customer@example.com', '$2b$10$dummyhash2', 'Demo Customer', 'Acme Corp', 'customer', TRUE)
ON CONFLICT (email) DO NOTHING;
```

## Step 7: Create Triggers (Manual — MCP limitation)

The MCP server cannot create trigger functions. Run this via psql:

```bash
psql -h <aurora-endpoint> -U postgres -d <database-name> -f scripts/003_create_triggers.sql
```

See `scripts/003_create_triggers.sql` for the full DDL. Safe to re-run (uses DROP IF EXISTS + CREATE).

## Step 8: Configure Next.js

Set `.env.local` in the project root:

```
PGHOST=<aurora-cluster-endpoint>
PGPORT=5432
PGDATABASE=<database-name>
PGUSER=postgres
PGPASSWORD=<master-password>
PGSSLMODE=require
```

The app runs on EC2 behind the ALB. Deploy via CDK (`cdk/`) and access via the ALB DNS name.
Demo login: `admin@example.com` / `demo` or `customer@example.com` / `demo`.
