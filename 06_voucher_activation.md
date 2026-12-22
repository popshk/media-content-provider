# Voucher Activation

- Department: Marketing
- Fact type: Transaction
- Grain: 1 row = 1 voucher activation by a customer
- Measures: activated_cnt; days_sale_to_activation

```mermaid
flowchart TB
    Voucher_Activation["Voucher Activation<br/>voucher_activation_id PK<br/>date_id DD<br/>customer_id FK<br/>geo_id FK<br/>partner_id FK<br/>voucher_id FK<br/>lead_id FK<br/>acquisition_channel_id FK<br/>activated_cnt<br/>days_sale_to_activation"]
    Date["Date<br/>date_id PK<br/>full_date<br/>day_of_month"]
    Date --> Voucher_Activation
    Customer["Customer<br/>customer_id PK<br/>email<br/>phone"]
    Customer --> Voucher_Activation
    Geography["Geography<br/>geo_id PK<br/>country<br/>region"]
    Geography --> Voucher_Activation
    Partner["Partner<br/>partner_id PK<br/>name<br/>partner_type"]
    Partner --> Voucher_Activation
    Voucher["Voucher<br/>voucher_id PK<br/>code<br/>partner_id FK"]
    Voucher --> Voucher_Activation
    Lead["Lead<br/>lead_id PK<br/>telephone_number<br/>sex"]
    Lead --> Voucher_Activation
    Acquisition_Channel["Acquisition Channel<br/>acquisition_channel_id PK<br/>channel_code<br/>channel_name"]
    Acquisition_Channel --> Voucher_Activation
```

## Fact attributes

| Key | Attribute |
| --- | --- |
| PK | `voucher_activation_id` |
| DD | `date_id` |
| FK | `customer_id` |
| FK | `geo_id` |
| FK | `partner_id` |
| FK | `voucher_id` |
| FK | `lead_id` |
| FK | `acquisition_channel_id` |
|  | `activated_cnt` |
|  | `days_sale_to_activation` |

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

### Lead

| Key | Attribute |
| --- | --- |
| PK | `lead_id` |
|  | `telephone_number` |
|  | `sex` |
|  | `age` |
|  | `city` |
| FK | `geo_id` |

### Acquisition Channel

| Key | Attribute |
| --- | --- |
| PK | `acquisition_channel_id` |
|  | `channel_code` |
|  | `channel_name` |

Full dimension catalog: [00_dimensions.md](00_dimensions.md).

Back to [README](README.md).
