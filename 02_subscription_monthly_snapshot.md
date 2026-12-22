# Subscription Monthly Snapshot

- Department: Sales
- Fact type: Periodic snapshot
- Grain: 1 row = 1 subscription at the start of a calendar month
- Measures: active_subscription_cnt; mrr_amount; remaining_days; month_watch_hours

```mermaid
flowchart TB
    Subscription_Monthly_Snapshot["Subscription Monthly Snapshot<br/>monthly_snapshot_id PK<br/>date_id DD<br/>customer_id FK<br/>geo_id FK<br/>tariff_plan_id FK<br/>plan_term_id FK<br/>acquisition_channel_id FK<br/>voucher_id FK<br/>partner_id FK<br/>active_subscription_cnt<br/>mrr_amount<br/>remaining_days<br/>month_watch_hours"]
    Date["Date<br/>date_id PK<br/>full_date<br/>day_of_month"]
    Date --> Subscription_Monthly_Snapshot
    Customer["Customer<br/>customer_id PK<br/>email<br/>phone"]
    Customer --> Subscription_Monthly_Snapshot
    Geography["Geography<br/>geo_id PK<br/>country<br/>region"]
    Geography --> Subscription_Monthly_Snapshot
    Tariff_Plan["Tariff Plan<br/>tariff_plan_id PK<br/>name<br/>tariff_level"]
    Tariff_Plan --> Subscription_Monthly_Snapshot
    Plan_Term["Plan Term<br/>plan_term_id PK<br/>tariff_plan_id FK<br/>name"]
    Plan_Term --> Subscription_Monthly_Snapshot
    Acquisition_Channel["Acquisition Channel<br/>acquisition_channel_id PK<br/>channel_code<br/>channel_name"]
    Acquisition_Channel --> Subscription_Monthly_Snapshot
    Voucher["Voucher<br/>voucher_id PK<br/>code<br/>partner_id FK"]
    Voucher --> Subscription_Monthly_Snapshot
    Partner["Partner<br/>partner_id PK<br/>name<br/>partner_type"]
    Partner --> Subscription_Monthly_Snapshot
```

## Fact attributes

| Key | Attribute |
| --- | --- |
| PK | `monthly_snapshot_id` |
| DD | `date_id` |
| FK | `customer_id` |
| FK | `geo_id` |
| FK | `tariff_plan_id` |
| FK | `plan_term_id` |
| FK | `acquisition_channel_id` |
| FK | `voucher_id` |
| FK | `partner_id` |
|  | `active_subscription_cnt` |
|  | `mrr_amount` |
|  | `remaining_days` |
|  | `month_watch_hours` |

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

Full dimension catalog: [00_dimensions.md](00_dimensions.md).

Back to [README](README.md).
