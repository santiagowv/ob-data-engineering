It's used to <span style="color:rgb(216, 203, 251)">load data from Snowflake stages</span> (External or Internal) to tables in Snowflake. It can also be used to unload data from Snowflake tables to external stages or internal stages
- Loads all the files inside the stage to the target table.
- Any file that is loaded to the target table will not be re-loaded if the `COPY` statement is re-run.
![[Pasted image 20261121141804.png|524]]

```sql
COPY INTO HRMS.ETL.EMPLOYEES_COPY FROM @AWS_ETL_CSV_STAGE;
FORCE=TRUE; -- Force file reload even if it creates duplicates 
ON_ERROR=CONTINUE;
```
## Copy options
It <span style="color:rgb(216, 203, 251)">alters the default behavior</span> of the `COPY` statement. The default behavior is that when COPY encounteers an error it aborts the run.