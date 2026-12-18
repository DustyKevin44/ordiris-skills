---
name: structured-logging-pino
description: Production-safe implementation guide for Structured JSON Logging with
  Pino.
category: observability
tags:
- pino
- logging
version: 1.0.0
---

## When to Use<br>Use this skill when you need to implement structured JSON logging in a Node.js application using Pino.<br><br>## Execution Steps<br>1. **Install Pino**:<br>   ```sh<br>   npm install pino<br>   ```<br>2. **Initialize Logger**:<br>   Create a `logger.js` file:<br>   ```js<br>   const pino = require('pino');<br>   const logger = pino({<br>     level: process.env.LOG_LEVEL || 'info',<br>     prettyPrint: process.env.NODE_ENV !== 'production'<br>   });<br>   module.exports = logger;<br>   ```<br>3. **Use Logger in Application**:<br>   Import and use the logger in your application files:<br>   ```js<br>   const logger = require('./logger');<br>   logger.info('Application started');<br>   ```<br><br>## Guardrails<br>- Set `LOG_LEVEL` environment variable to control log levels.<br>- Use `prettyPrint` only in non-production environments.<br>- Avoid logging sensitive information.<br><br>## Verify<br>1. **Check Log Output**:<br>   Run your application and check the logs:<br>   ```sh<br>   node app.js<br>   ```<br>   Ensure logs are in JSON format and match expected levels.<br>2. **Test Different Environments**:<br>   Test in both development and production environments by setting `NODE_ENV` and `LOG_LEVEL`.<br>   ```sh<br>   NODE_ENV=production LOG_LEVEL=warn node app.js<br>   ```
