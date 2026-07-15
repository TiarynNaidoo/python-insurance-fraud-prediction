# Data Dictionary

This dataset is shared across three related-but-independent portfolio projects (SQL, Tableau, and this Python project). It consists of four relational CSV files.

> **Note on the schema diagram**: `docs/schema_diagram.pdf` reflects the original Oracle table design used in the SQL project. 
	The CSV files used here have since evolved slightly — `customers` uses separate `city`/`state` fields instead of a single `region`, 
	and `claims` includes `incident_state`/`incident_city` (added to support the Tableau map, not present in the original diagram). 
	This dictionary describes the CSVs as they actually exist; treat it as the source of truth for this project.

## Table Relationships
```
customers (1) ──< policies (1) ──< claims (1) ──< fraud_flags
```
- One customer can have multiple policies.
- One policy can have multiple claims (though in this dataset, the vast majority of policies have exactly one claim).
- One claim can have zero, one, or multiple fraud flags.

## customers.csv
| Column | Type | Description |
|---|---|---|
| customer_id | string | Unique customer identifier (primary key) |
| name | string | Customer full name |
| dob | date | Date of birth |
| address | string | Street address |
| city | string | City |
| state | string | US state abbreviation |

## policies.csv
| Column | Type | Description |
|---|---|---|
| policy_id | string | Unique policy identifier (primary key) |
| customer_id | string | Foreign key → customers.customer_id |
| policy_type | string | e.g. Monthly, Annual |
| premium_amount | float | Premium amount charged |
| start_date | date | Policy start date |
| end_date | date | Policy end date |

## claims.csv
| Column | Type | Description |
|---|---|---|
| claim_id | string | Unique claim identifier (primary key) |
| policy_id | string | Foreign key → policies.policy_id |
| claim_date | date | Date the claim was filed |
| claim_amount | float | Amount claimed |
| claim_type | string | e.g. Health, Life |
| status | string | Approved / Flagged |
| incident_state | string | US state where incident occurred |
| incident_city | string | City where incident occurred |

## fraud_flags.csv
| Column | Type | Description |
|---|---|---|
| FLAG_ID | int | Unique flag identifier (primary key) |
| CLAIM_ID | string | Foreign key → claims.claim_id |
| FLAG_REASON | string | Reason the claim was flagged (see below) |
| CREATED_AT | datetime | When the flag was generated |

### Flag Reasons
- Policy has ended
- Policy recently started
- High claim amount
- Multiple claims within 30 days
- Duplicate claims

Note: a claim can appear more than once in this table if it was flagged for multiple reasons.
