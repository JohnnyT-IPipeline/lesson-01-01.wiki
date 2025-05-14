---

# Understanding `int_event.sql` in the DBT Project

This document explains the purpose and functionality of the `int_event.sql` file in the `internal-data-reporting-dbt` repository. It will help you understand how the script processes data and integrates with the broader DBT workflow.

## What is DBT?

DBT (Data Build Tool) is a framework for transforming data in a data warehouse. It allows users to write modular SQL queries and manage data transformation workflows effectively. Essentially, DBT helps you take raw data and turn it into something useful for analysis.

---

## Overview of `int_event.sql`

The `int_event.sql` script is responsible for transforming and preparing data related to **events** in the Salesforce ecosystem. It creates an **intermediate data model** that aggregates and cleans event data for further analysis.

---

## Key Features of `int_event.sql`

### 1. **Configuration**
The script starts with a `config` block that specifies how the data transformation should behave:
```sql
{{ config( unique_key=['`id[event]`'], materialized='incremental' ) }}
```
- **`unique_key`**: This ensures that the data is uniquely identified by the `id[event]` field.
- **`materialized='incremental'`**: This indicates that only new or updated data should be processed after the initial run, improving performance.

---

### 2. **Data Selection**
The script selects specific fields from the `stg_event` table:
```sql
select
  `subject[event]`,
  `id[event]`,
  `type[event]`,
  `systemmodstamp[event]`,
  `startdatetime[event]`,
  `isdeleted[event]`,
  {{ breakout_date('createddate', '[event]') }},
  `location[event]`,
  `accountid[event]`,
  `createdbyid[event]`,
  user_createdby.name as `createdbyname[event]`,
  `ownerid[event]`,
  user_owner.name as `ownername[event]`,
  `description[event]`
```
- These fields represent important attributes of an event, such as its subject, type, owner, and creation details.
- The `breakout_date` function likely extracts date components (e.g., year, month, day) from the `createddate[event]` field.

---

### 3. **Data Sources**
The script uses the `ref` and `source` functions to pull data from other models or raw Salesforce data:
```sql
from {{ ref('stg_event') }} as eventtable
left outer join {{ source('salesforce', 'user') }} as user_owner
  on eventtable.`ownerid[event]` = user_owner.id
left outer join {{ source('salesforce', 'user') }} as user_createdby
  on eventtable.`createdbyid[event]` = user_createdby.id
```
- **`ref('stg_event')`**: Refers to a staging model called `stg_event`, which likely cleans and organizes raw event data.
- **`source('salesforce', 'user')`**: Refers to raw Salesforce data about users, used to join with event data.

The joins enrich the event data by adding user-friendly names for the `createdby` and `owner` fields.

---

### 4. **Incremental Processing**
For performance optimization, the script processes only new or updated records:
```sql
{% if is_incremental() %}
  where `systemmodstamp[event]` >= (select coalesce(max(`systemmodstamp[event]`), 0) from {{ this }} )
{% endif %}
```
- **`is_incremental()`**: A DBT function that checks if the current run is incremental.
- **`systemmodstamp[event]`**: A timestamp indicating when the record was last modified. The script processes only records updated since the last run.

---

## How to Use

### Prerequisites
1. Ensure DBT is installed and configured.
2. Verify access to the required Salesforce datasets.
3. Run the necessary staging models (e.g., `stg_event`).

### Steps
1. Run the DBT command to execute this model:
   ```bash
   dbt run --select int_event
   ```
2. This will create or update the intermediate table for event data.

---

## Additional Notes

- **Error Handling**: If the script fails, ensure that the dependent models (e.g., `stg_event`) are working correctly.
- **Field Renaming**: If you need to rename a field, update the `select` statement in this file and any dependent models.

---

## Resources for Learning DBT
- [DBT Documentation](https://docs.getdbt.com/)
- [DBT Slack Community](https://community.getdbt.com/)
- [DBT Discourse Forum](https://discourse.getdbt.com/)

--- 
