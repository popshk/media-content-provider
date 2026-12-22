# Media Content Purchase

- Department: Sales
- Fact type: Transaction
- Grain: 1 row = 1 purchase or rental of one movie outside the subscription
- Measures: order_cnt; paid_amount; royalty_amount; rental_duration_hours

```mermaid
flowchart TB
    Media_Content_Purchase["Media Content Purchase<br/>purchase_id PK<br/>date_id DD<br/>time_id DD<br/>customer_id FK<br/>profile_id FK<br/>geo_id FK<br/>tariff_plan_id FK<br/>media_content_id FK<br/>rights_owner_id FK<br/>device_id FK<br/>purchase_type<br/>order_cnt<br/>paid_amount<br/>royalty_amount<br/>rental_duration_hours"]
    Date["Date<br/>date_id PK<br/>full_date<br/>day_of_month"]
    Date --> Media_Content_Purchase
    Time["Time<br/>time_id PK<br/>hour<br/>minute"]
    Time --> Media_Content_Purchase
    Customer["Customer<br/>customer_id PK<br/>email<br/>phone"]
    Customer --> Media_Content_Purchase
    Profile["Profile<br/>profile_id PK<br/>customer_id FK<br/>display_name"]
    Profile --> Media_Content_Purchase
    Geography["Geography<br/>geo_id PK<br/>country<br/>region"]
    Geography --> Media_Content_Purchase
    Tariff_Plan["Tariff Plan<br/>tariff_plan_id PK<br/>name<br/>tariff_level"]
    Tariff_Plan --> Media_Content_Purchase
    Media_Content["Media Content<br/>media_content_id PK<br/>name<br/>media_type"]
    Media_Content --> Media_Content_Purchase
    Rights_Owner["Rights Owner<br/>rights_owner_id PK<br/>full_name<br/>interest_percent"]
    Rights_Owner --> Media_Content_Purchase
    Device["Device<br/>device_id PK<br/>customer_id FK<br/>device_type"]
    Device --> Media_Content_Purchase
```

## Fact attributes

| Key | Attribute |
| --- | --- |
| PK | `purchase_id` |
| DD | `date_id` |
| DD | `time_id` |
| FK | `customer_id` |
| FK | `profile_id` |
| FK | `geo_id` |
| FK | `tariff_plan_id` |
| FK | `media_content_id` |
| FK | `rights_owner_id` |
| FK | `device_id` |
|  | `purchase_type` |
|  | `order_cnt` |
|  | `paid_amount` |
|  | `royalty_amount` |
|  | `rental_duration_hours` |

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

### Rights Owner

| Key | Attribute |
| --- | --- |
| PK | `rights_owner_id` |
|  | `full_name` |
|  | `interest_percent` |
|  | `country` |
|  | `contact_email` |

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
