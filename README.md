# Media Content Provider

Логічна модель і Bus Matrix для use case медіапровайдера.

GitHub рендерить блок-схеми Mermaid прямо в markdown-файлах.

## Bus Matrix

`X` означає, що вимір використовується в цьому бізнес-процесі.

| Бізнес-процес / факт | Тип факту | Гранулярність | Метрики | Date | Time of Day | User | Profile | Geography | Tariff | Subscription Term | Content | Rights Holder | Device | Acquisition Channel | Voucher | Distribution Point | TV Store | Referrer |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Subscription Transaction | Transaction | 1 рядок = 1 подія підписки: оформлення, продовження, зміна тарифу, скасування або непродовження | subscription_cnt; paid_amount; discount_amount; bonus_used_amount; duration_months | X |  | X |  | X | X | X |  |  |  | X | X |  | X | X |
| Subscription Monthly Snapshot | Periodic snapshot | 1 рядок = 1 підписка на початок календарного місяця | active_subscription_cnt; mrr_amount; remaining_days | X |  | X |  | X | X | X |  |  |  | X | X |  | X |  |
| Content Viewing | Transaction | 1 рядок = 1 сесія перегляду одного профілю на одному пристрої одного контенту | watch_duration_sec; session_cnt; completed_flag | X | X | X | X | X | X |  | X |  | X |  |  |  |  |  |
| Content Purchase / Rental | Transaction | 1 рядок = 1 покупка або оренда фільму, що не входить у підписку | order_cnt; paid_amount; royalty_amount; rental_duration_hours | X | X | X | X | X | X |  | X | X | X |  |  |  |  |  |
| Voucher Lifecycle | Accumulating snapshot | 1 рядок = 1 подарунковий ваучер; дати продажу, активації та конвертації оновлюються в тому самому рядку | voucher_cnt; activated_cnt; converted_cnt; days_sale_to_activation; days_activation_to_conversion | X |  | X |  | X | X |  |  |  |  | X | X | X |  |  |
| Referral Bonus | Transaction | 1 рядок = 1 нарахування бонусу рефереру за приведену підписку, з глибиною в ієрархії | bonus_amount; referred_subscription_cnt; hierarchy_depth | X |  | X |  | X | X |  |  |  |  | X |  |  |  | X |
| TV Store Gift Subscription | Transaction | 1 рядок = 1 акційна 3-місячна підписка, видана при покупці телевізора | gift_subscription_cnt; gift_duration_months | X |  | X |  | X | X | X |  |  |  | X |  |  | X |  |

Конформні виміри `Date`, `User`, `Geography` і `Tariff` використовуються в кількох процесах і дають змогу drill-across.

Таблиця також є в [media_content_provider_use_case.xlsx](media_content_provider_use_case.xlsx).

## Логічна модель

- [01_logical_overview.md](01_logical_overview.md) — загальний огляд
- [02_subscription_schema.md](02_subscription_schema.md) — користувач, профіль, пристрій, тариф, підписка
- [03_content_schema.md](03_content_schema.md) — контент, перегляд, покупка/оренда, правовласник
- [04_voucher_store_schema.md](04_voucher_store_schema.md) — ваучери, точки продажу, магазини ТВ
- [05_referral_schema.md](05_referral_schema.md) — акція «Приведи друга» і бонуси
- [06_geography_schema.md](06_geography_schema.md) — країна, географія, демографія регіону
