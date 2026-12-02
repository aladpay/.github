<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/aladpay/.github/main/profile/assets/alad-wordmark-reversed.svg">
    <img alt="Alad" src="https://raw.githubusercontent.com/aladpay/.github/main/profile/assets/alad-wordmark.svg" height="64">
  </picture>
</p>

<h3 align="center">Proven at the source.</h3>

<p align="center">
  Payment verification and hosted checkout for Ethiopian merchants.
</p>

<p align="center">
  <a href="https://alad.et"><b>alad.et</b></a> ·
  <a href="https://dashboard.alad.et">Dashboard</a> ·
  <a href="#plugins">Plugins</a> ·
  <a href="#sdks">SDKs</a> ·
  <a href="mailto:hello@alad.et">hello@alad.et</a>
</p>

---

In Ethiopian markets, a payment is real when it can be checked at the source: the bank, the wallet, the clearing record. Too many merchants still decide from a screenshot someone *says* is a receipt.

**Alad** checks bank and wallet payments with the institution that processed them, and runs a hosted checkout that settles straight into the merchant's own account.

- **Verify:** confirm a transfer against the bank or wallet, not a screenshot.
- **Checkout:** a clean hosted pay page that merchants link to and payers trust.
- **Integrate once:** one API for Telebirr, CBE and every other supported bank and wallet.

Like the security thread in a banknote, verification is woven into the transaction itself.

## How a payment works

1. **Create** a checkout session with the amount in ETB, your return URLs and your webhook URL.
2. **Redirect** the payer to the `pay_url` that Alad returns.
3. **Verify:** the payer pays with their bank or wallet, and Alad confirms the payment with that
   institution.
4. **Fulfil:** Alad sends the payer back and calls your webhook. Fetch the checkout and ship the
   order when its status is `paid` and the amount matches.

```bash
curl https://api.alad.et/api/v1/checkout/session \
  -H "Authorization: Bearer $ALAD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
        "amount": 250,
        "items": [{ "name": "Order #1001", "quantity": 1, "price": 250 }],
        "success_url": "https://shop.example/thanks",
        "cancel_url": "https://shop.example/cart",
        "callback_url": "https://shop.example/webhooks/alad",
        "nonce": "order-1001"
      }'
```

> [!IMPORTANT]
> A webhook tells you *that* a checkout changed, not *what* it changed to. Always fetch the
> checkout (`GET /api/v1/checkouts/{token}`) and check its status and amount before you fulfil the
> order. Every SDK and plugin below does this for you.

## Plugins

Install the plugin and paste your API key. You don't need to write any code.

| Platform | Supports | Repository |
|---|---|---|
| WooCommerce | WordPress 6.0+, WooCommerce 7.0+, PHP 7.4+, block and classic checkout | [alad-woocommerce](https://github.com/aladpay/alad-woocommerce) |
| Odoo | 18.0 · 19.0 · 20.0, Community and Enterprise | [alad-odoo](https://github.com/aladpay/alad-odoo) |
| Frappe / ERPNext | v15 · v16 | [alad-frappe](https://github.com/aladpay/alad-frappe) |

## SDKs

These are the official clients for the Alad API. Each one covers checkout sessions, payment
verification and webhook handling, and comes with runnable examples.

| Language | Repository | Build |
|---|---|---|
| Node.js / TypeScript | [alad-node](https://github.com/aladpay/alad-node) | [![CI](https://github.com/aladpay/alad-node/actions/workflows/ci.yml/badge.svg)](https://github.com/aladpay/alad-node/actions/workflows/ci.yml) |
| Python | [alad-python](https://github.com/aladpay/alad-python) | [![CI](https://github.com/aladpay/alad-python/actions/workflows/ci.yml/badge.svg)](https://github.com/aladpay/alad-python/actions/workflows/ci.yml) |
| PHP | [alad-php](https://github.com/aladpay/alad-php) | [![CI](https://github.com/aladpay/alad-php/actions/workflows/ci.yml/badge.svg)](https://github.com/aladpay/alad-php/actions/workflows/ci.yml) |
| Go | [alad-go](https://github.com/aladpay/alad-go) | [![CI](https://github.com/aladpay/alad-go/actions/workflows/ci.yml/badge.svg)](https://github.com/aladpay/alad-go/actions/workflows/ci.yml) |
| Java | [alad-java](https://github.com/aladpay/alad-java) | [![CI](https://github.com/aladpay/alad-java/actions/workflows/ci.yml/badge.svg)](https://github.com/aladpay/alad-java/actions/workflows/ci.yml) |
| Kotlin | [alad-kotlin](https://github.com/aladpay/alad-kotlin) | [![CI](https://github.com/aladpay/alad-kotlin/actions/workflows/ci.yml/badge.svg)](https://github.com/aladpay/alad-kotlin/actions/workflows/ci.yml) |
| .NET (C#) | [alad-dotnet](https://github.com/aladpay/alad-dotnet) | [![CI](https://github.com/aladpay/alad-dotnet/actions/workflows/ci.yml/badge.svg)](https://github.com/aladpay/alad-dotnet/actions/workflows/ci.yml) |
| Rust | [alad-rust](https://github.com/aladpay/alad-rust) | [![CI](https://github.com/aladpay/alad-rust/actions/workflows/ci.yml/badge.svg)](https://github.com/aladpay/alad-rust/actions/workflows/ci.yml) |
| Dart / Flutter | [alad-dart](https://github.com/aladpay/alad-dart) | [![CI](https://github.com/aladpay/alad-dart/actions/workflows/ci.yml/badge.svg)](https://github.com/aladpay/alad-dart/actions/workflows/ci.yml) |

You can install the Go SDK with `go get github.com/aladpay/alad-go` and the Dart SDK with
`dart pub add alad_dart` ([pub.dev](https://pub.dev/packages/alad_dart)). Until the other SDKs are
published to their package registries, install them from their GitHub repositories.

## Contributing and security

- To report a bug or ask for a feature in an SDK or plugin, open an issue in its repository and
  follow the [contributing guide](https://github.com/aladpay/.github/blob/main/CONTRIBUTING.md).
- If you find a vulnerability, please don't open a public issue. Report it as the
  [security policy](https://github.com/aladpay/.github/blob/main/SECURITY.md) describes.
