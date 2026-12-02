![[Pasted image 20261127104549.png|512]]
# Permanent
-  Default table type.
- Permanent tables are created with the `CREATE TABLE <tablename>` syntax.
- Permanent tables can have a maximum <span style="color:rgb(216, 203, 251)">data retention period of 90 days with the enterprise edition and higher</span>. For the standard edition this will be a maximum of 1 day.
- Support <span style="color:rgb(216, 203, 251)">fail-safe retetion period of 7 days</span>.
- Exists until explicitly removed.
- Best suited for tables that need to retain data permanently like <span style="color:rgb(216, 203, 251)">FACTS and DIMENSIONS</span>.
## Create a permanent table
```sql
CREATE TABLE my_table (id INT, name VARCHAR);
```
# Temporary
- Temporary tables are created with the Keyword `TEMPORARY`.
- Used for transitory data.
- <span style="color:rgb(216, 203, 251)">Persist for duration of a session</span>. Once the session ends the temporary tables are dropped and all data is permanently deleted.
- <span style="color:rgb(216, 203, 251)">Best suited to temporarily store data that is required within a session like a stored procedure</span> execution to store data for intermediate calculation.
- Time travel 1 day.
- No fail-safe.
## Create temporary table
```sql
CREATE TEMPORARY TABLE my_temp_table (id INT, name VARCHAR);
```
# Transient
- Transient tables are created with the keyword `TRANSIENT`.
- <span style="color:rgb(216, 203, 251)">Maximum of 1 day of travel time</span> irrespective of the Snowflake edition.
- Used in cases where <span style="color:rgb(216, 203, 251)">data in tables are stored temporarily and deleted within a few days</span>.
- Exists until explicitly dropped.
- No fail-safe period.
## Create transient table
```sql
CREATE TRANSIENT TABLE my_transient_table (id INT, name VARCHAR);
```
# External
- It's a table type that allows us to <span style="color:rgb(216, 203, 251)">query data in data files on external cloud storage</span> like AWS, Azure or GCP using snowsight and snowsql.
- Files stored on cloud storage are <span style="color:rgb(216, 203, 251)">accessible to multiple data applications in addition to Snowflake external tables</span>.
- Not loading data to Snowflake tables saves on compute costs.
- External tables <span style="color:rgb(216, 203, 251)">can suffer from peformance issues if there are many files associated with it</span>. We can partition external tables which may help reduce performance issues.
- Query data outside Snowflake.
- Read-only table.
- No time travel.
- No fail-safe.
## Create external table
```sql
CREATE EXTERNAL TABLE my_external_table LOCATION = @my_stage FILE_FORMAT = (TYPE = PARQUET);
```
# Hybrid
![[Pasted image 20261129135552.png|498]]
- Transactional applications need low <span style="color:rgb(216, 203, 251)">latency and high throughput which is provided by Hybrid tables</span>.
- It adds a row store to store hybrid table data in a row-oriented manner with secondary columnarization.
- **Unistore:** <span style="color:rgb(216, 203, 251)">Hybrid and non-hybrid tables can be created in the same database</span> and joined with each other.
- Supports OLTP and OLAP.
- Stores data in a row-based format.
- Enforces referential integrity constraints.
## Create hybrid table
```sql
CREATE HYBRID TABLE <tablename>
```
## Hybrid table features
- Primary key (mandatory).
- Unique key constraint.
- Referential integrity constraint.
- Index (they consume more space).
- Hybrid tables consume more space and additional serverless credits.
# Iceberg table
- Apache Iceberg table format.
- Manage data from within Snowflake.
- Does not support time-travel and fail-safe.
## Create an Iceberg table
```sql
CREATE ICEBERG TABLE my_iceberg_table (id INT, name VARCHAR) CATALOG = 'SNOWFLAKE' EXTERNAL_VOLUME = 'my_volume' BASE_LOCATION = 'my_data/';
```
# Dynamic table
![[Pasted image 20261129091015.png|549]]
They're similar to views and <span style="color:rgb(216, 203, 251)">have a query associated with it</span>. It selects data from one or more base tables and rfresh the dynamica table based on the query.
- Dynamic tables <span style="color:rgb(216, 203, 251)">store data physically</span> in them unlike views.
- Multiple tables can be used in a dynamic table.
## Create dynamic table
```sql
CREATE OR REPLACE DYNAMIC TABLE DYT_EMP_DEPT
    TARGET_LAG = '10 minutes'
    WAREHOUSE = 'COMPUTE_WH'
AS
SELECT
    E.EMPLOYEE_ID,
    E.JOB_ID,
    E.MANAGER_ID,
    E.DEPARTMENT_ID
FROM EMPLOYEES E
JOIN DEPARTMENTS D
    ON E.DEPARTMENT_ID = D.DEPARTMENT_ID;
```
## Dynamic table features
- Dynamic tables are <span style="color:rgb(216, 203, 251)">refreshed based on a parameter called TARGET_LAG</span>.
- `TARGET_LAG` can be in seconds, minutes, hours or days. Eg: `TARGET_LAG = '10 minutes'`.
- We can manually update dynamic tables with `TARGET_LAG = 'DOWNSTREAM'` and running `ALTER DYNAMIC table <tablename> REFRESH`.
- We can create dynamic table pipelines and <span style="color:rgb(216, 203, 251)">chain together up to 10 dynamic tables dependent on each other</span>.
## Dynamic table refresh
Dynamic tables <span style="color:rgb(216, 203, 251)">refresh only if there is a change in underlying data</span>, this helps reduce unnecessary credit consumption which happens with Tasks which run at a fixed interval.
- **REFRESH_MODE = AUTO:** It <span style="color:rgb(216, 203, 251)">will attempt an incremental refresh</span>, but if incremental refresh is not possible then Snowflake will attempt a full refresh.
- **REFRESH_MODE = FULL:** It <span style="color:rgb(216, 203, 251)">will perform a full refresh</span> irrespective of if it is possible to do an incremental refresh.
- **REFRESH_MODE = INCREMENTAL:** <span style="color:rgb(216, 203, 251)">It will attempt an incremental refresh</span> and if it is not able to perform an incremental refresh then the refresh will fail.
## Dynamic table pipelines
![[Pasted image 20261129092229.png|573]]
<span style="color:rgb(216, 203, 251)">Used to create data transformation pipelines</span> by defining one dynamic table over the other.
- We should set `TARGET_LAG = DOWNSTREAM` for all tables except for the last one. The last one should be given a `TARGET_LAG` based on the refresh rate desired.
# Event tables
Snowflake table type which is designed to <span style="color:rgb(216, 203, 251)">capture error messages or information messages generated by Snowflake automatically or by using logging functions in our code</span>.
- Events can be captured when they are generated from UDF, UDTF or stored procedures.
![[Pasted image 20261129093643.png|251]]
## Log events
We can create log entries to <span style="color:rgb(216, 203, 251)">capture specific data situations</span> like missing PIK in a table or business logic.
- Logging is enabled by setting the `LOG_LEVEL` to any value other than OFF which is the default behavior.
- `LOG_LEVEL` can take the following values when enabled:
	- TRACE.
	- DEBUG.
	- INFO.
	- WARN.
	- ERROR.
	- FATAL.
- In order to log a message we use `SYSTEM$LOG('INFO', 'No error, employee PK is Fine');`.
## Trace events
They are generated and stored inside event tables automatically by Snowflake to <span style="color:rgb(216, 203, 251)">record the invocation of code</span> like UDF, UDFT and stored procedures.
- For trace events to be logged we need to setup the `TRACE_LEVEL` value which is set to OFF by default.
- `TRACE_LEVEL = ON_EVENT` means that trace events are <span style="color:rgb(216, 203, 251)">logged in the event table if the code generates log events</span>.
- `TRACE_LEVEL = ALWAYS` means that trace events are logged in the event table <span style="color:rgb(216, 203, 251)">everytime the code is called or invoked</span> even if there are no log events.
## Create an event table
```sql
CREATE EVENT TABLE my_event_table;
```

