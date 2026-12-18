---
name: sharp-image-optimization
description: Production-safe guide for server-side image resizing and WebP conversion.
category: backend
tags:
- sharp
- images
version: 1.0.0
---

## When to Use<br>Use this skill for server-side image optimization by resizing and converting to WebP.<br><br>## Execution Steps<br>1. **Install Sharp**: `npm install sharp`<br>2. **Resize Function**:<br>```javascript<br>const sharp = require('sharp');<br><br>async function resizeImage(inputPath, outputPath, width, height) {<br>  await sharp(inputPath).resize(width, height).toFile(outputPath);<br>}<br>```<br>3. **WebP Conversion Function**:<br>```javascript<br>async function convertToWebP(inputPath, outputPath) {<br>  await sharp(inputPath).toFormat('webp').toFile(outputPath);<br>}<br>```<br>4. **Optimize Image**:<br>```javascript<br>async function optimizeImage(inputPath, outputPath, width, height) {<br>  const tempPath = `${outputPath}.temp`;<br>  await resizeImage(inputPath, tempPath, width, height);<br>  await convertToWebP(tempPath, outputPath);<br>  await fs.promises.unlink(tempPath);<br>}<br>```<br><br>## Guardrails<br>- Ensure `sharp` is installed and up-to-date.<br>- Validate input paths.<br>- Use try-catch for error handling.<br>- Remove temporary files post-conversion.<br><br>## Verify<br>1. **Test with Sample Image**:<br>```javascript<br>const path = require('path');<br>const inputPath = path.join(__dirname, 'sample.jpg');<br>const outputPath = path.join(__dirname, 'optimized.webp');<br>optimizeImage(inputPath, outputPath, 800, 600).then(() => console.log('Image optimized successfully')).catch(err => console.error(err));<br>```<br>2. **Check Output File**:<br>Verify the output file exists and is WebP.<br>```bash<br>file optimized.webp<br>```
