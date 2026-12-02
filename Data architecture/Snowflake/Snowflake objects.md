An object in Snowflake is <span style="color:rgb(216, 203, 251)">something we can interact with or issue commands against</span>.
- Database.
- Table.
- Warehouse.
# Object hierarchy
![[Pasted image 20260525112645.png|598]]
## Organization
Special type of <span style="color:rgb(216, 203, 251)">administrative Snowflake account</span> that allows a busines to centrally <span style="color:rgb(216, 203, 251)">manage and oversee all the standard Snowflake accounts it owns</span>.
- Manage standard accounts.
- Monitor standard accounts.
- Enable cross-account features.
## Account level objects
- Network policies.
- User.
- Role.
- Database.
- Warehouse.
- Share.
- Resource monitor.
- Schema.
## Database objects
- Stage.
- Pipe.
- Procedure.
- Table.
- Function.
- View.
- Task.
# Database
Must have a <span style="color:rgb(216, 203, 251)">unique identifier in an account</span>.
## Create a database
<span style="color:rgb(216, 203, 251)">Creates a new, empty database</span> in Snowflake that can contain schemas, tables, views, and other database objects.
```sql
CREATE DATABASE my_database;
```
## Clone a database
Creates a <span style="color:rgb(216, 203, 251)">copy of an existing database using Zero-Copy Cloning</span>, without initially duplicating the underlying data. Both databases can be modified independently.
```sql
CREATE DATABASE my_db_clone CLONE mytestdb;
```
## Create a database replica
Creates a <span style="color:rgb(216, 203, 251)">read-only replica of a database from another Snowflake account within the same organization</span>. It can be refreshed to support disaster recovery and across-region data availability.
```sql
CREATE DATABASE mydb1
	AS REPLICA OF myorg.account1.mydb1
	DATA_RETENTION_TIME_IN_DAYS = 10;
```
## Create a database from a share
<span style="color:rgb(216, 203, 251)">Creates a read-only database from another Snowflake account using Secure Data Sharing</span>, allowing access to shared data without copying it automatically reflecting source changes.
```sql
CREATE DATABASE shared_db FROM SHARE utt783.share;
```
# Schema
Schemas <span style="color:rgb(216, 203, 251)">must have a unique identifier</span> in a database.
## Create a schema
Must <span style="color:rgb(216, 203, 251)">start with an alphabetic character and cannot contain spaces or special characters</span> unless enclosed in double quotes.
```sql
CREATE SCHEMA my_schema;
```
## Clone a schema
Creates a <span style="color:rgb(216, 203, 251)">copy of an existing schema and its supported objects using Zero-Copy cloning</span>, without initially duplicating the underlying data. Both schemas can be modified independently.
```sql
CREATE SCHEMA my_schema_clone CLONE my_schema;
```
## Secure
```sql
CREATE SECURE VIEW my_view AS
SELECT col1, col2 FROM my_table;
```
- Both <span style="color:rgb(216, 203, 251)">standard and materialized can be secure</span>.
- Uderlying query definition <span style="color:rgb(216, 203, 251)">only visible to authorized users</span>.
- Some <span style="color:rgb(216, 203, 251)">query optimizations bypassed</span> to improve security.
# Data types
- **Numeric:** INTEGER.
- **String:** VARCHAR.
- **Logical:** BOOLEAN.
- **Date and time:** DATE.
- **Semi-structured:** ARRAY.
- **Geospatial:** GEOGRAPHY.