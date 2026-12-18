---
name: docker-multistage-nextjs
description: Production-safe guide for creating a multi-stage Next.js Dockerfile.
category: devops
tags:
- docker
- nextjs
version: 1.0.0
---

## When to Use<br>Use this skill to create a multi-stage Dockerfile for a Next.js app to optimize performance.<br><br>## Execution Steps<br>1. **Create the Dockerfile**:<br>```Dockerfile<br>FROM node:18-alpine AS builder<br>WORKDIR /app<br>COPY package*.json ./<br>RUN npm ci<br>COPY . .<br>RUN npm run build<br><br>FROM node:18-alpine AS runner<br>WORKDIR /app<br>COPY --from=builder /app/next.config.js ./<br>COPY --from=builder /app/public ./public<br>COPY --from=builder /app/.next ./.next<br>RUN npm ci --only=production<br>EXPOSE 3000<br>CMD [ 'node', 'node_modules/next/dist/bin/next', 'start' ]<br>````<br>2. **Build the Docker image**:<br>```bash<br>docker build -t my-nextjs-app .<br>````<br>3. **Run the Docker container**:<br>```bash<br>docker run -d -p 3000:3000 my-nextjs-app<br>````<br>## Guardrails<br>- Ensure `package.json` includes `next`, `react`, and `react-dom`.<br>- Verify `npm run build` succeeds before building the Docker image.<br>- Use `node:18-alpine` for both stages to minimize image size.<br>- Avoid copying unnecessary files to the final image.<br><br>## Verify<br>1. **Check the build output**:<br>```bash<br>docker build -t my-nextjs-app .<br>````<br>2. **Verify the container is running**:<br>```bash<br>docker ps<br>````<br>3. **Access the application**:<br>Navigate to `http://localhost:3000` in your browser to ensure the Next.js app is running.
