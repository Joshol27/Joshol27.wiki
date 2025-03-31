# Stripe API Installation Guide

## Introduction
Welcome to the installation guide for the Stripe API. Stripe provides a powerful and felxible API for processing online payments. This guide will help you set up Stripe's API and make your first API request.

## Prerequisites
Before you begin, ensure you have the following:
- A Stripe account ([Sign up here](https://dashboard.stripe.com/register))
- Your Stripe API keys (found in the Stripe Dashboard under **Developers > API keys**)
- Internet Access to interact with Stripe's cloud-based API
- A development environment with tools like Postman, cURL, or a programming language with HTTP request capabilitiies

## Authentication Setup
To access the API, you must authenticate your requests using your secret API key.

### Steps to Retrieve Your API Key:
1. Log in to your [Stripe Dashboard](https://dashboard.stipe.com/).
2. Navigate to **Developers > API Keys**.
3. Copy the **Secret Key** and store it securely.

### Using the API Key
Include the API key in the header of each request:

```
curl https://api.stripe.com/v1/charges \
   -u sk_test_YOUR_SECRET_KEY: \
   -d amount=2000 \
   -d currency=usd \
   -d "source=tok_visa"
```

## Installation Steps
### Step 1: Set Up Your Environment
Choose your preferred programming language and install Stripe's SDK:

For Python:
```
pip install stripe
```

For Node.js:
```
npm install stripe
```

### Step 2: Initialise Stripe in Your Application

#### Python:
```python
import stripe

stripe.api_key = "sk_test_YOUR_SECRET_KEY"

charge = stripe.Charge.create(
    amount=2000,
    currency="usd",
    source="tok_visa",
    description="Test charge"
)
print(charge)
```

#### Node.js:
```javascript
const stripe = require('stripe')('sk_test_YOUR_SECRET_KEY');

stripe.charges.create({
    amount: 2000,
    currency: 'usd',
    sources: 'tok_visa',
    description: 'Test charge'
}).then(charge => console.log(charge))
  .catch(error => console.error(error));
```

## Testing the Installation
To confirm the API is working:
1. Run a test request using Postman or your development environment.
2. Check for a successful response (HTTP status `200` with transaction details).
3. If errors occur, verify your API key and ensure you're using test credentials.

## Troubleshooting
### Common Issues and Fixes
- **401 Unathorised**: Ensure you are using the correct secret API key.
- **400 Invalid Request**: Check that all required parameters are included in the request.
- **500 Internal Server Error**: Retry Later; the issue may be on the Stripe's side.

For further assistance, refer to the [Stripe API Documentation](https://stripe.com/docs/api) or contact [Stripe Support](https://support.stripe.com/).

---
Congratulations, you have successfully installed and tested the Stripe API.



