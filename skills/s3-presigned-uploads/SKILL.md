---
name: s3-presigned-uploads
description: Guide for secure S3-compatible direct browser presigned uploads.
category: backend
tags:
- s3
- uploads
version: 1.0.0
---

## When to Use<br>Use this skill to enable direct browser-to-S3 uploads without server intermediation.<br><br>## Execution Steps<br>1. **Set up AWS SDK**:<br>   ```bash<br>   npm install aws-sdk<br>   ```<br>2. **Generate Presigned URL**:<br>   ```javascript<br>   const AWS = require('aws-sdk');<br>   const s3 = new AWS.S3();<br>   const getPresignedUrl = async (bucketName, objectKey) => {<br>     const params = { Bucket: bucketName, Key: objectKey };<br>     return s3.getSignedUrlPromise('putObject', params);<br>   };<br>   ```<br>3. **Expose Endpoint**:<br>   ```javascript<br>   app.get('/presigned-url', async (req, res) => {<br>     const url = await getPresignedUrl('your-bucket-name', 'your-object-key');<br>     res.json({ url });<br>   });<br>   ```<br>4. **Frontend Upload**:<br>   ```javascript<br>   const response = await fetch('/presigned-url');<br>   const { url } = await response.json();<br>   const formData = new FormData();<br>   formData.append('file', fileInput.files[0]);<br>   await fetch(url, { method: 'PUT', body: formData });<br>   ```<br><br>## Guardrails<br>- Ensure IAM role/user has necessary permissions.<br>- Set appropriate URL expiration times.<br>- Validate file types and sizes.<br><br>## Verify<br>1. **Test Backend**:<br>   ```bash<br>   curl -X GET http://localhost:3000/presigned-url<br>   ```<br>2. **Test Frontend**:<br>   ```bash<br>   aws s3 ls s3://your-bucket-name/<br>   ```
