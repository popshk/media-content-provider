# Media Content Provider

Bus matrix and logical star schemas for the media provider use case. GitHub renders the markdown tables and Mermaid diagrams directly.

## Bus Matrix

- [bus_matrix.md](bus_matrix.md) — business processes, grain, measures, and dimensions

## Schemas

- [00_dimensions.md](00_dimensions.md) — conformed dimensions
- [01_purchased_subscription.md](01_purchased_subscription.md) — Purchased Subscription
- [02_subscription_monthly_snapshot.md](02_subscription_monthly_snapshot.md) — Subscription Monthly Snapshot
- [03_subscription_transition.md](03_subscription_transition.md) — Subscription Transition
- [04_media_content_purchase.md](04_media_content_purchase.md) — Media Content Purchase
- [05_voucher_distribution.md](05_voucher_distribution.md) — Voucher Distribution
- [06_voucher_activation.md](06_voucher_activation.md) — Voucher Activation
- [07_voucher_conversion.md](07_voucher_conversion.md) — Voucher To Subscription Conversion
- [08_partner_gift_subscription.md](08_partner_gift_subscription.md) — Partner Gift Subscription
- [09_region_demographics_snapshot.md](09_region_demographics_snapshot.md) — Region Demographics Snapshot
- [10_referral_link.md](10_referral_link.md) — Referral Link
- [11_referral_bonus.md](11_referral_bonus.md) — Referral Bonus
- [12_watching_media_content_session.md](12_watching_media_content_session.md) — Watching Media Content Session
- [13_geo_fraud_detection.md](13_geo_fraud_detection.md) — Geo Fraud Detection

## Source files

- [media_content_provider_bus_matrix.xlsx](media_content_provider_bus_matrix.xlsx)
- [media_content_provider_star_schema.drawio](media_content_provider_star_schema.drawio)

`X` in the matrix means the dimension is used by that process. Amounts are in UAH.
