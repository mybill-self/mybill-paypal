# PayPal integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `paypal`
- Class: `Modules\PaymentGateways\Paypal\PaypalGateway`
- Installed path: `modules/payment-gateways/paypal/PaypalGateway.php`

## Features

- `refunds` — refunds through the API
- `webhooks` — signed webhook notifications

## Settings

- `client_id` (text), required — Client ID. From developer.paypal.com → Apps & Credentials (Sandbox or Live).
- `client_secret` (password), required — Secret
- `webhook_id` (text) — Webhook ID. Create a webhook for the URL below with PAYMENT.CAPTURE.COMPLETED and CHECKOUT.ORDER.APPROVED, then paste its ID.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
