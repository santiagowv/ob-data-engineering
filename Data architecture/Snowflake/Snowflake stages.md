![[Pasted image 20261125183830.png|554]]

- Snowflake Stage is a <span style="color:rgb(216, 203, 251)">location on cloud storage where data files are stored</span> (staged) for loading data to Snowflake.
- They are a <span style="color:rgb(216, 203, 251)">place where files can be stored temporarily</span> before they are loaded to Snowflake with the COPY statement.
# External stage
They are created in Snowflake and they <span style="color:rgb(216, 203, 251)">reference storage location on a cloud provider like AWS</span>.
## Create external stage
```sql
CREATE OR REPLACE STAGE HRMS.ETL.AWS_ETL_CSV_STAGE
STORAGE_INTEGRATION = AWS_S3_INT
URL = 's3://learn2cloud-snowflake20261121/loadingdata/csv/'
FILE_FORMAT = HRMS.ETL.CSV_ETL_FILE_FORMAT;
```
## Describe external stage
```sql
DESCRIBE STAGE HRMS.ETL.AWS_ETL_CSV_STAGE;
```
## List content inside external stage
```sql
LIST @AWS_ETL_CSV_STAGE; 
```
# Internal stage
They are created in Snowflake and they <span style="color:rgb(216, 203, 251)">reference storage locations internally inside Snowflake</span>.
- <span style="color:rgb(216, 203, 251)">Alternative for storing objects</span> when the organization doesn't want to use a separate cloud account.
## User stage
<span style="color:rgb(216, 203, 251)">Secure storage location within our Snowflake account</span> which is automatically created when a user is created in Snowflake.
- It <span style="color:rgb(216, 203, 251)">can't be altered or dropped</span> without dropping the user.
- <span style="color:rgb(216, 203, 251)">The user has complete priviliges on the stage</span> without the need to grant priviliges on the stage.
- It can't be used by any other user or role.
- <span style="color:rgb(216, 203, 251)">Private sandbox area</span> for the user where they can upload files of their choice.
- User stage is represented by @~
- Files in the stage can be listed with LIST @~
- User stage <span style="color:rgb(216, 203, 251)">can be used with the COPY statement</span> to load tables in Snowflake.
## Table stage
Secure storage location within Snowflake account which is <span style="color:rgb(216, 203, 251)">automatically created when a table is created in Snowflake</span>.
- It <span style="color:rgb(216, 203, 251)">can't be dropped independently</span> from the table. It's dropped when the table is dropped.
- <span style="color:rgb(216, 203, 251)">Table owner has complete priviliges on the stage</span> which can't be taken away.
- The table stage is referenced by @%Tablename.
- Files in the stage can be listed with LIST %Tablename.
- Table stage can be used with the COPY statement to <span style="color:rgb(216, 203, 251)">load data to its linked tables in Snowflake</span>, it can't load to any other table.
## Named internal stage
Secure location within our Snowflake account which <span style="color:rgb(216, 203, 251)">must be explicitly created</span> with the `CREATE OR REPLACE STAGE` statement.
- It's <span style="color:rgb(216, 203, 251)">not tied</span> to a specific user or table.
- <span style="color:rgb(216, 203, 251)">Access to a stage must be granted explicitly</span> to be able to user the stage.
- The files in the stage can be accessed with `LIST @<stagename>`.
- Stages do not need storage integration or URL information