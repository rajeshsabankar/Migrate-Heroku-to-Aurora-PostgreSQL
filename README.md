# Heroku to Aurora PostgreSQL Migration — Kiro Power

Migrate PostgreSQL databases from Heroku Postgres to Amazon Aurora PostgreSQL. Includes automated provisioning (CLI or IaC), secure connectivity via SSM port forwarding, data migration via pg_dump/pg_restore, and post-migration validation.

## Quick Start

1. Install the power in Kiro
2. Ensure AWS CLI credentials are configured (`aws sts get-caller-identity`)
3. Say: "I want to migrate my Heroku Postgres database to Aurora PostgreSQL"
4. The agent walks you through source details, target setup, and provisioning method
5. After you confirm the plan, it executes the migration automatically

## Prerequisites

- AWS CLI v2 with valid credentials
- PostgreSQL client tools (`pg_dump`, `pg_restore`) matching your source PG version
- Heroku CLI (optional — only needed if using `heroku pg:backups`)
- AWS SSM Session Manager plugin (for secure port forwarding — installed automatically if missing)

## Structure

```
├── POWER.md              # Power manifest and onboarding flow
├── README.md             # This file
├── mcp.json              # MCP server config (awslabs.postgres-mcp-server)
└── steering/
    ├── setup-and-schema.md           # Cluster provisioning, IaC templates, network access
    ├── MigrationSteering.md          # Migration strategy, approach selection, connectivity
    ├── migration-runbook-README.md   # AWS MAP Framework overview, prerequisites
    ├── migration-options-report.md   # Detailed comparison of 4 migration approaches
    ├── workflows.md                  # Day-to-day database operations
    ├── aurora-pg-best-practices.md   # Schema, indexing, query optimization
    └── 01-assess-phase.md through 04-modernize-phase.md
```

## Provisioning Options

The power asks how you want to create the Aurora cluster:
- **CLI/API** — direct `aws rds` commands
- **CDK (Python)** / **Terraform** / **CloudFormation** — generates a deployable template

## Security

- Production databases stay private (`PubliclyAccessible: false`)
- SSM Session Manager port forwarding recommended for local-machine migrations
- Never opens `0.0.0.0/0` — scopes ingress to specific IPs or security groups
- Cleans up all migration-only resources (bastion, IAM roles, SG rules) after migration

## License

This power integrates with [awslabs.postgres-mcp-server](https://github.com/awslabs/mcp/tree/main/src/postgres-mcp-server) (Apache-2.0 license). This power does not collect any client-side telemetry.
