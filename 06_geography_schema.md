# Схема географії

Компанія працює в Україні та інших країнах. Географія потрібна для статистики підписок, охоплення регіонів і антифроду. Демографія регіону береться з відкритих джерел і порівнюється з кількістю залучених користувачів.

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

    Country -->|1:N регіони і міста| Geography
    Geography -->|1:N демографічні зрізи| Demo
    Geography -->|домашня географія| User
    Geography -->|звичне місто профілю| Profile
    Geography -->|геолокація перегляду| Viewing
    Geography -->|місто магазину| Store
    Geography -->|місто точки ваучерів| DistPoint
```

## Охоплення регіону

```mermaid
flowchart LR
    Demo["Region_Demographics.population"]
    Users["активні підписки регіону<br/>на початок місяця"]
    Coverage["coverage_pct =<br/>active_subscription_cnt / population"]

    Demo --> Coverage
    Users --> Coverage
```
