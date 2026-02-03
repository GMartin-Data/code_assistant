---
name: dbt
type: framework
context: Snowflake, dbt Core 1.x
---

# DBT (Data Build Tool)

Profil pour le développement de pipelines de transformation de données avec dbt Core sur Snowflake.

## Structure de projet

### Architecture en 3 couches

```
models/
├── staging/        # Nettoyage, validation, typage
│   └── stg_<source>_<entity>.sql
├── intermediate/   # Logique métier, transformations
│   └── int_<description>.sql
└── marts/          # Tables finales pour consommation
    ├── fct_<event>.sql   # Tables de faits
    └── dim_<entity>.sql  # Dimensions
```

### Conventions de nommage

| Couche | Préfixe | Exemple |
|--------|---------|---------|
| Staging | `stg_` | `stg_salesforce_accounts` |
| Intermediate | `int_` | `int_customer_orders_enriched` |
| Fact | `fct_` | `fct_daily_revenue` |
| Dimension | `dim_` | `dim_customers` |
| Snapshot | `snap_` | `snap_customers` |

- Toujours minuscules avec underscores
- Noms descriptifs (éviter `data`, `table`, `final`)

## Conventions SQL

### Structure des modèles

```sql
{{ config(
  materialized='table',
  schema='marts'
) }}

with source_data as (
    select * from {{ ref('stg_orders') }}
),

transformed as (
    select
        order_id,
        customer_id,
        cast(order_date as date) as order_date,
        cast(amount as numeric(10,2)) as amount
    from source_data
    where is_deleted = false
),

final as (
    select
        *,
        row_number() over (partition by customer_id order by order_date) as order_number
    from transformed
)

select * from final
```

### Règles de style

- **CTEs** : Toujours préférer aux sous-requêtes imbriquées
- **Ordre des CTEs** : imports → transformations → final
- **SELECT** : Colonnes explicites, jamais `SELECT *` (sauf staging)
- **Jointures** : Expliciter le type (`inner join`, `left join`)
- **Virgules** : En fin de ligne
- **Indentation** : 4 espaces
- **Mots-clés SQL** : minuscules (`select`, `from`, `where`)

### Jointures

```sql
from orders o
left join customers c
    on o.customer_id = c.customer_id
    and o.order_date >= c.valid_from
    and o.order_date < c.valid_to
```

- Toujours utiliser `on`, jamais `using`
- Alias explicites pour les tables

## Conventions Jinja

### refs et sources

```sql
-- Données brutes externes
select * from {{ source('salesforce', 'accounts') }}

-- Référence à un modèle dbt
select * from {{ ref('stg_salesforce_accounts') }}
```

- `source()` : données brutes uniquement
- `ref()` : dépendances entre modèles dbt

### Variables

```yaml
# dbt_project.yml
vars:
  lookback_days: 90
  excluded_regions: ['test', 'dev']
```

```sql
where order_date >= dateadd(day, -{{ var('lookback_days') }}, current_date)
```

### Macros

Utiliser pour :
- Code réutilisé > 2 fois
- Génération dynamique de colonnes

Ne pas utiliser pour :
- Logique métier simple
- Code unique à un modèle

## Conventions YAML

### Documentation des modèles

```yaml
version: 2

models:
  - name: fct_orders
    description: "Table de faits des commandes"
    columns:
      - name: order_id
        description: "Identifiant unique (PK)"
        tests:
          - unique
          - not_null
      - name: customer_id
        description: "FK vers dim_customers"
        tests:
          - not_null
          - relationships:
              to: ref('dim_customers')
              field: customer_id
```

### Sources

```yaml
sources:
  - name: salesforce
    description: "CRM Salesforce"
    database: raw_db
    schema: salesforce
    tables:
      - name: accounts
        description: "Comptes clients"
```

## Tests

### Couverture minimale

- **Clés primaires** : `unique` + `not_null`
- **Clés étrangères** : `relationships`
- **Colonnes critiques** : `not_null`

### Packages recommandés

- `dbt-utils` : Fonctions utilitaires
- `dbt-expectations` : Tests avancés type Great Expectations

## Matérialisations

| Type | Usage | Couche typique |
|------|-------|----------------|
| `view` | Logique simple, peu requêtée | staging |
| `table` | Données fréquemment requêtées | marts |
| `incremental` | Gros volumes, ajouts journaliers | marts |
| `ephemeral` | CTE inline, jamais matérialisée | intermediate |

### Incremental

```sql
{{ config(
  materialized='incremental',
  unique_key='event_id'
) }}

select * from {{ source('events', 'raw') }}
{% if is_incremental() %}
  where created_at > (select max(created_at) from {{ this }})
{% endif %}
```

## Anti-patterns

| Anti-pattern | Pourquoi c'est problématique | Solution |
|--------------|------------------------------|----------|
| `SELECT *` en production | Fragilité aux changements de schéma | Colonnes explicites |
| Logique métier en staging | Staging = nettoyage uniquement | Déplacer en intermediate |
| Jointures avec `USING` | Moins explicite, bugs cachés | Utiliser `ON` |
| Dates hardcodées | Pas réutilisable | Variables `var()` |
| Pas de tests sur PKs | Risque de doublons silencieux | `unique` + `not_null` |
| Pas de documentation YAML | Onboarding difficile | Documenter chaque modèle |
| Dépendances circulaires | Crash dbt | Graph linéaire uniquement |

## Spécificités Snowflake

### Fonctions utiles

```sql
-- Parsing JSON
value:field::string as field_name

-- Flatten pour arrays
select f.value
from table, lateral flatten(input => json_column) f

-- QUALIFY pour filtrer après window functions
select *
from orders
qualify row_number() over (partition by customer_id order by order_date desc) = 1
```

### Types de données

- `timestamp_ntz` : timestamps sans timezone (préféré)
- `variant` : JSON semi-structuré
- `number(38,0)` : entiers
- `number(18,2)` : décimaux monétaires

## Commandes essentielles

```bash
dbt run                     # Exécuter tous les modèles
dbt run --select staging+   # Staging et dépendants
dbt test                    # Exécuter les tests
dbt build                   # run + test
dbt docs generate && dbt docs serve  # Documentation
```

## Checklist avant PR

- [ ] Nommage respecté (stg_, int_, fct_, dim_)
- [ ] Pas de `SELECT *` (sauf staging)
- [ ] Tests sur PKs et FKs
- [ ] Documentation YAML complète
- [ ] Pas de dates hardcodées
- [ ] CTEs nommées clairement
