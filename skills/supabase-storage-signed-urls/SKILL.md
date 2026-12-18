---
name: supabase-storage-signed-urls
description: Production-safe implementation guide for Supabase Storage Buckets & Signed
  URLs.
category: backend
tags:
- supabase
- storage
version: 1.0.0
---

## When to Use<br>Use this guide when you need to securely manage file uploads and downloads using Supabase Storage Buckets and Signed URLs.<br><br>## Execution Steps<br>1. **Create a Bucket**<br>   ```bash<br>   supabase storage buckets create my-bucket<br>   ```<br>2. **Upload a File**<br>   ```bash<br>   supabase storage from my-bucket upload path/to/file.txt<br>   ```<br>3. **Generate a Signed URL**<br>   ```bash<br>   supabase storage from my-bucket create-signed-url path/to/file.txt 3600<br>   ```<br>4. **Download a File Using Signed URL**<br>   ```bash<br>   curl -O 'https://your-supabase-url/storage/v1/object/sign/my-bucket/path/to/file.txt?Expires=1234567890&Signature=abcdefg'<br>   ```<br><br>## Guardrails<br>- Ensure your bucket policies are set to restrict access appropriately.<br>- Always use secure connections (HTTPS) when generating and accessing signed URLs.<br>- Limit the expiration time of signed URLs to minimize exposure.<br><br>## Verify<br>1. **Check Bucket Creation**<br>   ```bash<br>   supabase storage buckets list<br>   ```<br>2. **Verify File Upload**<br>   ```bash<br>   supabase storage from my-bucket list<br>   ```<br>3. **Test Signed URL**<br>   ```bash<br>   curl -I 'https://your-supabase-url/storage/v1/object/sign/my-bucket/path/to/file.txt?Expires=1234567890&Signature=abcdefg'<br>   ```
