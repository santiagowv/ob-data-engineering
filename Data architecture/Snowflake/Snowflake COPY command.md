It's used to <span style="color:rgb(216, 203, 251)">load data from Snowflake stages</span> (External or Internal) to tables in Snowflake. It can also be used to unload data from Snowflake tables to external stages or internal stages
- Loads all the files inside the stage to the target table.
- Any file that is loaded to the target table will not be re-loaded if the `COPY` statement is re-run.
![[Pasted image 20261121141804.png|524]]

```sql
COPY INTO HRMS.ETL.EMPLOYEES_COPY FROM @AWS_ETL_CSV_STAGE;
FORCE=TRUE; -- Force file reload even if it creates duplicates 
ON_ERROR=CONTINUE;
```
# Copy options
It <span style="color:rgb(216, 203, 251)">alters the default behavior</span> of the `COPY` statement. The default behavior is that when COPY encounteers an error it aborts the run.
## Copy subse  data
```sql
COPY INTO EMPLOYEES_SUBSET FROM (SELECT T.$1, T.$2, T.$3, T.$11 FROM @AWS_ETL_CSV_STAGE T);
```
## Copy specific files
```sql
COPY INTO EMPLOYEES_FILES FROM @AWS_ETL_CSV_STAGE
FILES=('employees_part_006.csv');
```
## Filter files by pattern
```sql
COPY INTO EMPLOYEES_COPY_PATTERN FROM @AWS_ETL_CSV_STAGE
PATTERN='.*employees.*[.]csv';
```
## Delete files on copy
```sql
COPY INTO EMPLOYEES_COPY_PURGE FROM @AWS_ETL_CSV_STAGE
PURGE=TRUE;
```
## Remove excess characters
<span style="color:rgb(216, 203, 251)">Truncates text fields that exceed the configured character limit</span> to ensure they comply with the maximum allowed length.
```sql
COPY INTO EMPLOYEES_COPY_PURGE FROM @AWS_ETL_CSV_STAGE
TRUNCATECOLUMNS=TRUE;
```
## Copy options on error
### Abort statement
Loads data from the external stage into the target table and <span style="color:rgb(216, 203, 251)">aborts the entire operation if any error is encountered</span>.
```sql
COPY INTO EMPLOYEES_COPY_PURGE FROM @AWS_ETL_CSV_STAGE
ON_ERROR=ABORT_STATEMENT;
```
### Skip file
Loads data from the external stage into the target table, <span style="color:rgb(216, 203, 251)">skipping any file that contains errors while continuing to load the remaining files</span>.
```sql
COPY INTO EMPLOYEES_COPY_PURGE FROM @AWS_ETL_CSV_STAGE
ON_ERROR=SKIP_FILE;
```
### Skip file num
Loads data from the external stage into the target table, <span style="color:rgb(216, 203, 251)">skipping any file that contains six or more errors while continuing to load the remaining files</span>.
```sql
COPY INTO EMPLOYEES_COPY_PURGE FROM @AWS_ETL_CSV_STAGE
ON_ERROR=SKIP_FILE_6;
```
### Skip file percentage
Loads data from the external stage into the target table, <span style="color:rgb(216, 203, 251)">skipping any file where 5% or more of its rows contain errors while continuing to load the remaining files</span>.
```sql
COPY INTO EMPLOYEES_COPY_PURGE FROM @AWS_ETL_CSV_STAGE
ON_ERROR=SKIP_FILE_5%;
```
### Continue on error
Loads data from the external stage into the target table, <span style="color:rgb(216, 203, 251)">skipping rows that contain errors while continuing to load all valid rows</span>.
```sql
COPY INTO EMPLOYEES_COPY_PURGE FROM @AWS_ETL_CSV_STAGE
ON_ERROR=CONTINUE;
```
### Return failed only
Returns only files that encountered loading errors, <span style="color:rgb(216, 203, 251)">making it easier to identify and troubleshoot unsuccessful loads</span>.
```sql
COPY INTO EMPLOYEES_COPY_RETURN_FAILED_ONLY FROM @AWS_ETL_CSV_STAGE
ON_ERROR=CONTINUE
RETURN_FAILED_ONLY=TRUE;
```
### Reprocess failed rows
1. Retrieve the rejected records using the `VALIDATE` function and the query ID of the original `COPY INTO` operation.
```sql
SELECT * FROM TABLE(VALIDATE(EMPLOYEES_REPROCESS_REJECTS.JOB_ID => ''))
```
2. Create a separate table to store the rejected records for further analysis and correction.
```sql
CREATE OR REPLACE TABLE DATAFIX_EMPLOYEES_REPROCESS_REJECTS
AS
SELECT REJECTED_RECORD FROM TABLE(VALIDATE(EMPLOYEES_REPROCESS_REJECTS.JOB_ID => ''))
```
3. Correct the rejected records and insert them into the original target table without reprocessing previously loaded records.
## Size limit loads
<span style="color:rgb(216, 203, 251)">Limits the amount of data loaded per execution in bytes</span>, processing at least one file. Subsequent executions load the remaining files.
```sql
COPY INTO EMPLOYEES_SIZE_LIMIT FROM @AWS_ETL_CSV_STAGE
SIZE_LIMIT = 10000000;
```
## Validation mode
Validates source files against the target table <span style="color:rgb(216, 203, 251)">without loading any data</span>, even if no errors are found.
### RETURN_ERRORS
Returns parsing and data conversion errors across the files being validated.
```sql
COPY INTO EMPLOYEES_SIZE_LIMIT FROM @AWS_ETL_CSV_STAGE
VALIDATION_MODE=RETURN_ALL_ERRORS;
```
### RETURN_ALL_ERRORS
<span style="color:rgb(216, 203, 251)">Includes all errors</span>, including those from files previously partially loaded using `ON_ERROR = CONTINUE`.
```sql
COPY INTO EMPLOYEES_SIZE_LIMIT FROM @AWS_ETL_CSV_STAGE
VALIDATION_MODE=RETURN_ERRORS;
```
### RETURN_n_ROWS
<span style="color:rgb(216, 203, 251)">Validates and returns the specified number of rows if successful</span>; otherwise, fails at the first error encountered.
```sql
COPY INTO EMPLOYEES_SIZE_LIMIT FROM @AWS_ETL_CSV_STAGE
VALIDATION_MODE=RETURN_5_ROWS;
```
## Override file format
<span style="color:rgb(216, 203, 251)">Override the file format configured in a stage</span> when loading files that require a different format.
### Inline file format definition
Define the file format and its configuration directly within the `COPY INTO` statement.
```sql
COPY INTO EMPLOYEES_OVERRIDE 
FROM @AWS_ETL_CSV_STAGE
FILE_FORMAT = (
    TYPE = CSV
    FIELD_DELIMITER = '|'
    SKIP_HEADER = 1
    NULL_IF = ('Null', 'NULL')
);
```
### Override with other file format
Override the stage's default file format by referencing an existing named file format.
```sql
COPY INTO EMPLOYEES_OVERRIDE FROM @AWS_ETL_CSV_STAGE
FILE_FORMAT = CSV_ETL_PIPE_FILEFORMAT;
```
## Load data without a stage
```sql
COPY INTO EMPLOYEES_NOSTAGE
FROM 's3://learn2cloud-snowflake/loadingdata/csv/'
CREDENTIALS = (
    AWS_KEY_ID = '<AWS_ACCESS_KEY_ID>'
    AWS_SECRET_KEY = '<AWS_SECRET_ACCESS_KEY>'
)
FILE_FORMAT = (FORMAT_NAME = CSV_ETL_PIPE_FILEFORMAT);
```
## Transforming data in the copy statement
```sql
COPY INTO EMPLOYEES_CASE_TRANSFORM (
    EMPLOYEE_ID,
    FIRST_NAME,
    LAST_NAME,
    FULL_NAME,
    EMAIL,
    PHONE_NUMBER,
    HIRE_DATE,
    JOB_ID,
    SALARY,
    SALARY_BAND,
    COMMISSION_PCT,
    COMMISSION_IND,
    MANAGER_ID,
    DEPARTMENT_ID,
    FILE_NAME
)
FROM (
    SELECT
        EMP_SEQ.NEXTVAL,
        T.$2,
        T.$3,
        TRIM(T.$2 || ' ' || T.$3),
        T.$4,
        T.$5,
        T.$6,
        T.$7,
        CAST(T.$8 AS DECIMAL(8,2)),
        CASE
            WHEN CAST(T.$8 AS DECIMAL(8,2)) BETWEEN 0 AND 1000 THEN 'BAND 1'
            WHEN CAST(T.$8 AS DECIMAL(8,2)) BETWEEN 1001 AND 2000 THEN 'BAND 2'
            WHEN CAST(T.$8 AS DECIMAL(8,2)) BETWEEN 2001 AND 3000 THEN 'BAND 3'
            WHEN CAST(T.$8 AS DECIMAL(8,2)) BETWEEN 3001 AND 4000 THEN 'BAND 4'
            WHEN CAST(T.$8 AS DECIMAL(8,2)) BETWEEN 4001 AND 5000 THEN 'BAND 5'
            WHEN CAST(T.$8 AS DECIMAL(8,2)) > 5000 THEN 'BAND 6'
            ELSE NULL
        END,
        TRY_CAST(T.$9 AS DECIMAL(2,2)),
        CASE
            WHEN T.$9 IS NULL THEN 'N'
            ELSE 'Y'
        END,
        T.$10,
        T.$11,
        METADATA$FILENAME
    FROM @AWS_ETL_CSV_STAGE T
)
RETURN_FAILED_ONLY = TRUE
ON_ERROR = CONTINUE
SIZE_LIMIT = 1000000
PATTERN = '.*employees.*[.]csv';
```
