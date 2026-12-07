# PayPal for MyBill

PayPal balance, cards and Pay Later through the Orders v2 API, with verified webhooks and API refunds.

This is the official PayPal payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- PayPal website: https://www.paypal.com/business
- PayPal API documentation: https://developer.paypal.com/docs/api/orders/v2/

## What it does

- Refunds through the API
- Signed webhook notifications

## Supported currencies

AUD, BRL, CAD, CNY, CZK, DKK, EUR, HKD, HUF, ILS, JPY, MYR, MXN, TWD, NZD, NOK, PHP, PLN, GBP, SGD, SEK, CHF, THB and USD

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **PayPal** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the PayPal credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Client ID | text | Yes |
| Secret | password | Yes |
| Webhook ID | text | No |

- **Client ID** — From developer.paypal.com → Apps & Credentials (Sandbox or Live).
- **Webhook ID** — Create a webhook for the URL below with PAYMENT.CAPTURE.COMPLETED and CHECKOUT.ORDER.APPROVED, then paste its ID.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-paypal/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
