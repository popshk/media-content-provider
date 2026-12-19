# Схема ваучерів і магазинів ТВ

Ваучер продається за 1 грн у точці розповсюдження. Покупець залишає телефон, стать, вік і місце проживання. Після активації ваучер можна конвертувати в підписку. Окремий канал залучення — подарункова 3-місячна підписка при покупці телевізора.

```mermaid
flowchart LR
    DistPoint["Distribution_Point<br/>distribution_point_id PK<br/>point_name<br/>partner_name<br/>geography_id FK<br/>point_type"]

    Voucher["Voucher<br/>voucher_id PK<br/>voucher_code<br/>distribution_point_id FK<br/>sold_at<br/>sale_price<br/>buyer_phone<br/>buyer_gender<br/>buyer_age<br/>buyer_geography_id FK<br/>activated_at<br/>activated_user_id FK<br/>converted_subscription_id FK<br/>status"]

    User["User<br/>user_id PK<br/>email<br/>phone<br/>registered_at"]

    Subscription["Subscription<br/>subscription_id PK<br/>user_id FK<br/>tariff_id FK<br/>duration_months<br/>acquisition_channel<br/>voucher_id FK<br/>store_id FK"]

    Store["TV_Store<br/>store_id PK<br/>store_name<br/>chain_name<br/>geography_id FK<br/>partner_code"]

    Geography["Geography<br/>geography_id PK<br/>country_code<br/>region_name<br/>city_name"]

    DistPoint -->|1:N продані ваучери| Voucher
    Geography -->|місто точки| DistPoint
    Geography -->|місце проживання покупця| Voucher
    Voucher -->|активація| User
    Voucher -->|0..1 конвертація| Subscription
    User -->|1:N підписки| Subscription
    Store -->|1:N подарункові підписки| Subscription
    Geography -->|місто магазину| Store
```

## Стани ваучера

```mermaid
flowchart LR
    Sold["sold<br/>продано за 1 грн"]
    Activated["activated<br/>активовано, пробний місяць"]
    Converted["converted<br/>конвертовано в підписку"]
    Expired["expired<br/>не активовано або не конвертовано"]

    Sold -->|activated_at| Activated
    Sold -->|строк минув| Expired
    Activated -->|converted_subscription_id| Converted
    Activated -->|пробний місяць минув| Expired
```

Метрики конверсії рахуються з одного рядка ваучера:

- `days_sale_to_activation = activated_at - sold_at`
- `days_activation_to_conversion = converted_at - activated_at`
