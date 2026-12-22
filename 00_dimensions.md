# Dimensions

Conformed dimensions used by the star schemas. GitHub renders the diagram below.

```mermaid
flowchart TB
    Date["Date<br/>date_id PK<br/>full_date<br/>day_of_month<br/>month<br/>quarter<br/>year<br/>is_month_start"]
    Time["Time<br/>time_id PK<br/>hour<br/>minute<br/>day_period<br/>is_prime_time"]
    Customer["Customer<br/>customer_id PK<br/>email<br/>phone<br/>full_name<br/>registered_at<br/>age<br/>home_geo_id FK<br/>bonus_balance<br/>referred_by_customer_id FK"]
    Profile["Profile<br/>profile_id PK<br/>customer_id FK<br/>display_name<br/>is_family_default<br/>age<br/>sex<br/>usual_geo_id FK"]
    Device["Device<br/>device_id PK<br/>customer_id FK<br/>device_type<br/>device_model<br/>os<br/>app_version<br/>bound_at<br/>latest_used_at<br/>is_active"]
    Geography["Geography<br/>geo_id PK<br/>country<br/>region<br/>city<br/>geo_lat<br/>geo_lon"]
    Tariff_Plan["Tariff Plan<br/>tariff_plan_id PK<br/>name<br/>tariff_level<br/>max_devices_allowed<br/>description"]
    Plan_Term["Plan Term<br/>plan_term_id PK<br/>tariff_plan_id FK<br/>name<br/>number_of_months<br/>price_amount<br/>currency_code"]
    Media_Content["Media Content<br/>media_content_id PK<br/>name<br/>media_type<br/>genre<br/>release_year<br/>time_length<br/>rights_owner_id FK"]
    Rights_Owner["Rights Owner<br/>rights_owner_id PK<br/>full_name<br/>interest_percent<br/>country<br/>contact_email"]
    Tariff_Content["Tariff Content<br/>tariff_content_id PK<br/>tariff_plan_id FK<br/>media_content_id FK<br/>included_from<br/>included_to"]
    Partner["Partner<br/>partner_id PK<br/>name<br/>partner_type<br/>chain_name<br/>geo_id FK<br/>address_line"]
    Voucher["Voucher<br/>voucher_id PK<br/>code<br/>partner_id FK<br/>lead_id FK<br/>issued_at<br/>expire_at<br/>sale_price<br/>status"]
    Lead["Lead<br/>lead_id PK<br/>telephone_number<br/>sex<br/>age<br/>city<br/>geo_id FK"]
    Demographic_Group["Demographic Group<br/>demographic_group_id PK<br/>name<br/>age_from<br/>age_to<br/>sex"]
    Acquisition_Channel["Acquisition Channel<br/>acquisition_channel_id PK<br/>channel_code<br/>channel_name"]
    Referrer["Referrer<br/>referrer_customer_id PK<br/>full_name<br/>registered_at<br/>home_geo_id FK"]
    Profile --> Customer
    Device --> Customer
    Plan_Term --> Tariff_Plan
    Media_Content --> Rights_Owner
    Tariff_Content --> Tariff_Plan
    Tariff_Content --> Media_Content
    Voucher --> Partner
    Voucher --> Lead
    Partner --> Geography
    Lead --> Geography
    Customer --> Geography
    Referrer --> Customer
```

## Date

| Key | Attribute |
| --- | --- |
| PK | `date_id` |
|  | `full_date` |
|  | `day_of_month` |
|  | `month` |
|  | `quarter` |
|  | `year` |
|  | `is_month_start` |

## Time

| Key | Attribute |
| --- | --- |
| PK | `time_id` |
|  | `hour` |
|  | `minute` |
|  | `day_period` |
|  | `is_prime_time` |

## Customer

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

## Profile

| Key | Attribute |
| --- | --- |
| PK | `profile_id` |
| FK | `customer_id` |
|  | `display_name` |
|  | `is_family_default` |
|  | `age` |
|  | `sex` |
| FK | `usual_geo_id` |

## Device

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

## Geography

| Key | Attribute |
| --- | --- |
| PK | `geo_id` |
|  | `country` |
|  | `region` |
|  | `city` |
|  | `geo_lat` |
|  | `geo_lon` |

## Tariff Plan

| Key | Attribute |
| --- | --- |
| PK | `tariff_plan_id` |
|  | `name` |
|  | `tariff_level` |
|  | `max_devices_allowed` |
|  | `description` |

## Plan Term

| Key | Attribute |
| --- | --- |
| PK | `plan_term_id` |
| FK | `tariff_plan_id` |
|  | `name` |
|  | `number_of_months` |
|  | `price_amount` |
|  | `currency_code` |

## Media Content

| Key | Attribute |
| --- | --- |
| PK | `media_content_id` |
|  | `name` |
|  | `media_type` |
|  | `genre` |
|  | `release_year` |
|  | `time_length` |
| FK | `rights_owner_id` |

## Rights Owner

| Key | Attribute |
| --- | --- |
| PK | `rights_owner_id` |
|  | `full_name` |
|  | `interest_percent` |
|  | `country` |
|  | `contact_email` |

## Tariff Content

| Key | Attribute |
| --- | --- |
| PK | `tariff_content_id` |
| FK | `tariff_plan_id` |
| FK | `media_content_id` |
|  | `included_from` |
|  | `included_to` |

## Partner

| Key | Attribute |
| --- | --- |
| PK | `partner_id` |
|  | `name` |
|  | `partner_type` |
|  | `chain_name` |
| FK | `geo_id` |
|  | `address_line` |

## Voucher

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

## Lead

| Key | Attribute |
| --- | --- |
| PK | `lead_id` |
|  | `telephone_number` |
|  | `sex` |
|  | `age` |
|  | `city` |
| FK | `geo_id` |

## Demographic Group

| Key | Attribute |
| --- | --- |
| PK | `demographic_group_id` |
|  | `name` |
|  | `age_from` |
|  | `age_to` |
|  | `sex` |

## Acquisition Channel

| Key | Attribute |
| --- | --- |
| PK | `acquisition_channel_id` |
|  | `channel_code` |
|  | `channel_name` |

## Referrer

| Key | Attribute |
| --- | --- |
| PK | `referrer_customer_id` |
|  | `full_name` |
|  | `registered_at` |
| FK | `home_geo_id` |
