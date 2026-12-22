# Purchased Subscription

- Department: Sales
- Fact type: Transaction
- Grain: 1 row = 1 subscription purchase or renewal of one customer for one tariff plan and term
- Measures: subscription_cnt; paid_amount; discount_amount; bonus_used_amount; duration_months

```mermaid
flowchart TB
    Purchased_Subscription["Purchased Subscription<br/>purchased_subscription_id PK<br/>date_id DD<br/>customer_id FK<br/>geo_id FK<br/>tariff_plan_id FK<br/>plan_term_id FK<br/>acquisition_channel_id FK<br/>voucher_id FK<br/>partner_id FK<br/>referrer_customer_id FK<br/>subscription_cnt<br/>paid_amount<br/>discount_amount<br/>bonus_used_amount<br/>duration_months"]
    Date["Date<br/>date_id PK<br/>full_date<br/>day_of_month"]
    Date --> Purchased_Subscription
    Customer["Customer<br/>customer_id PK<br/>email<br/>phone"]
    Customer --> Purchased_Subscription
    Geography["Geography<br/>geo_id PK<br/>country<br/>region"]
    Geography --> Purchased_Subscription
    Tariff_Plan["Tariff Plan<br/>tariff_plan_id PK<br/>name<br/>tariff_level"]
    Tariff_Plan --> Purchased_Subscription
    Plan_Term["Plan Term<br/>plan_term_id PK<br/>tariff_plan_id FK<br/>name"]
    Plan_Term --> Purchased_Subscription
    Acquisition_Channel["Acquisition Channel<br/>acquisition_channel_id PK<br/>channel_code<br/>channel_name"]
    Acquisition_Channel --> Purchased_Subscription
    Voucher["Voucher<br/>voucher_id PK<br/>code<br/>partner_id FK"]
    Voucher --> Purchased_Subscription
    Partner["Partner<br/>partner_id PK<br/>name<br/>partner_type"]
    Partner --> Purchased_Subscription
    Referrer["Referrer<br/>referrer_customer_id PK<br/>full_name<br/>registered_at"]
    Referrer --> Purchased_Subscription
```

## Fact attributes

| Key | Attribute |
| --- | --- |
| PK | `purchased_subscription_id` |
| DD | `date_id` |
| FK | `customer_id` |
| FK | `geo_id` |
| FK | `tariff_plan_id` |
| FK | `plan_term_id` |
| FK | `acquisition_channel_id` |
| FK | `voucher_id` |
| FK | `partner_id` |
| FK | `referrer_customer_id` |
|  | `subscription_cnt` |
|  | `paid_amount` |
|  | `discount_amount` |
|  | `bonus_used_amount` |
|  | `duration_months` |

## Dimensions

### Date

| Key | Attribute |
| --- | --- |
| PK | `date_id` |
|  | `full_date` |
|  | `day_of_month` |
|  | `month` |
|  | `quarter` |
|  | `year` |
|  | `is_month_start` |

### Customer

| Key | Attribute |
| --- | --- |
| PK | `customer_id` |
|  | `email` |
|  | `phone` |
|  | `full_name` |
|  | `registered_at` |
|  | `age` |
| FK | `home_geo_id` |
|  | `bonus_balance` |
| FK | `referred_by_customer_id` |

### Geography

| Key | Attribute |
| --- | --- |
| PK | `geo_id` |
|  | `country` |
|  | `region` |
|  | `city` |
|  | `geo_lat` |
|  | `geo_lon` |

### Tariff Plan

| Key | Attribute |
| --- | --- |
| PK | `tariff_plan_id` |
|  | `name` |
|  | `tariff_level` |
|  | `max_devices_allowed` |
|  | `description` |

### Plan Term

| Key | Attribute |
| --- | --- |
| PK | `plan_term_id` |
| FK | `tariff_plan_id` |
|  | `name` |
|  | `number_of_months` |
|  | `price_amount` |
|  | `currency_code` |

### Acquisition Channel

| Key | Attribute |
| --- | --- |
| PK | `acquisition_channel_id` |
|  | `channel_code` |
|  | `channel_name` |

### Voucher

| Key | Attribute |
| --- | --- |
| PK | `voucher_id` |
|  | `code` |
| FK | `partner_id` |
| FK | `lead_id` |
|  | `issued_at` |
|  | `expire_at` |
|  | `sale_price` |
|  | `status` |

### Partner

| Key | Attribute |
| --- | --- |
| PK | `partner_id` |
|  | `name` |
|  | `partner_type` |
|  | `chain_name` |
| FK | `geo_id` |
|  | `address_line` |

### Referrer

| Key | Attribute |
| --- | --- |
| PK | `referrer_customer_id` |
|  | `full_name` |
|  | `registered_at` |
| FK | `home_geo_id` |

Full dimension catalog: [00_dimensions.md](00_dimensions.md).

Back to [README](README.md).
