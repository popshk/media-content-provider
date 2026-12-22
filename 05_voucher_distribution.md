# Voucher Distribution

- Department: Marketing
- Fact type: Transaction
- Grain: 1 row = 1 gift voucher sold at a partner point
- Measures: voucher_cnt; sale_amount

```mermaid
flowchart TB
    Voucher_Distribution["Voucher Distribution<br/>voucher_distribution_id PK<br/>date_id DD<br/>geo_id FK<br/>partner_id FK<br/>voucher_id FK<br/>lead_id FK<br/>acquisition_channel_id FK<br/>voucher_cnt<br/>sale_amount"]
    Date["Date<br/>date_id PK<br/>full_date<br/>day_of_month"]
    Date --> Voucher_Distribution
    Geography["Geography<br/>geo_id PK<br/>country<br/>region"]
    Geography --> Voucher_Distribution
    Partner["Partner<br/>partner_id PK<br/>name<br/>partner_type"]
    Partner --> Voucher_Distribution
    Voucher["Voucher<br/>voucher_id PK<br/>code<br/>partner_id FK"]
    Voucher --> Voucher_Distribution
    Lead["Lead<br/>lead_id PK<br/>telephone_number<br/>sex"]
    Lead --> Voucher_Distribution
    Acquisition_Channel["Acquisition Channel<br/>acquisition_channel_id PK<br/>channel_code<br/>channel_name"]
    Acquisition_Channel --> Voucher_Distribution
```

## Fact attributes

| Key | Attribute |
| --- | --- |
| PK | `voucher_distribution_id` |
| DD | `date_id` |
| FK | `geo_id` |
| FK | `partner_id` |
| FK | `voucher_id` |
| FK | `lead_id` |
| FK | `acquisition_channel_id` |
|  | `voucher_cnt` |
|  | `sale_amount` |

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
