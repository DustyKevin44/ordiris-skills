---
name: nextjs-route-handlers-zod
description: Guide for validating requests in Next.js Route Handlers using Zod.
category: frontend
tags:
- nextjs
- zod
- typescript
version: 1.0.0
---

## When to Use<br>Use this skill to validate incoming requests in Next.js Route Handlers with Zod.<br><br>## Execution Steps<br>1. Install dependencies:<br>```sh<br>npm install next zod<br>```<br>2. Define a Zod schema in `schemas/user.ts`:<br>```ts<br>import * as z from 'zod';<br><br>export const UserSchema = z.object({<br>  name: z.string().min(1),<br>  email: z.string().email()<br>});<br>```<br>3. Create a route handler in `app/api/users/route.ts`:<br>```ts<br>import { NextRequest, NextResponse } from 'next/server';<br>import { UserSchema } from '../../schemas/user';<br><br>export async function POST(req: NextRequest) {<br>  try {<br>    const body = await req.json();<br>    const user = UserSchema.parse(body);<br>    return NextResponse.json({ message: 'User created', user });<br>  } catch (error) {<br>    if (error instanceof z.ZodError) {<br>      return NextResponse.json({ errors: error.issues }, { status: 400 });<br>    }<br>    return NextResponse.json({ message: 'Internal server error' }, { status: 500 });<br>  }<br>}<br>```<br><br>## Guardrails<br>- Define schemas in a dedicated directory.<br>- Handle validation errors gracefully.<br>- Use `NextResponse` for consistent HTTP responses.<br><br>## Verify<br>1. Start your Next.js development server:<br>```sh<br>npm run dev<br>```<br>2. Test the route handler with a valid request:<br>```sh<br>curl -X POST http://localhost:3000/api/users -H 'Content-Type: application/json' -d '{
