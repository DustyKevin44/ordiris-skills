---
name: fastapi-dependency-injection
description: Production-safe implementation guide for FastAPI Auth & DB Dependency
  Injection.
category: backend
tags:
- fastapi
- python
version: 1.0.0
---

## When to Use FastAPI applications requiring secure authentication and database access through dependency injection. ## Execution Steps 1. **Install Dependencies** ```bash pip install fastapi[all] sqlalchemy databases ``` 2. **Create Database Connection** ```python from databases import Database DATABASE_URL = 'sqlite:///./test.db' database = Database(DATABASE_URL) async def get_db(): await database.connect() yield database await database.disconnect() ``` 3. **Define Authentication Dependency** ```python from fastapi import Depends, HTTPException, status from fastapi.security import OAuth2PasswordBearer oauth2_scheme = OAuth2PasswordBearer(tokenUrl='token') async def get_current_user(token: str = Depends(oauth2_scheme)): # Validate token and return user user = authenticate_user(token) if not user: raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED, detail='Invalid token') return user ``` 4. **Use Dependencies in Routes** ```python from fastapi import FastAPI app = FastAPI() @app.get('/protected-route') async def protected_route(user: dict = Depends(get_current_user), db: Database = Depends(get_db)): # Access user and database return {'message': 'Protected route accessed', 'user': user} ``` ## Guardrails - Ensure `DATABASE_URL` is securely managed, e.g., using environment variables. - Always validate tokens and handle exceptions gracefully. - Use HTTPS for secure communication. ## Verify 1. **Run the Application** ```bash uvicorn main:app --reload ``` 2. **Test the Protected Route** ```bash curl -X GET 'http://127.0.0.1:8000/protected-route' -H 'Authorization: Bearer <your-token>' ```
