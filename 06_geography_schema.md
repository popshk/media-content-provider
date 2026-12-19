# Geography schema

The company operates in Ukraine and other countries. Geography is needed for subscription statistics, regional coverage, and antifraud. Region demographics come from open sources and are compared with the number of acquired users.

```mermaid
flowchart TB
    Country["Country<br/>country_code PK<br/>country_name<br/>currency_code<br/>is_home_market"]

    Geography["Geography<br/>geography_id PK<br/>country_code FK<br/>region_name<br/>city_name<br/>geo_lat<br/>geo_lon"]

    Demo["Region_Demographics<br/>geography_id FK<br/>snapshot_date<br/>population<br/>age_group<br/>gender"]

    User["User<br/>user_id PK<br/>home_geography_id FK<br/>email<br/>phone"]

    Profile["Profile<br/>profile_id PK<br/>usual_geography_id FK<br/>age<br/>gender"]

    Viewing["Viewing_Session<br/>session_id PK<br/>geography_id FK<br/>profile_id FK<br/>start_ts / end_ts"]

    Store["TV_Store<br/>store_id PK<br/>geography_id FK<br/>store_name"]

    DistPoint["Distribution_Point<br/>distribution_point_id PK<br/>geography_id FK<br/>point_name"]

    Country -->|1:N regions and cities| Geography
    Geography -->|1:N demographic snapshots| Demo
    Geography -->|home geography| User
    Geography -->|profile usual city| Profile
    Geography -->|viewing location| Viewing
    Geography -->|store city| Store
    Geography -->|voucher point city| DistPoint
```

## Region coverage

```mermaid
flowchart LR
    Demo["Region_Demographics.population"]
    Users["active regional subscriptions<br/>at month start"]
    Coverage["coverage_pct =<br/>active_subscription_cnt / population"]

    Demo --> Coverage
    Users --> Coverage
```
