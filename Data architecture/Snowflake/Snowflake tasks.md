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
## Warehouse size
- Tasks can be created with or wihout a warehouse (severless compute).
- Snowflake uses `MEDIUM` warehouse as the default size for serverless tasks.
- We can provide the optional parameter `USER_TASK_MANAGED_INITIAL_WAREHOUSE_SIZE` which will be the <span style="color:rgb(216, 203, 251)">starting compute size for serverless tasks to override the default</span>.
## Create dependencies
Dependencies also known as <span style="color:rgb(216, 203, 251)">parent child relationships between tasks</span> can be created by using the `AFTER` keyword.
- When a task is suspended, <span style="color:rgb(216, 203, 251)">dependent child tasks will not execute</span>.
- Dependency information between tasks can be found in `INFORMATION_SCHEMA.TASK_DEPENDENTS`.
```sql
CREATE OR REPLACE TASK <taskname-two>
    WAREHOUSE = COMPUTE_WH
    AFTER <taskname-one>
AS
    <SQL Statement>;
```
# Monitor tasks
- <span style="color:rgb(216, 203, 251)">Tasks can be monitored by using the</span> `INFORMATION_SCHEMA.TASK_HISTORY` to see the execution status of tasks from the last 7 days.
- <span style="color:rgb(216, 203, 251)">Task data more than 7 days old can be found in</span> `ACCOUNT_USAGE.TASK_HISTORY`, there is a 45 minute lag before data shows up.
- Tasks are automatically suspended when a task fails 10 times we can change this by using the `SUSPEND_TASK_AFTER_NUM_FAILURES` parameter.
- When a task fails <span style="color:rgb(216, 203, 251)">we can get Snowflake to automatically retry the failed tasks</span>. This is turned off by default and can be enable with the `TASK_AUTO_RETRY_ATTEMPTS` parameter.
# Delete a task
Tasks can be deleted by using `DROP TASK<taskname>`.