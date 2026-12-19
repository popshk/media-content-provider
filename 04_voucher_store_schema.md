# Voucher and TV store schema

A voucher is sold for 1 UAH at a distribution point. The buyer leaves a phone number, gender, age, and place of residence. After activation the voucher can be converted into a subscription. Another acquisition channel is a gift 3-month subscription with a TV purchase.

```mermaid
flowchart LR
    DistPoint["Distribution_Point<br/>distribution_point_id PK<br/>point_name<br/>partner_name<br/>geography_id FK<br/>point_type"]

    Voucher["Voucher<br/>voucher_id PK<br/>voucher_code<br/>distribution_point_id FK<br/>sold_at<br/>sale_price<br/>buyer_phone<br/>buyer_gender<br/>buyer_age<br/>buyer_geography_id FK<br/>activated_at<br/>activated_user_id FK<br/>converted_subscription_id FK<br/>status"]

    User["User<br/>user_id PK<br/>email<br/>phone<br/>registered_at"]

    Subscription["Subscription<br/>subscription_id PK<br/>user_id FK<br/>tariff_id FK<br/>duration_months<br/>acquisition_channel<br/>voucher_id FK<br/>store_id FK"]

    Store["TV_Store<br/>store_id PK<br/>store_name<br/>chain_name<br/>geography_id FK<br/>partner_code"]

    Geography["Geography<br/>geography_id PK<br/>country_code<br/>region_name<br/>city_name"]

    DistPoint -->|1:N sold vouchers| Voucher
    Geography -->|point city| DistPoint
    Geography -->|buyer residence| Voucher
    Voucher -->|activation| User
    Voucher -->|0..1 conversion| Subscription
    User -->|1:N subscriptions| Subscription
    Store -->|1:N gift subscriptions| Subscription
    Geography -->|store city| Store
```

## Voucher states

```mermaid
flowchart LR
    Sold["sold<br/>sold for 1 UAH"]
    Activated["activated<br/>activated, trial month"]
    Converted["converted<br/>converted to subscription"]
    Expired["expired<br/>not activated or not converted"]

    Sold -->|activated_at| Activated
    Sold -->|term expired| Expired
    Activated -->|converted_subscription_id| Converted
    Activated -->|trial month ended| Expired
```

Conversion metrics are calculated from one voucher row:

- `days_sale_to_activation = activated_at - sold_at`
- `days_activation_to_conversion = converted_at - activated_at`
