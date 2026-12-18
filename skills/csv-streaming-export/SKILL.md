---
name: csv-streaming-export
description: Production-safe guide for memory-safe streaming CSV export.
category: backend
tags:
- csv
- streaming
version: 1.0.0
---

## When to Use<br>Use this skill for a memory-safe streaming CSV export endpoint in your backend.<br><br>## Execution Steps<br>1. **Set up the endpoint**: Define a new route in your API.<br>   ```javascript<br>   app.get('/export/csv', (req, res) => {});<br>   ```<br>2. **Create a writable stream**: Use Node.js streams.<br>   ```javascript<br>   const { Transform } = require('stream');<br>   const csvStream = new Transform({<br>     transform(chunk, encoding, callback) {<br>       this.push(chunk);<br>       callback();<br>     }<br>   });<br>   ```<br>3. **Pipe data to the response**: Set headers and pipe the CSV stream.<br>   ```javascript<br>   res.setHeader('Content-disposition', 'attachment; filename=data.csv');<br>   res.setHeader('Content-type', 'text/csv');<br>   csvStream.pipe(res);<br>   ```<br>4. **Generate CSV data**: Write data to the stream in chunks.<br>   ```javascript<br>   const data = [ /* Your data */ ];<br>   data.forEach(row => csvStream.write(row.join(',') + 'n'));<br>   csvStream.end();<br>   ```<br><br>## Guardrails<br>- Rate-limit the endpoint.<br>- Validate and sanitize input data.<br>- Monitor performance and resource usage.<br><br>## Verify<br>1. **Test the endpoint**: Send a request and verify the CSV download.<br>   ```bash<br>   curl -o output.csv http://localhost:3000/export/csv<br>   ```<br>2. **Check the CSV content**: Ensure the file contains expected data.<br>   ```bash<br>   cat output.csv<br>   ```
