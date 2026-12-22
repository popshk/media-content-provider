# Referral Link

- Department: Marketing
- Fact type: Transaction
- Grain: 1 row = 1 referral relationship between a referrer and a referred customer
- Measures: referred_customer_cnt; hierarchy_depth

```mermaid
flowchart TB
    Referral_Link["Referral Link<br/>referral_link_id PK<br/>date_id DD<br/>customer_id FK<br/>referrer_customer_id FK<br/>geo_id FK<br/>acquisition_channel_id FK<br/>hierarchy_path<br/>referred_customer_cnt<br/>hierarchy_depth"]
    Date["Date<br/>date_id PK<br/>full_date<br/>day_of_month"]
    Date --> Referral_Link
    Customer["Customer<br/>customer_id PK<br/>email<br/>phone"]
    Customer --> Referral_Link
    Referrer["Referrer<br/>referrer_customer_id PK<br/>full_name<br/>registered_at"]
    Referrer --> Referral_Link
    Geography["Geography<br/>geo_id PK<br/>country<br/>region"]
    Geography --> Referral_Link
    Acquisition_Channel["Acquisition Channel<br/>acquisition_channel_id PK<br/>channel_code<br/>channel_name"]
    Acquisition_Channel --> Referral_Link
```

## Fact attributes

| Key | Attribute |
| --- | --- |
| PK | `referral_link_id` |
| DD | `date_id` |
| FK | `customer_id` |
| FK | `referrer_customer_id` |
| FK | `geo_id` |
| FK | `acquisition_channel_id` |
|  | `hierarchy_path` |
|  | `referred_customer_cnt` |
|  | `hierarchy_depth` |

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

### Referrer

| Key | Attribute |
| --- | --- |
| PK | `referrer_customer_id` |
|  | `full_name` |
|  | `registered_at` |
| FK | `home_geo_id` |

### Geography

| Key | Attribute |
| --- | --- |
| PK | `geo_id` |
|  | `country` |
|  | `region` |
|  | `city` |
|  | `geo_lat` |
|  | `geo_lon` |

### Acquisition Channel

| Key | Attribute |
| --- | --- |
| PK | `acquisition_channel_id` |
|  | `channel_code` |
|  | `channel_name` |

Full dimension catalog: [00_dimensions.md](00_dimensions.md).

Back to [README](README.md).
