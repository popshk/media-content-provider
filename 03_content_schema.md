# Схема контенту і споживання

Підписка дає доступ до набору каналів і медіа. Фільми поза підпискою можна купити або взяти в оренду; правовласник отримує відсоток. Перегляд фіксується на рівні профілю, пристрою, геолокації і часу — цього достатньо і для продуктової аналітики, і для антифроду.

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

    Rights -->|1:N володіє| Content
    Tariff -->|N:M входить у тариф| TariffContent
    Content -->|N:M входить у тариф| TariffContent

    Profile -->|1:N сесії| Viewing
    Device -->|1:N сесії| Viewing
    Content -->|1:N перегляди| Viewing
    Geography -->|1:N геолокація сесії| Viewing

    User -->|1:N замовлення| Order
    Profile -->|1:N замовлення| Order
    Content -->|1:N покупка або оренда| Order
    Rights -.->|royalty_percent від paid_amount| Order
```

## Аналітика на цій схемі

- Найзатребуваніший контент: `SUM(watch_duration_sec)` по `Content`.
- Хто що дивиться: `Profile.age`, `Profile.gender`, `Device.device_type`, час доби з `start_ts`.
- Покупки й оренда з правовласником: `Content_Order` → `Content` → `Rights_Holder`.
- Антифрод: один `profile_id`, сесії що перетинаються в часі, різні `geography_id`.
