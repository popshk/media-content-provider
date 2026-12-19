# Content and usage schema

A subscription gives access to a set of channels and media. Movies outside the subscription can be purchased or rented; the rights holder receives a percentage. Viewing is recorded at profile, device, location, and time grain, which is enough for product analytics and antifraud.

```mermaid
flowchart TB
    Content["Content<br/>content_id PK<br/>content_type<br/>title<br/>genre<br/>release_year<br/>duration_min<br/>rights_holder_id FK"]

    Rights["Rights_Holder<br/>rights_holder_id PK<br/>holder_name<br/>royalty_percent<br/>country_code FK<br/>contact_email"]

    Tariff["Tariff<br/>tariff_id PK<br/>tariff_name<br/>tariff_level"]

    TariffContent["Tariff_Content<br/>tariff_id FK<br/>content_id FK<br/>included_from<br/>included_to"]

    Profile["Profile<br/>profile_id PK<br/>user_id FK<br/>age<br/>gender<br/>usual_geography_id FK"]

    Device["Device<br/>device_id PK<br/>device_type<br/>device_model<br/>os_name"]

    Geography["Geography<br/>geography_id PK<br/>country_code<br/>region_name<br/>city_name<br/>geo_lat / geo_lon"]

    Viewing["Viewing_Session<br/>session_id PK<br/>profile_id FK<br/>content_id FK<br/>device_id FK<br/>geography_id FK<br/>start_ts / end_ts<br/>watch_duration_sec"]

    Order["Content_Order<br/>order_id PK<br/>user_id FK<br/>profile_id FK<br/>content_id FK<br/>order_type<br/>ordered_at<br/>paid_amount<br/>royalty_amount<br/>rental_expires_at"]

    User["User<br/>user_id PK<br/>email<br/>phone"]

    Rights -->|1:N owns| Content
    Tariff -->|N:M included in tariff| TariffContent
    Content -->|N:M included in tariff| TariffContent

    Profile -->|1:N sessions| Viewing
    Device -->|1:N sessions| Viewing
    Content -->|1:N views| Viewing
    Geography -->|1:N session location| Viewing

    User -->|1:N orders| Order
    Profile -->|1:N orders| Order
    Content -->|1:N purchase or rental| Order
    Rights -.->|royalty_percent of paid_amount| Order
```

## Analytics on this schema

- Most demanded content: `SUM(watch_duration_sec)` by `Content`.
- Who watches what: `Profile.age`, `Profile.gender`, `Device.device_type`, time of day from `start_ts`.
- Purchases and rentals with the rights holder: `Content_Order` → `Content` → `Rights_Holder`.
- Antifraud: one `profile_id`, overlapping sessions, different `geography_id` values.
