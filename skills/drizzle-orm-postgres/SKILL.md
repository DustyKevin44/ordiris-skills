---
name: drizzle-orm-postgres
description: Production-safe implementation guide for Drizzle ORM Type-Safe Postgres
  Queries.
category: database
tags:
- drizzle
- postgres
version: 1.0.0
---

## When to Use Drizzle ORM is ideal for TypeScript applications needing type-safe SQL queries with PostgreSQL. It provides compile-time checks and reduces runtime errors. ## Execution Steps 1. **Install Dependencies**: ```bash npm install drizzle-orm pg @drizzle/schema ``` 2. **Configure Database Connection**: Create a `db.ts` file: ```typescript import { drizzle } from 'drizzle-orm/pg-core'; import { Pool } from 'pg'; const pool = new Pool({ connectionString: process.env.DATABASE_URL }); export const db = drizzle(pool); ``` 3. **Define Schema**: Create a `schema.ts` file: ```typescript import { pgTable, serial, varchar, integer } from 'drizzle-orm/pg-core'; export const users = pgTable('users', { id: serial('id').primaryKey(), name: varchar('name', { length: 256 }).notNull(), age: integer('age'), }); ``` 4. **Run Migrations**: Generate and apply migrations: ```bash npx drizzle-kit push:pg ``` 5. **Query Database**: Use the ORM in your application: ```typescript import { db } from './db'; import { users } from './schema'; async function getUserById(id: number) { return await db.select().from(users).where(eq(users.id, id)); } ``` ## Guardrails - Ensure `DATABASE_URL` is set in your environment variables. - Use `.env` files for local development and secure secrets management. - Always validate user input to prevent SQL injection. ## Verify 1. **Check Database Connection**: ```bash node -e 'import { db } from ./db; db.execute(SELECT 1)' ``` 2. **Test Query**: ```bash node -e 'import { db, users } from .; db.select().from(users).then(console.log)' ```
