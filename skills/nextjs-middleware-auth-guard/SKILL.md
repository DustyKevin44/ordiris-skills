---
name: nextjs-middleware-auth-guard
description: Guide for implementing a production-safe Next.js Edge Middleware Auth
  Guard.
category: frontend
tags:
- nextjs
- auth
- edge
version: 1.0.0
---

## When to Use<br>Use this guide to implement an authentication guard using Next.js Edge Middleware to protect routes and ensure only authenticated users can access them.<br><br>## Execution Steps<br>1. **Install Dependencies**<br>   ```bash<br>   npm install next-auth<br>   ```<br>2. **Create Middleware File**<br>   Create `middleware.ts` in your project root:<br>   ```typescript<br>   import { NextResponse } from 'next/server';<br>   import type { NextRequest } from 'next/server';<br>   import { getToken } from 'next-auth/jwt';<br><br>   const secret = process.env.NEXTAUTH_SECRET;<br><br>   export async function middleware(req: NextRequest) {<br>     const session = await getToken({ req, secret });<br>     const isAuth = !!session;<br><br>     if (!isAuth && req.nextUrl.pathname.startsWith('/protected')) {<br>       return NextResponse.redirect(new URL('/login', req.url));<br>     }<br><br>     return NextResponse.next();<br>   }<br>   ```<br>3. **Configure Environment Variables**<br>   Add to `.env.local`:<br>   ```env<br>   NEXTAUTH_SECRET=your_secret_here<br>   ```<br>4. **Define Protected Routes**<br>   Ensure routes start with `/protected`.<br><br>## Guardrails<br>- Validate `NEXTAUTH_SECRET`.<br>- Avoid hardcoding secrets.<br>- Test middleware before deployment.<br><br>## Verify<br>1. **Start Development Server**<br>   ```bash<br>   npm run dev<br>   ```<br>2. **Access Protected Route**<br>   Navigate to `/protected/dashboard`. You should be redirected to the login page if not authenticated.<br>3. **Login and Access**<br>   After logging in, access the protected route.
