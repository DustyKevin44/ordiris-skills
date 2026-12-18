---
name: tailwind-shadcn-theming
description: Production-safe implementation guide for Tailwind CSS & shadcn/ui Token
  Theming.
category: frontend
tags:
- tailwind
- shadcn
- css
version: 1.0.0
---

## When to Use
- Use when implementing Tailwind CSS & shadcn/ui Token Theming (tailwind, shadcn, css).

## Execution Steps
1. Inspect existing project config and environment variables.
2. Implement tailwind-shadcn-theming following least-privilege defaults and typed schemas.
3. Run local validation before committing.

## Guardrails
- Never commit secrets, `.env` files, or bypass verification hooks.
- Pin exact versions and validate all external inputs.

## Verify
- Run unit/smoke checks and confirm zero lint or type errors.
