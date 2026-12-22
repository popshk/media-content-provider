# Partner Gift Subscription

- Department: Marketing
- Fact type: Transaction
- Grain: 1 row = 1 promotional 3-month subscription issued with a partner TV purchase
- Measures: gift_subscription_cnt; gift_duration_months

```mermaid
flowchart TB
    Partner_Gift_Subscription["Partner Gift Subscription<br/>gift_subscription_id PK<br/>date_id DD<br/>customer_id FK<br/>geo_id FK<br/>tariff_plan_id FK<br/>plan_term_id FK<br/>partner_id FK<br/>acquisition_channel_id FK<br/>gift_subscription_cnt<br/>gift_duration_months"]
    Date["Date<br/>date_id PK<br/>full_date<br/>day_of_month"]
    Date --> Partner_Gift_Subscription
    Customer["Customer<br/>customer_id PK<br/>email<br/>phone"]
    Customer --> Partner_Gift_Subscription
    Geography["Geography<br/>geo_id PK<br/>country<br/>region"]
    Geography --> Partner_Gift_Subscription
    Tariff_Plan["Tariff Plan<br/>tariff_plan_id PK<br/>name<br/>tariff_level"]
    Tariff_Plan --> Partner_Gift_Subscription
    Plan_Term["Plan Term<br/>plan_term_id PK<br/>tariff_plan_id FK<br/>name"]
    Plan_Term --> Partner_Gift_Subscription
    Partner["Partner<br/>partner_id PK<br/>name<br/>partner_type"]
    Partner --> Partner_Gift_Subscription
    Acquisition_Channel["Acquisition Channel<br/>acquisition_channel_id PK<br/>channel_code<br/>channel_name"]
    Acquisition_Channel --> Partner_Gift_Subscription
```

## Fact attributes

| Key | Attribute |
| --- | --- |
| PK | `gift_subscription_id` |
| DD | `date_id` |
| FK | `customer_id` |
| FK | `geo_id` |
| FK | `tariff_plan_id` |
| FK | `plan_term_id` |
| FK | `partner_id` |
| FK | `acquisition_channel_id` |
|  | `gift_subscription_cnt` |
|  | `gift_duration_months` |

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

### Partner

| Key | Attribute |
| --- | --- |
| PK | `partner_id` |
|  | `name` |
|  | `partner_type` |
|  | `chain_name` |
| FK | `geo_id` |
|  | `address_line` |

### Acquisition Channel

| Key | Attribute |
| --- | --- |
| PK | `acquisition_channel_id` |
|  | `channel_code` |
|  | `channel_name` |

Full dimension catalog: [00_dimensions.md](00_dimensions.md).

Back to [README](README.md).
