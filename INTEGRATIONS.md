# Connect your schema to CI

Start with the two passing examples in the [quickstart](README.md). Replace a snapshot and review its masking rules in separate commits so reviewers can see exactly what changed.

## Supabase

Apply the proposed migrations to a disposable local Supabase database. Export only application tables from the public schema. Use the [schema export query](https://pgveil.com/en/tools/schema-export-query) with PostgreSQL selected, or copy complete CREATE TABLE definitions into `postgres/schema.sql`. Exclude managed auth and storage schemas. Run `npm run postgres`. Add a synthetic phone column to confirm exit 10.

## Neon

Use a schema-only development branch or an empty database with your migrations applied. Avoid copying production rows for a schema check. From a shell with a protected libpq connection configured, inspect the DDL locally.

```sh
pg_dump --schema-only --no-owner --no-privileges --schema=public > proposed.sql
```

Review the dump locally. Extract only the application CREATE TABLE statements into `postgres/schema.sql`. Remove sensitive defaults and comments. Run `npm run postgres` and review new columns with the schema owner.

## Azure SQL and SQL Server

In SSMS, script the target table as CREATE in a new query window. Keep schema qualifiers such as `[dbo].[Customers]`. Save the DDL as UTF-8 in `mssql/schema.sql`. Run `npm run mssql`. Compare the table name with `dbo.Customers` in the YAML. A schema diff does not connect to Azure SQL or change a row.

## GitHub Actions and Azure DevOps

On GitHub, fork this repo, enable Actions and open a PR replacing either schema.sql with its sibling drift.sql. Inspect the matching matrix job for exit 10. Keep the workflow token read-only.

In Azure Pipelines, create a pipeline from [azure-pipelines.yml](azure-pipelines.yml). For Azure Repos, configure the pipeline as a required build validation policy on main. In a test branch, replace mssql/schema.sql with mssql/drift.sql and inspect the policy coverage step. Restore the fixture to get a green build.

## Local MCP

Merge this entry into your client’s MCP configuration and restart the client.

```json
{"mcpServers":{"pgveil":{"command":"npx","args":["-y","@pgveil/mcp@1.1.0"]}}}
```

Ask the client to run `pgveil_check_schema_drift` on the contents of postgres/drift.sql and postgres/masking.yaml and explain the uncovered column without editing files. Expect phone. Review what your AI client sends to its model provider before using private schemas. Keep CI as the independent check.
