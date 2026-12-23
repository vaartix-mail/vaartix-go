# Changelog

## Unreleased

- `Emails.List` filters: `Tag`, `DomainID`, `Since`, `Until` and `Traffic` (`TrafficMarketing`,
  `TrafficTransactional`), plus `Status`, `Search`, `Days` and `APIKeyID`.

## 0.1.0

- First release: send (with idempotency keys, scheduling, tags, attachments and open/click tracking),
  batch send, get, list and cancel emails, update domain tracking defaults, manage webhook
  endpoints and deliveries, and `VerifyWebhook` (Standard Webhooks) with typed event details,
  including the receiving server's reply for delays and bounces.
