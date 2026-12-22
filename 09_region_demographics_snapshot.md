# Region Demographics Snapshot

- Department: Marketing
- Fact type: Periodic snapshot
- Grain: 1 row = 1 region and demographic group at a snapshot date
- Measures: population_cnt; group_percentage

```mermaid
flowchart TB
    Region_Demographics_Snapshot["Region Demographics Snapshot<br/>region_demo_snapshot_id PK<br/>date_id DD<br/>geo_id FK<br/>demographic_group_id FK<br/>population_cnt<br/>group_percentage"]
    Date["Date<br/>date_id PK<br/>full_date<br/>day_of_month"]
    Date --> Region_Demographics_Snapshot
    Geography["Geography<br/>geo_id PK<br/>country<br/>region"]
    Geography --> Region_Demographics_Snapshot
    Demographic_Group["Demographic Group<br/>demographic_group_id PK<br/>name<br/>age_from"]
    Demographic_Group --> Region_Demographics_Snapshot
```

## Fact attributes

| Key | Attribute |
| --- | --- |
| PK | `region_demo_snapshot_id` |
| DD | `date_id` |
| FK | `geo_id` |
| FK | `demographic_group_id` |
|  | `population_cnt` |
|  | `group_percentage` |

## Dimensions

### Date

| Key | Attribute |
| --- | --- |
| PK | `date_id` |
|  | `full_date` |
|  | `day_of_month` |
|  | `month` |
|  | `quarter` |
|  | `year` |
|  | `is_month_start` |

### Geography

| Key | Attribute |
| --- | --- |
| PK | `geo_id` |
|  | `country` |
|  | `region` |
|  | `city` |
|  | `geo_lat` |
|  | `geo_lon` |

### Demographic Group

| Key | Attribute |
| --- | --- |
| PK | `demographic_group_id` |
|  | `name` |
|  | `age_from` |
|  | `age_to` |
|  | `sex` |

Full dimension catalog: [00_dimensions.md](00_dimensions.md).

Back to [README](README.md).
