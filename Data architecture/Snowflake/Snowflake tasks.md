Tasks are <span style="color:rgb(216, 203, 251)">Snowflake's implementation of job scheduling and orchestration</span> where we can run DML, DDL, DROP and invoke stored procedures with the CALL statement based on a schedule.
- Tasks <span style="color:rgb(216, 203, 251)">can run at cyclic intervals</span>. Eg: `SCHEDULE='1 minute'`.
- Tasks <span style="color:rgb(216, 203, 251)">can be scheduled using cron</span>.
- Tasks <span style="color:rgb(216, 203, 251)">can poll a stream to check data</span> and execute SQL statements if there's data in it.
- Creates parent child relationship called <span style="color:rgb(216, 203, 251)">DAG</span>.
- Tasks <span style="color:rgb(216, 203, 251)">cannot create dependencies with external systems</span>.
- Can have a <span style="color:rgb(216, 203, 251)">maximum of 1 SQL statement associated with it</span>.
- Tasks can run for a <span style="color:rgb(216, 203, 251)">maximum of 60 minutes</span> after which it will be aborted.
- It can have a <span style="color:rgb(216, 203, 251)">maximum of 1000 tasks</span> including the root task.
- A task can have a <span style="color:rgb(216, 203, 251)">maximum of 100 child tasks and 100 parent tasks</span>.
![[Pasted image 20261121151624.png|655]]
# Create a task
- When a task is created is <span style="color:rgb(216, 203, 251)">inactive by default</span>.
- We can enable a task by using `ALTER TASK<taskname> RESUME`.
- We can disable or suspend a task by using `ALTER TASK<taskname> SUSPEND`.
- Tasks can be manually executed with the `EXECUTE TASK<taskname>`.
- We can see the current status of task with `DESCRIBE TASK<taskname>`.
- Tasks don't have overlapping executions enable by default we can enable it by using the `ALLOW_OVERLAPPING_EXECUTION` parameter.
```sql
CREATE OR REPLACE TASK <taskname-one>
    WAREHOUSE = COMPUTE_WH
    SCHEDULE = '1 MINUTE'
AS
    <SQL Statement>;
```
## Create a task with no schedule
```sql
CREATE OR REPLACE TASK TASK_CREATE_TABLE
WAREOUSE = COMPUTE_WH
AS
CREATE OR REPLACE TABLE SCHEDULE.EMPLOYEES_NOSCHEDULE
AS
SELECT * FROM HR.EMPLOYEES;
```
## Warehouse size
- Tasks can be created with or wihout a warehouse (severless compute).
- Snowflake uses `MEDIUM` warehouse as the default size for serverless tasks.
- We can provide the optional parameter `USER_TASK_MANAGED_INITIAL_WAREHOUSE_SIZE` which will be the <span style="color:rgb(216, 203, 251)">starting compute size for serverless tasks to override the default</span>.
## Create a multi-sql task
There are two ways of doing it.
### Sql scripting
```sql
CREATE OR REPLACE TASK TASK_CREATE_TABLE
    WAREHOUSE = COMPUTE_WH
    SCHEDULE = '1 MINUTE'
AS
BEGIN

    CREATE OR REPLACE TABLE SCHEDULE.EMPLOYEES_MULTISQL_BLOCK AS
    SELECT *
    FROM HR.EMPLOYEES
    WHERE 1 = 2;

    INSERT INTO SCHEDULE.EMPLOYEES_MULTISQL_BLOCK (
        EMPLOYEE_ID, FIRST_NAME, LAST_NAME, EMAIL, PHONE_NUMBER,
        HIRE_DATE, JOB_ID, SALARY, COMMISSION_PCT, MANAGER_ID, DEPARTMENT_ID
    )
    VALUES (
        209, 'JACK', 'ADAMS', 'JADAMS', '011.44.1644.429264',
        TO_DATE('23-04-2006', 'DD-MM-YYYY'), 'SA_REP', 8400, .20, 149, 80
    );

END;
```
### Stored procedure call
```sql
CREATE OR REPLACE PROCEDURE SCHEDULE.SP_TASK_CREATE_TABLE()
    RETURNS STRING
    LANGUAGE SQL
AS
BEGIN

    CREATE OR REPLACE TABLE SCHEDULE.EMPLOYEES_MULTISQL_SP AS
    SELECT *
    FROM HR.EMPLOYEES
    WHERE 1 = 2;

    INSERT INTO SCHEDULE.EMPLOYEES_MULTISQL_SP (
        EMPLOYEE_ID, FIRST_NAME, LAST_NAME, EMAIL, PHONE_NUMBER,
        HIRE_DATE, JOB_ID, SALARY, COMMISSION_PCT, MANAGER_ID, DEPARTMENT_ID
    )
    VALUES (
        209, 'JACK', 'SMITH', 'JSMITH', '011.44.1644.429264',
        TO_DATE('23-04-2006', 'DD-MM-YYYY'), 'SA_REP', 8400, .20, 149, 80
    );

END;

CREATE OR REPLACE TASK TASK_CREATE_TABLE
    WAREHOUSE = COMPUTE_WH
    SCHEDULE = '10 MINUTE'
AS
    CALL SCHEDULE.SP_TASK_CREATE_TABLE();
```
## Create task with when clause
```sql
CREATE OR REPLACE TASK TASK_CREATE_TABLE
    WAREHOUSE = COMPUTE_WH
    SCHEDULE = '10 MINUTE'
    WHEN CURRENT_DATE = TO_DATE('1-MAY-2045')
AS
    CREATE OR REPLACE TABLE SCHEDULE.EMPLOYEES AS
    SELECT * FROM HR.EMPLOYEES;
```
## Create dependencies
Dependencies also known as <span style="color:rgb(216, 203, 251)">parent child relationships between tasks</span> can be created by using the `AFTER` keyword.
- When the root task is suspended, subsequent scheduled executions of its dependent tasks are also prevented.
- Child tasks should be resumed before resuming the root task, we can use `SELECT SYSTEM$TASK_DEPENDENTS_ENABLE('TASK_ROOT_LVL0')` or manually enable each subtask.
- Dependency information between tasks can be found in `INFORMATION_SCHEMA.TASK_DEPENDENTS`.
```sql
CREATE OR REPLACE TASK <taskname-two>
    WAREHOUSE = COMPUTE_WH
    AFTER <taskname-one>
AS
    <SQL Statement>;
```
## Create a finalize task
A finalizer task is defined using the `FINALIZE` keyword. It <span style="color:rgb(216, 203, 251)">executes after all tasks in a task graph have completed, regardless of whether they succeeded or failed</span>. Commonly used for:
- Sending execution notifications.
- Logging execution results.
- Cleaning up temporary resources.
```sql
CREATE OR REPLACE TASK TASK_LOG_FINALIZE
    WAREHOUSE = COMPUTE_WH
    FINALIZE = TASK_ROOT_LVL0
AS
    INSERT INTO TASK_LOG (TASK_LOG_TEXT, LAST_INSERTED_TS)
    VALUES ('TASK EXECUTION OF ROOT TASK IS COMPLETE', CURRENT_TIMESTAMP);
```
# Monitor tasks
- <span style="color:rgb(216, 203, 251)">Tasks can be monitored by using the</span> `INFORMATION_SCHEMA.TASK_HISTORY` to see the execution status of tasks from the last 7 days.
- <span style="color:rgb(216, 203, 251)">Task data more than 7 days old can be found in</span> `ACCOUNT_USAGE.TASK_HISTORY`, there is a 45 minute lag before data shows up.
- Tasks are automatically suspended when a task fails 10 times we can change this by using the `SUSPEND_TASK_AFTER_NUM_FAILURES` parameter.
- When a task fails <span style="color:rgb(216, 203, 251)">we can get Snowflake to automatically retry the failed tasks</span>. This is turned off by default and can be enable with the `TASK_AUTO_RETRY_ATTEMPTS` parameter.
## Find task dependencies
<span style="color:rgb(216, 203, 251)">Retrieves the tasks that depend on a specified task</span>. Setting RECURSIVE => TRUE returns all direct and indirect dependencies, while FALSE returns only immediate child tasks.
```sql
SELECT * FROM TABLE (INFORMATION_SCHEMA.TASK_DEPENDENTS(TASK_NAME=>'TASK_ROOT_LVL0', RECURSIVE =>TRUE));
```
# Delete a task
Tasks can be deleted by using `DROP TASK<taskname>`.