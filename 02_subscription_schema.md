# Схема підписки

Користувач оформлює тариф на строк 1, 3, 12 або 24 місяці. Підписка має історію подій: оформлення, продовження, зміна тарифу, скасування, непродовження.

```mermaid
flowchart LR
    User["User<br/>user_id PK<br/>email<br/>phone<br/>registered_at<br/>home_geography_id FK<br/>bonus_balance<br/>referred_by_user_id FK"]

    Profile["Profile<br/>profile_id PK<br/>user_id FK<br/>profile_name<br/>is_family_default<br/>age<br/>gender<br/>usual_geography_id FK"]

    Device["Device<br/>device_id PK<br/>user_id FK<br/>device_type<br/>device_model<br/>os_name<br/>bound_at<br/>is_active"]

    Tariff["Tariff<br/>tariff_id PK<br/>tariff_name<br/>tariff_level<br/>max_devices<br/>description"]

    Term["Tariff_Term_Price<br/>tariff_term_price_id PK<br/>tariff_id FK<br/>duration_months<br/>price_amount<br/>currency_code<br/>valid_from / valid_to"]

    TariffContent["Tariff_Content<br/>tariff_id FK<br/>content_id FK<br/>included_from<br/>included_to"]

    Subscription["Subscription<br/>subscription_id PK<br/>user_id FK<br/>tariff_id FK<br/>duration_months<br/>start_date / end_date<br/>status<br/>acquisition_channel<br/>price_paid<br/>previous_subscription_id FK<br/>voucher_id FK<br/>store_id FK"]

    Event["Subscription_Event<br/>event_id PK<br/>subscription_id FK<br/>event_type<br/>event_at<br/>from_tariff_id FK<br/>to_tariff_id FK"]

    User -->|1:N профілі| Profile
    User -->|1:N до 5 активних| Device
    User -->|1:N підписки в часі| Subscription
    Tariff -->|1:N ціни строків| Term
    Tariff -->|N:M контент тарифу| TariffContent
    Subscription -->|N:1 тариф| Tariff
    Subscription -->|1:N історія| Event
    Subscription -->|попередня підписка| Subscription
```

## Зв'язки

| Від | До | Кардинальність | Зміст |
| --- | --- | --- | --- |
| User | Profile | 1:N | За замовчуванням є «Сімейний профіль», можна додати профілі членів сім'ї |
| User | Device | 1:N | Підписку можна прив'язати максимум до 5 активних пристроїв |
| User | Subscription | 1:N | Користувач оформлює підписки на різні строки |
| Tariff | Tariff_Term_Price | 1:N | Один тариф має окрему ціну для 1, 3, 12, 24 місяців |
| Tariff | Content | N:M | Набір каналів і медіа тарифу зберігається в `Tariff_Content` |
| Subscription | Subscription_Event | 1:N | Події потрібні для аналізу переходів між тарифами і непродовження |
