Continuous data ingestion service designed to automatically <span style="color:rgb(216, 203, 251)">load data files into Snowflake tables as soon as the files become available</span> in an external stage.
![[Pasted image 20261121145612.png]]
- Enables <span style="color:rgb(216, 203, 251)">near real-time</span> data loading with minimal latency.
- <span style="color:rgb(216, 203, 251)">Eliminates the need to manually execute COPY</span> commands to load data.
- <span style="color:rgb(216, 203, 251)">Uses event notifications</span> to become aware of new file arrivals.
- It's recommended when <span style="color:rgb(216, 203, 251)">files can arrive irregularly or in-frequently and need to be immediately processed</span>.
- <span style="color:rgb(216, 203, 251)">Works best with a size range of 10 MB and 250 MB</span> otherwise we can ecounteer performance issues.
- It gets the compute needed to load files <span style="color:rgb(216, 203, 251)">using serverless compute</span>.
- Supports all file formats including semi-structured data.
# Snowpipes settings
- Pause a pipe: `ALTER PIPE <pipename> SET PIPE_EXECUTION_PAUSED=TRUE`
- Check status: `SELECT SYSTEM$PIPE_STATUS('<PipeName>')`
- `INFORMATION_SCHEMA.COPY_HISTORY`: <span style="color:rgb(216, 203, 251)">COPY commands</span> run by the pipe.
- `INFORMATION_SCHEMA.VALIDATE_PIPE_LOAD`: <span style="color:rgb(216, 203, 251)">row-level errors</span>, used for troubleshooting.
- `INFORMATION_SCHEMA.PIPE_USAGE_HISTORY`: <span style="color:rgb(216, 203, 251)">billing</span> and costs.
# Create a Snowpipe
```sql
CREATE OR REPLACE PIPE PIPE_EMPLOYEES_CSV
    AUTO_INGEST = TRUE
AS
COPY INTO EMPLOYEES_SNOWPIPE_CSV
FROM @AWS_PIPE_CSV_STAGE;
```
## Access pipe details
```sql
SHOW PIPES LIKE 'PIPE_EMPLOYEES_CSV';
```
## Access pipe state
```sql
SELECT SYSTEM$PIPE_STATUS ('PIPE_EMPLOYEES_CSV');
```
## Manually run pipe
```sql
ALTER PIPE PIPE_EMPLOYEES_CSV REFRESH;
```
## Check copy history
```sql
SELECT *
FROM TABLE(
    INFORMATION_SCHEMA.COPY_HISTORY(
        TABLE_NAME => 'EMPLOYEES_SNOWPIPE_CSV',
        START_TIME => DATEADD(HOURS, -4, CURRENT_TIMESTAMP())
    )
);
```
## Pause a pipe
```sql
ALTER PIPE PIPE_EMPLOYEES_CSV SET PIPE_EXECUTION_PAUSED=TRUE;
```
## Unpause a pipe
```sql
ALTER PIPE PIPE_EMPLOYEES_CSV SET PIPE_EXECUTION_PAUSED=FALSE;
```
# Troubleshooting snowpipe errors
1. <span style="color:rgb(216, 203, 251)">Check the status of the pipe</span> using `SYSTEM$PIPE_STATUS('<pipename>')`. If paused, use `SYSTEM$PIPE_FORCE_RESUME('<pipename>')` to resume the pipe.
2. <span style="color:rgb(216, 203, 251)">Check for errors</span> in `INFORMATION_SCHEMA.COPY_HISTORY` to see error messages.
```sql
SELECT * FROM TABLE(INFORMATION_SCHEMA.COPY_HISTORY(
    TABLE_NAME => 'EMPLOYEES_SNOWPIPE_CSV_ERROR',
    START_TIME => DATEADD(HOURS, -4, CURRENT_TIMESTAMP())
));
```
3. <span style="color:rgb(216, 203, 251)">Check for detailed errors</span> in `INFORMATION_SCHEMA.VALIDATE_PIPE_LOAD` to see detailed error messages.
```sql
SELECT * FROM TABLE(INFORMATION_SCHEMA.VALIDATE_PIPE_LOAD(
    PIPE_NAME => 'PIPE_EMPLOYEES_CSV_ERROR',
    START_TIME => DATEADD(HOURS, -4, CURRENT_TIMESTAMP())
));
```
4. <span style="color:rgb(216, 203, 251)">Fix the issues causing the failure</span>.
5. <span style="color:rgb(216, 203, 251)">Re-process the files</span> using `COPY` or re-uploading the updated files to cloud storage.
# Snowpipe costs
Cost can add up, especially if there is a <span style="color:rgb(216, 203, 251)">high volume of very small files being ingested continuously</span>.
- Costs can be monitored by going to `INFORMATION_SCHEMA.PIPE_USAGE_HISTORY` for a maximum of 14 days.
- `ACCOUNT_USAGE.PIPE_USAGE_HISTORY` stores data for 365 days, however there is a lag of up to 3 hours before data shows up.
# Limitations of Snowpipe
- Snowpipe is <span style="color:rgb(216, 203, 251)">not recommended for files that are greater than 250 MB</span>.
- Snowpipe is <span style="color:rgb(216, 203, 251)">near real time and data will be loaded in a few minutes</span> after the file arrives, it's not able to load data in real time.
- Not all `COPY` options work with Snowpipe.
- Snowpipe does <span style="color:rgb(216, 203, 251)">not automatically reprocess files that have failed</span>.
- Snowpipe <span style="color:rgb(216, 203, 251)">does not load partial data files by default</span>, causing files with a few bad rows to be skipped.