# Subscription Transition

- Department: Sales
- Fact type: Transaction
- Grain: 1 row = 1 tariff upgrade, downgrade, cancellation, or non-renewal
- Measures: transition_cnt; paid_amount; duration_months

```mermaid
flowchart TB
    Subscription_Transition["Subscription Transition<br/>transition_id PK<br/>date_id DD<br/>customer_id FK<br/>geo_id FK<br/>from_tariff_plan_id FK<br/>to_tariff_plan_id FK<br/>plan_term_id FK<br/>acquisition_channel_id FK<br/>transition_type<br/>cancellation_reason<br/>transition_cnt<br/>paid_amount<br/>duration_months"]
    Date["Date<br/>date_id PK<br/>full_date<br/>day_of_month"]
    Date --> Subscription_Transition
    Customer["Customer<br/>customer_id PK<br/>email<br/>phone"]
    Customer --> Subscription_Transition
    Geography["Geography<br/>geo_id PK<br/>country<br/>region"]
    Geography --> Subscription_Transition
    Tariff_Plan["Tariff Plan<br/>tariff_plan_id PK<br/>name<br/>tariff_level"]
    Tariff_Plan --> Subscription_Transition
    Plan_Term["Plan Term<br/>plan_term_id PK<br/>tariff_plan_id FK<br/>name"]
    Plan_Term --> Subscription_Transition
    Acquisition_Channel["Acquisition Channel<br/>acquisition_channel_id PK<br/>channel_code<br/>channel_name"]
    Acquisition_Channel --> Subscription_Transition
```

## Fact attributes

| Key | Attribute |
| --- | --- |
| PK | `transition_id` |
| DD | `date_id` |
| FK | `customer_id` |
| FK | `geo_id` |
| FK | `from_tariff_plan_id` |
| FK | `to_tariff_plan_id` |
| FK | `plan_term_id` |
| FK | `acquisition_channel_id` |
|  | `transition_type` |
|  | `cancellation_reason` |
|  | `transition_cnt` |
|  | `paid_amount` |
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

Full dimension catalog: [00_dimensions.md](00_dimensions.md).

Back to [README](README.md).
