# Logical model: overview

Entity overview for Media Content Provider. Details are in separate files:

- [02_subscription_schema.md](02_subscription_schema.md) — user, profile, device, tariff, subscription
- [03_content_schema.md](03_content_schema.md) — content, viewing, purchase/rental, rights holder
- [04_voucher_store_schema.md](04_voucher_store_schema.md) — vouchers, distribution points, TV stores
- [05_referral_schema.md](05_referral_schema.md) — refer-a-friend and bonuses
- [06_geography_schema.md](06_geography_schema.md) — country, geography, region demographics

```mermaid
flowchart TB
    subgraph Customer["Customer"]
        User["User<br/>subscription holder"]
        Profile["Profile<br/>family profile"]
        Device["Device<br/>device, limit 5"]
    end

    subgraph Offer["Offer"]
        Tariff["Tariff<br/>subscription type"]
        TariffTerm["Tariff_Term_Price<br/>term 1/3/12/24 and price"]
        Content["Content<br/>channel, movie, show"]
        Rights["Rights_Holder<br/>rights holder"]
    end

    subgraph Sales["Subscription sales"]
        Subscription["Subscription<br/>issued subscription"]
        SubEvent["Subscription_Event<br/>renew / upgrade / expire"]
    end

    subgraph Usage["Usage"]
        Viewing["Viewing_Session<br/>viewing session"]
        Order["Content_Order<br/>purchase or rental"]
    end

    subgraph Acquisition["Acquisition"]
        Voucher["Voucher<br/>gift voucher"]
        DistPoint["Distribution_Point<br/>voucher sales point"]
        Store["TV_Store<br/>TV store"]
        Referral["Referral<br/>refer a friend"]
        Bonus["Bonus_Transaction<br/>50 UAH / 5 UAH"]
    end

    subgraph Geo["Geography"]
        Country["Country"]
        Geography["Geography<br/>country, region, city"]
        Demo["Region_Demographics<br/>open data"]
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
