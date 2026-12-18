---
name: rbac-permission-matrix
description: Production-safe implementation guide for Role-Based Access Control Middleware.
category: security
tags:
- rbac
- auth
version: 1.0.0
---

## When to Use Role-Based Access Control Middleware is essential when you need to manage user permissions and roles in a scalable and maintainable way. It ensures that users have only the necessary access to perform their tasks, enhancing security and compliance. ## Execution Steps 1. **Define Roles and Permissions**: Create a list of roles and the corresponding permissions they should have. ```json {   'admin': ['read', 'write', 'delete'],   'editor': ['read', 'write'],   'viewer': ['read'] } ``` 2. **Implement Role Checking**: Add middleware to your application to check if a user has the required role for a specific action. ```javascript function checkRole(requiredRole) {   return (req, res, next) => {     const userRole = req.user.role;     if (requiredRole.includes(userRole)) {       next();     } else {       res.status(403).send('Forbidden');     }   }; } ``` 3. **Apply Middleware**: Use the middleware in your routes to enforce role-based access. ```javascript app.get('/admin/dashboard', checkRole(['admin']), (req, res) => {   res.send('Admin Dashboard'); }); ``` ## Guardrails - Ensure all roles and permissions are defined in a centralized configuration file. - Test each route with different roles to verify access control. - Regularly review and update roles and permissions as needed. ## Verify 1. **Test Role-Based Access**: Use Postman or cURL to test different routes with various user roles. ```bash curl -H 'Authorization: Bearer <token>' http://localhost:3000/admin/dashboard ``` 2. **Check Response Codes**: Ensure that unauthorized requests receive a 403 Forbidden response. ```bash curl -H 'Authorization: Bearer <viewer-token>' http://localhost:3000/admin/dashboard ``` 3. **Review Logs**: Check application logs for any unauthorized access attempts.
