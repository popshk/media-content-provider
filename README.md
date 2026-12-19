# Media Content Provider

Logical model and Bus Matrix for the media provider use case.

## Bus Matrix

`X` means the dimension is used by that business process.

| Business process / fact | Fact type | Grain | Metrics | Date | Time of Day | User | Profile | Geography | Tariff | Subscription Term | Content | Rights Holder | Device | Acquisition Channel | Voucher | Distribution Point | TV Store | Referrer |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Subscription Transaction | Transaction | 1 row = 1 subscription event: start, renewal, tariff change, cancellation, or non-renewal | subscription_cnt; paid_amount; discount_amount; bonus_used_amount; duration_months | X |  | X |  | X | X | X |  |  |  | X | X |  | X | X |
| Subscription Monthly Snapshot | Periodic snapshot | 1 row = 1 subscription at the start of a calendar month | active_subscription_cnt; mrr_amount; remaining_days | X |  | X |  | X | X | X |  |  |  | X | X |  | X |  |
| Content Viewing | Transaction | 1 row = 1 viewing session of one profile on one device for one content item | watch_duration_sec; session_cnt; completed_flag | X | X | X | X | X | X |  | X |  | X |  |  |  |  |  |
| Content Purchase / Rental | Transaction | 1 row = 1 purchase or rental of a movie outside the subscription | order_cnt; paid_amount; royalty_amount; rental_duration_hours | X | X | X | X | X | X |  | X | X | X |  |  |  |  |  |
| Voucher Lifecycle | Accumulating snapshot | 1 row = 1 gift voucher; sale, activation, and conversion dates are updated on the same row | voucher_cnt; activated_cnt; converted_cnt; days_sale_to_activation; days_activation_to_conversion | X |  | X |  | X | X |  |  |  |  | X | X | X |  |  |
| Referral Bonus | Transaction | 1 row = 1 bonus accrual to a referrer for a referred subscription, with hierarchy depth | bonus_amount; referred_subscription_cnt; hierarchy_depth | X |  | X |  | X | X |  |  |  |  | X |  |  |  | X |
| TV Store Gift Subscription | Transaction | 1 row = 1 promotional 3-month subscription issued with a TV purchase | gift_subscription_cnt; gift_duration_months | X |  | X |  | X | X | X |  |  |  | X |  |  | X |  |

Conformed dimensions `Date`, `User`, `Geography`, and `Tariff` are used in several processes and support drill-across.

The same matrix is in [media_content_provider_use_case.xlsx](media_content_provider_use_case.xlsx).

## Logical model

- [01_logical_overview.md](01_logical_overview.md) — overview
- [02_subscription_schema.md](02_subscription_schema.md) — user, profile, device, tariff, subscription
- [03_content_schema.md](03_content_schema.md) — content, viewing, purchase/rental, rights holder
- [04_voucher_store_schema.md](04_voucher_store_schema.md) — vouchers, distribution points, TV stores
- [05_referral_schema.md](05_referral_schema.md) — refer-a-friend and bonuses
- [06_geography_schema.md](06_geography_schema.md) — country, geography, region demographics
