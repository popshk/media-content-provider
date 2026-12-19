# Refer-a-friend schema

The campaign works as a pyramid. A user gets 50 UAH for a direct friend. For each derived friend at any depth the user gets 5 UAH. The direct link is stored in `Referral`; the full hierarchy is stored in the closure table `Referral_Closure`.

```mermaid
flowchart TB
    Referrer["User<br/>referrer<br/>user_id PK<br/>email<br/>bonus_balance<br/>referred_by_user_id FK"]

    Referee["User<br/>referee<br/>user_id PK<br/>email<br/>registered_at<br/>referred_by_user_id FK"]

    Referral["Referral<br/>referral_id PK<br/>referrer_user_id FK<br/>referee_user_id FK<br/>referred_at<br/>referee_subscription_id FK"]

    Closure["Referral_Closure<br/>ancestor_user_id FK<br/>descendant_user_id FK<br/>depth"]

    Subscription["Subscription<br/>subscription_id PK<br/>user_id FK<br/>tariff_id FK<br/>start_date<br/>acquisition_channel"]

    Bonus["Bonus_Transaction<br/>bonus_txn_id PK<br/>user_id FK<br/>referral_id FK<br/>amount<br/>hierarchy_depth<br/>accrued_at"]

    Referrer -->|1:N referred| Referral
    Referee -->|1:1 referred user| Referral
    Referee -->|started subscription| Subscription
    Referral -->|bonus basis| Bonus
    Referrer -->|receives bonus| Bonus
    Referrer -->|ancestor| Closure
    Referee -->|descendant| Closure
    Closure -.->|depth = 1 → 50 UAH<br/>depth ≥ 2 → 5 UAH| Bonus
```

## Hierarchy example

```mermaid
flowchart TB
    A["A referred B"]
    B["B referred C"]
    C["C referred D"]
    D["D started subscription"]

    A --> B --> C --> D

    ABonus["A: 5 UAH for D, depth 3"]
    BBonus["B: 5 UAH for D, depth 2"]
    CBonus["C: 50 UAH for D, depth 1"]

    D --> CBonus
    D --> BBonus
    D --> ABonus
```
