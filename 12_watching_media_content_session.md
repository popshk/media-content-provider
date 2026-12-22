# Watching Media Content Session

- Department: Media Product
- Fact type: Transaction
- Grain: 1 row = 1 viewing session of one profile on one device for one content item
- Measures: watch_duration_sec; session_cnt; completed_flag

```mermaid
flowchart TB
    Watching_Media_Content_Session["Watching Media Content Session<br/>session_id PK<br/>date_id DD<br/>time_id DD<br/>customer_id FK<br/>profile_id FK<br/>geo_id FK<br/>tariff_plan_id FK<br/>media_content_id FK<br/>device_id FK<br/>demographic_group_id FK<br/>watch_duration_sec<br/>session_cnt<br/>completed_flag"]
    Date["Date<br/>date_id PK<br/>full_date<br/>day_of_month"]
    Date --> Watching_Media_Content_Session
    Time["Time<br/>time_id PK<br/>hour<br/>minute"]
    Time --> Watching_Media_Content_Session
    Customer["Customer<br/>customer_id PK<br/>email<br/>phone"]
    Customer --> Watching_Media_Content_Session
    Profile["Profile<br/>profile_id PK<br/>customer_id FK<br/>display_name"]
    Profile --> Watching_Media_Content_Session
    Geography["Geography<br/>geo_id PK<br/>country<br/>region"]
    Geography --> Watching_Media_Content_Session
    Tariff_Plan["Tariff Plan<br/>tariff_plan_id PK<br/>name<br/>tariff_level"]
    Tariff_Plan --> Watching_Media_Content_Session
    Media_Content["Media Content<br/>media_content_id PK<br/>name<br/>media_type"]
    Media_Content --> Watching_Media_Content_Session
    Device["Device<br/>device_id PK<br/>customer_id FK<br/>device_type"]
    Device --> Watching_Media_Content_Session
    Demographic_Group["Demographic Group<br/>demographic_group_id PK<br/>name<br/>age_from"]
    Demographic_Group --> Watching_Media_Content_Session
```

## Fact attributes

| Key | Attribute |
| --- | --- |
| PK | `session_id` |
| DD | `date_id` |
| DD | `time_id` |
| FK | `customer_id` |
| FK | `profile_id` |
| FK | `geo_id` |
| FK | `tariff_plan_id` |
| FK | `media_content_id` |
| FK | `device_id` |
| FK | `demographic_group_id` |
|  | `watch_duration_sec` |
|  | `session_cnt` |
|  | `completed_flag` |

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

### Tariff Plan

| Key | Attribute |
| --- | --- |
| PK | `tariff_plan_id` |
|  | `name` |
|  | `tariff_level` |
|  | `max_devices_allowed` |
|  | `description` |

### Media Content

| Key | Attribute |
| --- | --- |
| PK | `media_content_id` |
|  | `name` |
|  | `media_type` |
|  | `genre` |
|  | `release_year` |
|  | `time_length` |
| FK | `rights_owner_id` |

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

### Demographic Group

| Key | Attribute |
| --- | --- |
| PK | `demographic_group_id` |
|  | `name` |
|  | `age_from` |
|  | `age_to` |
|  | `sex` |

Full dimension catalog: [00_dimensions.md](00_dimensions.md).

Back to [README](README.md).
