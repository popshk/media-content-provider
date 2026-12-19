# Схема «Приведи друга»

Акція працює як піраміда. За прямого друга користувач отримує 50 грн. За кожного похідного друга на будь-якій глибині — 5 грн. Прямий зв'язок зберігається в `Referral`, уся ієрархія — в closure table `Referral_Closure`.

```mermaid
flowchart TB
    Referrer["User<br/>referrer<br/>user_id PK<br/>email<br/>bonus_balance<br/>referred_by_user_id FK"]

    Referee["User<br/>referee<br/>user_id PK<br/>email<br/>registered_at<br/>referred_by_user_id FK"]

    Referral["Referral<br/>referral_id PK<br/>referrer_user_id FK<br/>referee_user_id FK<br/>referred_at<br/>referee_subscription_id FK"]

    Closure["Referral_Closure<br/>ancestor_user_id FK<br/>descendant_user_id FK<br/>depth"]

    Subscription["Subscription<br/>subscription_id PK<br/>user_id FK<br/>tariff_id FK<br/>start_date<br/>acquisition_channel"]

    Bonus["Bonus_Transaction<br/>bonus_txn_id PK<br/>user_id FK<br/>referral_id FK<br/>amount<br/>hierarchy_depth<br/>accrued_at"]

    Referrer -->|1:N привів| Referral
    Referee -->|1:1 кого привели| Referral
    Referee -->|оформив підписку| Subscription
    Referral -->|підстава нарахування| Bonus
    Referrer -->|отримує бонус| Bonus
    Referrer -->|предок| Closure
    Referee -->|нащадок| Closure
    Closure -.->|depth = 1 → 50 грн<br/>depth ≥ 2 → 5 грн| Bonus
```

## Приклад ієрархії

```mermaid
flowchart TB
    A["A привів B"]
    B["B привів C"]
    C["C привів D"]
    D["D оформив підписку"]

    A --> B --> C --> D

    ABonus["A: 5 грн за D, depth 3"]
    BBonus["B: 5 грн за D, depth 2"]
    CBonus["C: 50 грн за D, depth 1"]

    D --> CBonus
    D --> BBonus
    D --> ABonus
```
