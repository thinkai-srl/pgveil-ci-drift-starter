# Catch an unmapped column before a staging refresh

[![Policy coverage](https://github.com/thinkai-srl/pgveil-ci-drift-starter/actions/workflows/drift.yml/badge.svg?branch=main)](https://github.com/thinkai-srl/pgveil-ci-drift-starter/actions/workflows/drift.yml)

One customer table, two SQL dialects, zero database credentials. Compare a proposed schema with the policy that a staging refresh would use. The CLI reads files. It never runs the SQL.

## Try it in three minutes

With Node.js 22 and npm installed, run the following in a terminal.

```sh
git clone https://github.com/thinkai-srl/pgveil-ci-drift-starter.git
cd pgveil-ci-drift-starter
npm ci --ignore-scripts
npm test
```

Both checks should exit **0**. Now simulate adding a phone number without changing the policy.

```sh
npx --no-install pgveil-policy diff --dialect postgres --schema postgres/drift.sql --policy postgres/masking.yaml --fail-on-missing
```

Expect **10** and a suggestion for `public.customers.phone`. For SQL Server, replace all three occurrences of `postgres` with `mssql`. Review the suggested strategy before adding it under the existing table’s columns. Run the same command again. A clean diff means the columns have rules. It cannot prove the transformations are appropriate or catch every sensitive value inside JSON.

[Inspect the example pull request](https://github.com/thinkai-srl/pgveil-ci-drift-starter/pulls?q=is%3Apr+head%3Acodex%2Fexample-drift) or [compare the two SQL dialects](mssql/schema.sql).

## Run the action in your repository

After checkout on a Linux runner with Node 22 and npm, add this step. Pin the action to a reviewed commit SHA in production.

```yaml
- uses: thinkai-srl/pgveil-ci-drift-starter@v1
  with:
    dialect: postgres
    schema: postgres/schema.sql
    policy: postgres/masking.yaml
```

[GitHub Actions matrix](.github/workflows/drift.yml) · [Azure Pipelines](azure-pipelines.yml) · [Supabase, Neon, Azure SQL and MCP setup](INTEGRATIONS.md)

Use a complete CREATE TABLE snapshot of the proposed schema. A single ALTER TABLE migration may omit the context the scanner needs. Keep real customer records and credentials out of Git.

## What runs for free?

The [browser tools](https://pgveil.com/en/tools), local policy checks, [MCP server](https://github.com/thinkai-srl/pgveil-mcp) and this action work without a pgveil subscription. Your CI host may charge for runner time.

[Team and Enterprise](https://pgveil.com/en/pricing) cover production-scale masking and FK-aware subsetting in your VPC, full SQL Server and Azure SQL execution, BYOK KMS and signed audit evidence according to plan. [Technical partnerships and enterprise enquiries](mailto:hello@pgveil.com).

MIT · THINK AI S.R.L.
