# Subscription schema

A user buys a tariff for 1, 3, 12, or 24 months. A subscription keeps event history: start, renewal, tariff change, cancellation, and non-renewal.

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

    User -->|1:N profiles| Profile
    User -->|1:N up to 5 active| Device
    User -->|1:N subscriptions over time| Subscription
    Tariff -->|1:N term prices| Term
    Tariff -->|N:M tariff content| TariffContent
    Subscription -->|N:1 tariff| Tariff
    Subscription -->|1:N history| Event
    Subscription -->|previous subscription| Subscription
```

## Relationships

| From | To | Cardinality | Meaning |
| --- | --- | --- | --- |
| User | Profile | 1:N | A Family profile exists by default; family members can be added |
| User | Device | 1:N | A subscription can be bound to at most 5 active devices |
| User | Subscription | 1:N | A user can buy subscriptions for different terms |
| Tariff | Tariff_Term_Price | 1:N | One tariff has a separate price for 1, 3, 12, and 24 months |
| Tariff | Content | N:M | Tariff channels and media are stored in `Tariff_Content` |
| Subscription | Subscription_Event | 1:N | Events are needed to analyze tariff changes and non-renewal |
