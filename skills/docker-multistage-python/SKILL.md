---
name: docker-multistage-python
description: Guide for creating multi-stage Dockerfiles for Python services to reduce
  image size.
category: devops
tags:
- docker
- python
version: 1.0.0
---

## When to Use<br>Use this skill to build lightweight Docker images for Python apps by separating build and runtime stages.<br><br>## Execution Steps<br>1. **Create the Dockerfile**: Create `Dockerfile` in your project root.<br>2. **Builder Stage**:<br>   ```dockerfile<br>   FROM python:3.9-slim AS builder<br>   WORKDIR /app<br>   COPY requirements.txt .<br>   RUN pip install --user --no-cache-dir -r requirements.txt<br>   ```<br>3. **Runtime Stage**:<br>   ```dockerfile<br>   FROM python:3.9-slim<br>   WORKDIR /app<br>   COPY --from=builder /root/.local /root/.local<br>   COPY . .<br>   ENV PATH=/root/.local/bin:$PATH<br>   CMD [“python”, “app.py”]<br>   ```<br>4. **Build Image**: Run in terminal.<br>   ```bash<br>   docker build -t my-python-app .<br>   ```<br>5. **Run Container**: Start with built image.<br>   ```bash<br>   docker run -d -p 8000:8000 my-python-app<br>   ```<br><br>## Guardrails<br>- Ensure `requirements.txt` is up-to-date and minimal.<br>- Use `slim` Python images.<br>- Avoid unnecessary file copies.<br>- Securely set environment variables.<br><br>## Verify<br>1. **Image Size**: Check size reduction.<br>   ```bash<br>   docker images my-python-app<br>   ```<br>2. **App Test**: Ensure app runs correctly.<br>   ```bash<br>   curl http://localhost:8000/health<br>   ```
