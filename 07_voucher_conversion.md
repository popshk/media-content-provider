# Voucher To Subscription Conversion

- Department: Marketing
- Fact type: Transaction
- Grain: 1 row = 1 conversion of an activated voucher into a paid subscription
- Measures: converted_cnt; days_activation_to_conversion; paid_amount

```mermaid
flowchart TB
    Voucher_To_Subscription_Conversion["Voucher To Subscription Conversion<br/>voucher_conversion_id PK<br/>date_id DD<br/>customer_id FK<br/>geo_id FK<br/>tariff_plan_id FK<br/>plan_term_id FK<br/>partner_id FK<br/>voucher_id FK<br/>acquisition_channel_id FK<br/>converted_cnt<br/>days_activation_to_conversion<br/>paid_amount"]
    Date["Date<br/>date_id PK<br/>full_date<br/>day_of_month"]
    Date --> Voucher_To_Subscription_Conversion
    Customer["Customer<br/>customer_id PK<br/>email<br/>phone"]
    Customer --> Voucher_To_Subscription_Conversion
    Geography["Geography<br/>geo_id PK<br/>country<br/>region"]
    Geography --> Voucher_To_Subscription_Conversion
    Tariff_Plan["Tariff Plan<br/>tariff_plan_id PK<br/>name<br/>tariff_level"]
    Tariff_Plan --> Voucher_To_Subscription_Conversion
    Plan_Term["Plan Term<br/>plan_term_id PK<br/>tariff_plan_id FK<br/>name"]
    Plan_Term --> Voucher_To_Subscription_Conversion
    Partner["Partner<br/>partner_id PK<br/>name<br/>partner_type"]
    Partner --> Voucher_To_Subscription_Conversion
    Voucher["Voucher<br/>voucher_id PK<br/>code<br/>partner_id FK"]
    Voucher --> Voucher_To_Subscription_Conversion
    Acquisition_Channel["Acquisition Channel<br/>acquisition_channel_id PK<br/>channel_code<br/>channel_name"]
    Acquisition_Channel --> Voucher_To_Subscription_Conversion
```

## Fact attributes

| Key | Attribute |
| --- | --- |
| PK | `voucher_conversion_id` |
| DD | `date_id` |
| FK | `customer_id` |
| FK | `geo_id` |
| FK | `tariff_plan_id` |
| FK | `plan_term_id` |
| FK | `partner_id` |
| FK | `voucher_id` |
| FK | `acquisition_channel_id` |
|  | `converted_cnt` |
|  | `days_activation_to_conversion` |
|  | `paid_amount` |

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

### Acquisition Channel

| Key | Attribute |
| --- | --- |
| PK | `acquisition_channel_id` |
|  | `channel_code` |
|  | `channel_name` |

Full dimension catalog: [00_dimensions.md](00_dimensions.md).

Back to [README](README.md).
