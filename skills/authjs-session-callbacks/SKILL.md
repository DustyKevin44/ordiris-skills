---
name: authjs-session-callbacks
description: Production-safe implementation guide for Auth.js v5 JWT & Session Callbacks.
category: auth
tags:
- authjs
- nextjs
version: 1.0.0
---

## When to Use Auth.js v5 JWT & Session Callbacks when customizing token and session data in Next.js applications. Ideal for adding user roles, permissions, or additional metadata to sessions and tokens. ## Execution Steps 1. **Install Dependencies** ```bash npm install next-auth @next-auth/prisma-adapter ``` 2. **Configure `[...nextauth].js`** ```javascript import NextAuth from 'next-auth' import { PrismaAdapter } from '@next-auth/prisma-adapter' import Prisma from './prisma/client' export default NextAuth({ adapter: PrismaAdapter(Prisma), providers: [ /* your providers */ ], callbacks: { async jwt({ token, user }) { if (user) { token.id = user.id token.role = user.role // Add more fields as needed } return token }, async session({ session, token }) { session.user.id = token.id session.user.role = token.role // Add more fields as needed return session } } }) ``` 3. **Start Development Server** ```bash npm run dev ``` ## Guardrails - Ensure `jwt` and `session` callbacks do not modify sensitive data. - Validate all data before assigning it to tokens or sessions. - Use environment variables for any secrets or API keys. ## Verify 1. **Check JWT Token** Use Postman or cURL to inspect the JWT token: ```bash curl -H 'Authorization: Bearer <JWT_TOKEN>' https://your-api-endpoint.com/protected-route ``` 2. **Check Session Data** Inspect session data in the browser's application tab or using `console.log(session)` in a Next.js page: ```javascript import { useSession } from 'next-auth/react' const MyComponent = () => { const { data: session } = useSession() console.log('Session:', session) return <div>{session?.user?.role}</div> } ```
