---
name: nextjs-app-router-rsc
description: Production-safe implementation guide for Next.js App Router RSC & Server
  Actions.
category: frontend
tags:
- nextjs
- react
- typescript
version: 1.0.0
---

## When to Use
- Use when implementing Next.js App Router RSC & Server Actions (nextjs, react, typescript).

## Execution Steps
1. Inspect existing project config and environment variables.
2. Implement nextjs-app-router-rsc following least-privilege defaults and typed schemas.
3. Run local validation before committing.

## Guardrails
- Never commit secrets, `.env` files, or bypass verification hooks.
- Pin exact versions and validate all external inputs.

## Verify
- Run unit/smoke checks and confirm zero lint or type errors.
