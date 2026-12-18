---
name: bullmq-redis-queues
description: Production-safe implementation guide for BullMQ Reliable Job Queues &
  Retries.
category: backend
tags:
- bullmq
- redis
version: 1.0.0
---

## When to Use Use BullMQ with Redis for reliable job processing, retries, and distributed task management in Node.js applications. ## Execution Steps 1. **Install Dependencies** ```bash npm install bullmq ioredis ``` 2. **Set Up Redis Client** ```javascript const { Queue, Worker } = require('bullmq'); const Redis = require('ioredis'); const connection = new Redis({ host: 'localhost', port: 6379 }); ``` 3. **Create a Queue** ```javascript const queue = new Queue('email', { connection }); ``` 4. **Add Jobs to Queue** ```javascript async function addJob(data) { await queue.add('sendEmail', data, { attempts: 3, backoff: { type: 'exponential', delay: 10000 } }); } ``` 5. **Create a Worker** ```javascript const worker = new Worker('email', async (job) => { console.log(`Processing job ${job.id} with data ${JSON.stringify(job.data)}`); // Simulate job processing await new Promise((resolve) => setTimeout(resolve, 5000)); }, { connection }); ``` 6. **Handle Job Failures** ```javascript worker.on('failed', (job, error) => { console.error(`Job ${job.id} failed with error: ${error.message}`); }); ``` 7. **Start Worker** ```javascript worker.run(); ``` ## Guardrails - Ensure Redis is running and accessible. - Set appropriate retry strategies and backoff policies. - Monitor job status and failures using BullMQ's built-in events. ## Verify 1. **Check Queue Status** ```bash redis-cli llen email ``` 2. **Verify Job Processing** ```bash redis-cli lrange email 0 -1 ```
