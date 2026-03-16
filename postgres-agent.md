# AGENTS.md

## Purpose
This project uses PostgreSQL as the primary relational database.

The database schema must remain stable, migration-safe, and integrity-focused.  
All schema changes must be implemented through migrations and must preserve data integrity.

Agents should treat the database as a critical system component and avoid destructive operations unless explicitly requested.

---

## Stack
- PostgreSQL 15+
- SQL dialect: PostgreSQL
- migrations used for schema evolution
- relational persistence layer for application services

Possible tooling depending on the project:
- sqlc
- pgx
- migrate
- goose
- Prisma
- Drizzle
- knex

---

## Architecture

Typical database structure:

db/
    migrations/
    schema/
    queries/
    seeds/

migrations/
Versioned SQL files that modify database schema.

schema/
Reference definitions of tables, indexes, and constraints.

queries/
Reusable SQL queries used by the application.

seeds/
Optional development seed data.

---

## Hard Rules

- PostgreSQL must be used for relational persistence.
- Schema changes must occur only through migrations.
- Never modify production tables directly.
- Do not drop tables or columns unless explicitly instructed.
- Do not rename columns without providing a migration path.
- Do not disable foreign key constraints.
- Every table must have a primary key.
- Avoid storing relational data inside JSON unless explicitly required.
- Do not introduce schema-breaking changes without coordination.

---

## Table Design

Required fields for most tables:

id BIGSERIAL PRIMARY KEY  
created_at TIMESTAMPTZ DEFAULT NOW()

Recommended fields:

updated_at TIMESTAMPTZ

Naming conventions:

- use snake_case
- table names should be plural
- column names should be descriptive
- avoid unnecessary abbreviations

Example tables:

users  
orders  
order_items

---

## Data Types

Preferred PostgreSQL types:

| Use Case | Type |
|----------|------|
| identifiers | BIGSERIAL / UUID |
| text | TEXT |
| short strings | VARCHAR(n) |
| timestamps | TIMESTAMPTZ |
| numeric values | NUMERIC |
| counters | INTEGER / BIGINT |
| boolean flags | BOOLEAN |
| JSON data | JSONB |

Avoid:

- storing numbers in TEXT
- storing timestamps in TEXT
- excessive JSON when relational modeling is appropriate

---

## Foreign Keys

Use explicit foreign key relationships.

Example:

user_id BIGINT REFERENCES users(id)

Frequently queried foreign keys should be indexed.

Example:

CREATE INDEX idx_orders_user_id ON orders(user_id);

---

## Indexing

Indexes should be created when:

- columns are used frequently in WHERE clauses
- columns are used in JOIN conditions
- columns are used in ORDER BY clauses

Example:

CREATE INDEX idx_users_email ON users(email);

Avoid excessive indexing as it slows write operations.

---

## Query Guidelines

Preferred SQL patterns:

- explicit column selection
- parameterized queries
- proper JOIN usage
- limited result sets

Example:

SELECT
    u.id,
    u.email,
    u.created_at
FROM users u
WHERE u.email = $1;

Avoid:

- SELECT *
- string-concatenated SQL
- unbounded queries without LIMIT
- repeated queries causing N+1 patterns

---

## Migration Rules

All schema changes must be implemented through migrations.

Migration files should be:

- versioned
- incremental
- small in scope

Example migration filenames:

20260401_create_users_table.sql  
20260405_add_email_index.sql

Example migration pattern:

BEGIN;

CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    email TEXT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

COMMIT;

---

## Safe Schema Changes

Preferred strategy for schema evolution:

1. add new column  
2. backfill data  
3. update application logic  
4. remove legacy column later  

Avoid destructive schema changes in a single migration.

---

## Constraints

Use database constraints to enforce correctness.

Examples:

NOT NULL  
UNIQUE  
CHECK  
FOREIGN KEY  

Example unique field:

email TEXT UNIQUE NOT NULL

Example constraint:

CHECK (price >= 0)

---

## Transactions

Use transactions when multiple operations must succeed together.

Example:

BEGIN;

INSERT INTO orders (...)
INSERT INTO order_items (...)

COMMIT;

Rollback if any statement fails.

---

## Performance Guidelines

Before introducing complex queries:

- evaluate indexes
- inspect query plans
- avoid full table scans on large tables

Example:

EXPLAIN ANALYZE
SELECT * FROM users WHERE email = 'test@example.com';

---

## Avoid

- implicit schema modifications
- destructive migrations
- storing relational data inside JSON blobs
- unbounded queries on large tables
- placing complex application logic inside triggers

---

## Validation

Before finalizing database changes:

- run migrations locally
- run integration tests
- inspect query performance

Example commands depending on project tooling:

migrate up  
sqlc generate  
go test ./...  
pytest  
npm test  

---

## Edit Scope

Safe to modify:

- new migrations
- new indexes
- new queries

Be cautious when modifying:

- existing table structures
- foreign key relationships
- primary key structures
- production data migrations

---

## Output Expectations

When proposing database changes:

1. provide a migration
2. explain schema impact
3. maintain backward compatibility when possible
4. add indexes if queries require them
5. avoid destructive operations unless explicitly requested

---

## Examples

### Good Changes

- add a new table with constraints  
- add indexes to improve slow queries  
- add a nullable column for a new feature  
- normalize duplicated data  

### Bad Changes

- dropping tables without warning  
- removing columns used by application code  
- storing numeric data as TEXT  
- writing queries that scan entire large tables unnecessarily
