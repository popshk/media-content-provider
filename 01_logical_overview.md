# Логічна модель: огляд

Загальна блок-схема сутностей Media Content Provider. Деталізація — в окремих файлах:

- [02_subscription_schema.md](02_subscription_schema.md) — користувач, профіль, пристрій, тариф, підписка
- [03_content_schema.md](03_content_schema.md) — контент, перегляд, покупка/оренда, правовласник
- [04_voucher_store_schema.md](04_voucher_store_schema.md) — ваучери, точки продажу, магазини ТВ
- [05_referral_schema.md](05_referral_schema.md) — акція «Приведи друга» і бонуси
- [06_geography_schema.md](06_geography_schema.md) — країна, географія, демографія регіону

```mermaid
flowchart TB
    subgraph Customer["Клієнт"]
        User["User<br/>користувач підписки"]
        Profile["Profile<br/>сімейний профіль"]
        Device["Device<br/>пристрій, ліміт 5"]
    end

    subgraph Offer["Пропозиція"]
        Tariff["Tariff<br/>тип підписки"]
        TariffTerm["Tariff_Term_Price<br/>строк 1/3/12/24 і ціна"]
        Content["Content<br/>канал, фільм, шоу"]
        Rights["Rights_Holder<br/>правовласник"]
    end

    subgraph Sales["Продажі підписки"]
        Subscription["Subscription<br/>оформлена підписка"]
        SubEvent["Subscription_Event<br/>renew / upgrade / expire"]
    end

    subgraph Usage["Споживання"]
        Viewing["Viewing_Session<br/>сесія перегляду"]
        Order["Content_Order<br/>покупка або оренда"]
    end

    subgraph Acquisition["Залучення"]
        Voucher["Voucher<br/>подарунковий ваучер"]
        DistPoint["Distribution_Point<br/>точка продажу ваучера"]
        Store["TV_Store<br/>магазин телевізорів"]
        Referral["Referral<br/>приведи друга"]
        Bonus["Bonus_Transaction<br/>50 грн / 5 грн"]
    end

    subgraph Geo["Географія"]
        Country["Country"]
        Geography["Geography<br/>країна, регіон, місто"]
        Demo["Region_Demographics<br/>відкриті дані"]
    end

    User --> Profile
    User --> Device
    User --> Subscription
    User --> Referral
    User --> Bonus
    User --> Order

    Tariff --> TariffTerm
    Tariff --> Content
    Content --> Rights
    Subscription --> Tariff
    Subscription --> SubEvent
    Subscription --> User

    Profile --> Viewing
    Device --> Viewing
    Content --> Viewing
    Geography --> Viewing

    Profile --> Order
    Content --> Order

    DistPoint --> Voucher
    Voucher --> User
    Voucher --> Subscription
    Store --> Subscription

    Country --> Geography
    Geography --> Demo
    Geography --> User
    Geography --> Profile
```
