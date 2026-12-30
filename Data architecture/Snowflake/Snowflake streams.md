They are Snowflake's implementation of <span style="color:rgb(216, 203, 251)">near real time change data capture (CDC)</span> with the help of which <span style="color:rgb(216, 203, 251)">we can capture data changes like INSERT, UPDATE and DELETE</span> happening in a source.
- Changes can be detected in a <span style="color:rgb(216, 203, 251)">matter of seconds</span> and get promoted to the target table.
![[Pasted image 20261122092942.png]]
# Stream metadata columns
Streams have 2 important metadata columns called `METADATA$ACTION` and `METADATA$ISUPDATE`.
- `METADATA$ACTION`= INSERT
- `METADATA$ACTION` = DELETE.
- `METADATA$ISUPDATE` = TRUE.
- `METADATA$ISUPDATE` = FALSE.
# Types of streams
## Standard stream
It tracks all DML changes to the source object including INSERT, UPDATE and DELETE.
## Append only
It tracks inserts exclusively.
## Insert only
<span style="color:rgb(216, 203, 251)">It applies to external tables alone</span>, rows from the new files added to the external table will be captured in the stream.
# Create a stream
Rows already in the table won't populate the stream only new rows will.
```sql
CREATE OR REPLACE STREAM STREAM_EMPLOYEES ON TABLE CDC.EMPLOYEES;
```
# Read from a stream
The stream will be emptied once we process the rows.
```sql
SELECT * FROM STREAM_EMPLOYEES;
```
# Merge from a stream
```sql
MERGE INTO EMPLOYEES_DIM_CDC EDIM
USING STREAM_EMPLOYEES CDC
ON EDIM.EMPLOYEE_ID = CDC.EMPLOYEE_ID

WHEN MATCHED
    AND METADATA$ACTION = 'INSERT'
    AND METADATA$ISUPDATE = TRUE
THEN UPDATE SET
    EDIM.EMPLOYEE_ID     = CDC.EMPLOYEE_ID,
    EDIM.FIRST_NAME      = CDC.FIRST_NAME,
    EDIM.LAST_NAME       = CDC.LAST_NAME,
    EDIM.EMAIL           = CDC.EMAIL,
    EDIM.PHONE_NUMBER    = CDC.PHONE_NUMBER,
    EDIM.HIRE_DATE       = CDC.HIRE_DATE,
    EDIM.JOB_ID          = CDC.JOB_ID,
    EDIM.SALARY          = CDC.SALARY,
    EDIM.COMMISSION_PCT  = CDC.COMMISSION_PCT,
    EDIM.MANAGER_ID      = CDC.MANAGER_ID,
    EDIM.DEPARTMENT_ID   = CDC.DEPARTMENT_ID,
    EDIM.LAST_UPDATED_TS = CURRENT_TIMESTAMP()

WHEN NOT MATCHED
    AND METADATA$ACTION = 'INSERT'
THEN INSERT (
    EMPLOYEE_ID,
    FIRST_NAME,
    LAST_NAME,
    EMAIL,
    PHONE_NUMBER,
    HIRE_DATE,
    JOB_ID,
    SALARY,
    COMMISSION_PCT,
    MANAGER_ID,
    DEPARTMENT_ID,
    LAST_UPDATED_TS,
    LAST_INSERTED_TS
)
VALUES (
    CDC.EMPLOYEE_ID,
    CDC.FIRST_NAME,
    CDC.LAST_NAME,
    CDC.EMAIL,
    CDC.PHONE_NUMBER,
    CDC.HIRE_DATE,
    CDC.JOB_ID,
    CDC.SALARY,
    CDC.COMMISSION_PCT,
    CDC.MANAGER_ID,
    CDC.DEPARTMENT_ID,
    CURRENT_TIMESTAMP(),
    CURRENT_TIMESTAMP()
);
```
# Use stream inside a task
We can validate if the stream has new data with `SYSTEM$STREAM_HAS_DATA('STREAM_EMPLOYEES')`.
```sql
CREATE OR REPLACE TASK TASK_UPDATE_EMPLOYEES_DIM_CDC
    WAREHOUSE = COMPUTE_WH
    SCHEDULE = '10 MINUTE'
    WHEN SYSTEM$STREAM_HAS_DATA('STREAM_EMPLOYEES')
AS
    MERGE INTO EMPLOYEES_DIM_CDC EDIM
    ...
 ;
```