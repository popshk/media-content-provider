# Geo Fraud Detection

- Department: Fraud Detection
- Fact type: Transaction
- Grain: 1 row = 1 profile in one time window, with session geography and device counts
- Measures: distinct_device_cnt; distinct_geo_cnt; overlapping_session_flag

```mermaid
flowchart TB
    Geo_Fraud_Detection["Geo Fraud Detection<br/>geo_fraud_id PK<br/>date_id DD<br/>time_id DD<br/>customer_id FK<br/>profile_id FK<br/>geo_id FK<br/>device_id FK<br/>distinct_device_cnt<br/>distinct_geo_cnt<br/>overlapping_session_flag"]
    Date["Date<br/>date_id PK<br/>full_date<br/>day_of_month"]
    Date --> Geo_Fraud_Detection
    Time["Time<br/>time_id PK<br/>hour<br/>minute"]
    Time --> Geo_Fraud_Detection
    Customer["Customer<br/>customer_id PK<br/>email<br/>phone"]
    Customer --> Geo_Fraud_Detection
    Profile["Profile<br/>profile_id PK<br/>customer_id FK<br/>display_name"]
    Profile --> Geo_Fraud_Detection
    Geography["Geography<br/>geo_id PK<br/>country<br/>region"]
    Geography --> Geo_Fraud_Detection
    Device["Device<br/>device_id PK<br/>customer_id FK<br/>device_type"]
    Device --> Geo_Fraud_Detection
```

## Fact attributes

| Key | Attribute |
| --- | --- |
| PK | `geo_fraud_id` |
| DD | `date_id` |
| DD | `time_id` |
| FK | `customer_id` |
| FK | `profile_id` |
| FK | `geo_id` |
| FK | `device_id` |
|  | `distinct_device_cnt` |
|  | `distinct_geo_cnt` |
|  | `overlapping_session_flag` |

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

### Time

| Key | Attribute |
| --- | --- |
| PK | `time_id` |
|  | `hour` |
|  | `minute` |
|  | `day_period` |
|  | `is_prime_time` |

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

### Profile

| Key | Attribute |
| --- | --- |
| PK | `profile_id` |
| FK | `customer_id` |
|  | `display_name` |
|  | `is_family_default` |
|  | `age` |
|  | `sex` |
| FK | `usual_geo_id` |

### Geography

| Key | Attribute |
| --- | --- |
| PK | `geo_id` |
|  | `country` |
|  | `region` |
|  | `city` |
|  | `geo_lat` |
|  | `geo_lon` |

### Device

| Key | Attribute |
| --- | --- |
| PK | `device_id` |
| FK | `customer_id` |
|  | `device_type` |
|  | `device_model` |
|  | `os` |
|  | `app_version` |
|  | `bound_at` |
|  | `latest_used_at` |
|  | `is_active` |

Full dimension catalog: [00_dimensions.md](00_dimensions.md).

Back to [README](README.md).
