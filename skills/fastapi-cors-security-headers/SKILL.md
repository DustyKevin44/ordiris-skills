---
name: fastapi-cors-security-headers
description: Guide for configuring CORS and security headers in FastAPI.
category: security
tags:
- fastapi
- security
version: 1.0.0
---

## When to Use<br>Use this skill to configure CORS and add security headers in FastAPI.<br><br>## Execution Steps<br>1. Install packages:<br>```bash<br>pip install fastapi uvicorn<br>```<br>2. Create `main.py`:<br>```python<br>from fastapi import FastAPI<br>from fastapi.middleware.cors import CORSMiddleware<br>from starlette.middleware.base import BaseHTTPMiddleware<br><br>app = FastAPI()<br><br>origins = ['http://localhost:3000', 'https://yourdomain.com']<br>app.add_middleware(<br>    CORSMiddleware,<br>    allow_origins=origins,<br>    allow_credentials=True,<br>    allow_methods=['*'],<br>    allow_headers=['*']<br>)<br><br>class SecurityHeadersMiddleware(BaseHTTPMiddleware):<br>    async def dispatch(self, request, call_next):<br>        response = await call_next(request)<br>        response.headers['Content-Security-Policy'] = 'default-src self'<br>        response.headers['X-Content-Type-Options'] = 'nosniff'<br>        response.headers['X-Frame-Options'] = 'DENY'<br>        response.headers['X-XSS-Protection'] = '1; mode=block'<br>        return response<br><br>app.add_middleware(SecurityHeadersMiddleware)<br>```<br>3. Run app:<br>```bash<br>uvicorn main:app --reload<br>```<br><br>## Guardrails<br>- Restrict `origins` to trusted domains.<br>- Regularly update security headers.<br>- Avoid `*` in `allow_methods` and `allow_headers`.<br><br>## Verify<br>1. Start app.<br>2. Inspect response headers with curl:<br>```bash<br>curl -I http://localhost:8000/<br>```<br>3. Ensure security headers are present.
