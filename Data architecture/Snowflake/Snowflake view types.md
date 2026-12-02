# Standard
- It does <span style="color:rgb(216, 203, 251)">not contribute to storage cost</span>.
- If source table is removed, <span style="color:rgb(216, 203, 251)">querying view returns error</span>.
- Used to <span style="color:rgb(216, 203, 251)">restrict contents of a table</span>.
- Views can be <span style="color:rgb(216, 203, 251)">slow for very large tables</span>.
- Views <span style="color:rgb(216, 203, 251)">can consume a lot of credits</span>.
## Create a standard view
```sql
CREATE VIEW my_view AS
SELECT col1, col2 FROM my_table;
```
# Materialized
Hybrid between a table and view. It <span style="color:rgb(216, 203, 251)">has a query associated with it and stores data physically in it</span>.
- Stores results of a <span style="color:rgb(216, 203, 251)">select statement definition</span> and <span style="color:rgb(216, 203, 251)">periodically refreshes it</span>.
- <span style="color:rgb(216, 203, 251)">Incurs costs</span> as a serverless feature.
- Used to <span style="color:rgb(216, 203, 251)">boost performance of external tables</span>.
- Do not use a materialized view if the base table changes frequently.
- They <span style="color:rgb(216, 203, 251)">guarantee that the data selected is the latest data</span> even if the materialized views has not been fully refreshed by getting data from the base table.
## Create a materialized view
```sql
CREATE MATERIALIZED VIEW my_view AS
SELECT col1, col2 FROM my_table;
```
## Materialized views use cases
- <span style="color:rgb(216, 203, 251)">Aggregates that take a long time</span> to calculate.
- Analysis of semi-structured data.
- Query results contain a <span style="color:rgb(216, 203, 251)">small number of rows and(or) columns relative to the base table</span>.
- External tables and clustering large Snowflake tables.
- We can create secure <span style="color:rgb(216, 203, 251)">materialized views which can be shared</span>.
## Clustered materialized views
 - The main purpose of clustering a materialized view is to <span style="color:rgb(216, 203, 251)">enhance query performance by creating alternate cluster keys</span> which are different from those defined on the table.
- Alternate cluster keys with materialized views enable <span style="color:rgb(216, 203, 251)">access to exactly the same data as the table via an alternate more efficient path</span>.
## Limitations
- It can query only a single table. Joins, including self-joins, are not supported.
- A materialized view can't have.
	- Materialized view.
	- Non-materialized view.
	- UDTF.
	- UDFs.
	- Window functions.
	- ORDER BY clause.
	- LIMIT clause.
	- GROUP BY columns that are not within the SELECT list.
	- HAVING clauses.
	- GROUP BY GROUPING SETS.
	- GROUP BY ROLLUP.
	- GROUP BY CUBE.
	- Subqueries within a materialized view.
	- The MINUS, EXCEPT, or INTERSECT set operators.
# Secure views
- Both <span style="color:rgb(216, 203, 251)">standard and materialized can be secure</span>.
- Uderlying query definition <span style="color:rgb(216, 203, 251)">only visible to authorized users</span>.
- Some <span style="color:rgb(216, 203, 251)">query optimizations bypassed</span> to improve security.
## Create secure views
```sql
CREATE SECURE VIEW my_view AS
SELECT col1, col2 FROM my_table;
```