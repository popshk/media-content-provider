# Bus Matrix

`X` means the dimension is used by that business process. Amounts are in UAH.

## Sales

| Business process / fact | Fact type | Grain | Measures | Date | Time | Customer | Profile | Geography | Tariff Plan | Plan Term | Partner | Voucher | Media Content | Rights Owner | Device | Lead | Demographic Group | Acquisition Channel | Referrer |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Purchased Subscription | Transaction | 1 row = 1 subscription purchase or renewal of one customer for one tariff plan and term | subscription_cnt; paid_amount; discount_amount; bonus_used_amount; duration_months | X |  | X |  | X | X | X | X | X |  |  |  |  |  | X | X |
| Subscription Monthly Snapshot | Periodic snapshot | 1 row = 1 subscription at the start of a calendar month | active_subscription_cnt; mrr_amount; remaining_days; month_watch_hours | X (1st day of month) |  | X |  | X | X | X | X | X |  |  |  |  |  | X |  |
| Subscription Transition | Transaction | 1 row = 1 tariff upgrade, downgrade, cancellation, or non-renewal | transition_cnt; paid_amount; duration_months | X |  | X |  | X | X (from/to) | X |  |  |  |  |  |  |  | X |  |
| Media Content Purchase | Transaction | 1 row = 1 purchase or rental of one movie outside the subscription | order_cnt; paid_amount; royalty_amount; rental_duration_hours | X | X | X | X | X | X |  |  |  | X | X | X |  |  |  |  |

## Marketing

| Business process / fact | Fact type | Grain | Measures | Date | Time | Customer | Profile | Geography | Tariff Plan | Plan Term | Partner | Voucher | Media Content | Rights Owner | Device | Lead | Demographic Group | Acquisition Channel | Referrer |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Voucher Distribution | Transaction | 1 row = 1 gift voucher sold at a partner point | voucher_cnt; sale_amount | X |  |  |  | X |  |  | X | X |  |  |  | X |  | X |  |
| Voucher Activation | Transaction | 1 row = 1 voucher activation by a customer | activated_cnt; days_sale_to_activation | X |  | X |  | X |  |  | X | X |  |  |  | X |  | X |  |
| Voucher To Subscription Conversion | Transaction | 1 row = 1 conversion of an activated voucher into a paid subscription | converted_cnt; days_activation_to_conversion; paid_amount | X |  | X |  | X | X | X | X | X |  |  |  |  |  | X |  |
| Partner Gift Subscription | Transaction | 1 row = 1 promotional 3-month subscription issued with a partner TV purchase | gift_subscription_cnt; gift_duration_months | X |  | X |  | X | X | X | X |  |  |  |  |  |  | X |  |
| Region Demographics Snapshot | Periodic snapshot | 1 row = 1 region and demographic group at a snapshot date | population_cnt; group_percentage | X |  |  |  | X |  |  |  |  |  |  |  |  | X |  |  |
| Referral Link | Transaction | 1 row = 1 referral relationship between a referrer and a referred customer | referred_customer_cnt; hierarchy_depth | X |  | X |  | X |  |  |  |  |  |  |  |  |  | X | X |
| Referral Bonus | Transaction | 1 row = 1 bonus accrual to a referrer for a referred subscription | bonus_amount; referred_subscription_cnt; hierarchy_depth | X |  | X |  | X | X |  |  |  |  |  |  |  |  | X | X |

## Media Product

| Business process / fact | Fact type | Grain | Measures | Date | Time | Customer | Profile | Geography | Tariff Plan | Plan Term | Partner | Voucher | Media Content | Rights Owner | Device | Lead | Demographic Group | Acquisition Channel | Referrer |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Watching Media Content Session | Transaction | 1 row = 1 viewing session of one profile on one device for one content item | watch_duration_sec; session_cnt; completed_flag | X | X | X | X | X | X |  |  |  | X |  | X |  | X |  |  |

## Fraud Detection

| Business process / fact | Fact type | Grain | Measures | Date | Time | Customer | Profile | Geography | Tariff Plan | Plan Term | Partner | Voucher | Media Content | Rights Owner | Device | Lead | Demographic Group | Acquisition Channel | Referrer |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Geo Fraud Detection | Transaction | 1 row = 1 profile in one time window, with session geography and device counts | distinct_device_cnt; distinct_geo_cnt; overlapping_session_flag | X | X | X | X | X |  |  |  |  |  |  | X |  |  |  |  |

Conformed dimensions `Date`, `Customer`, `Geography`, and `Tariff Plan` support drill-across.

Partner covers voucher distribution points and TV stores. Lead is the voucher buyer before registration.

Acquisition Channel values: `direct`, `voucher`, `partner_gift`, `referral`. Referrer is a role of Customer.

Watching sessions keep profile, device, geography, and time so antifraud can find overlapping views from different locations.

Referral bonus: 50 UAH for a direct friend, 5 UAH for each derived friend at any hierarchy depth.

The same matrix is in [media_content_provider_bus_matrix.xlsx](media_content_provider_bus_matrix.xlsx).
