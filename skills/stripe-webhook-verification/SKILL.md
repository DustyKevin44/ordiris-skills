---
name: stripe-webhook-verification
description: Guide for securely verifying Stripe webhook signatures in production.
category: payments
tags:
- stripe
- webhooks
version: 1.0.0
---

## When to Use<br>Use this guide to set up secure Stripe webhook endpoints.<br><br>## Execution Steps<br>1. **Install Stripe Library**<br>   ```bash<br>   npm install stripe<br>   ```<br>2. **Set Environment Variables**<br>   ```bash<br>   export STRIPE_SECRET_WEBHOOK_KEY=your_webhook_secret<br>   ```<br>3. **Verify Webhook Signature**<br>   ```javascript<br>   const stripe = require('stripe')(process.env.STRIPE_SECRET_KEY);<br>   const endpointSecret = process.env.STRIPE_SECRET_WEBHOOK_KEY;<br>   app.post('/webhook', express.raw({type: 'application/json'}), (req, res) => {<br>     const sig = req.headers['stripe-signature'];<br>     try {<br>       const event = stripe.webhooks.constructEvent(req.body, sig, endpointSecret);<br>       switch (event.type) {<br>         case 'payment_intent.succeeded':<br>           // Handle successful payment intent<br>           break;<br>         default:<br>           console.log(`Unhandled event type ${event.type}`);<br>       }<br>       res.json({received: true});<br>     } catch (err) {<br>       res.status(400).send(`Webhook Error: ${err.message}`);<br>     }<br>   });<br>   ```<br><br>## Guardrails<br>- Securely set `STRIPE_SECRET_WEBHOOK_KEY`.<br>- Validate webhook event type before processing.<br>- Log errors and unexpected events.<br><br>## Verify<br>1. **Send Test Webhook Event**<br>   Use Stripe Dashboard to send a test event.<br>2. **Check Logs**<br>   Verify logs for successful verification and handling.<br>   ```bash<br>   tail -f /path/to/your/logs<br>   ```
