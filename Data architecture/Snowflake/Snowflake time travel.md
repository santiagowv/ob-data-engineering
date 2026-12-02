Feature that <span style="color:rgb(216, 203, 251)">enables accessing data that has been changed, updated or deleted</span> in the past.
- <span style="color:rgb(216, 203, 251)">Helps restoring data objects (tables, schema and databases)</span> that might have been accidentaly or intentionally deleted or updated.
- It <span style="color:rgb(216, 203, 251)">eliminates the need to perform backups</span> of data in Snowflake.
- <span style="color:rgb(216, 203, 251)">We can create clones of entire tables, schemas and databases</span> at or before specific points in the past.
- Data retention can b set to between 0 and 90 depending on the Snowflake Edition.
- <span style="color:rgb(216, 203, 251)">By default the retention period is 1 day</span> and it can be modified when creating the table or latter with an ALTER statement.
- Data retention period <span style="color:rgb(216, 203, 251)">can be set at the database, schema or table level</span>.
- Maximum amount of time travel permitted for Standard edition and higher is 1 day.
- Maximum amount of time travel permitted for Enterprise edition is 90 days.
- <span style="color:rgb(216, 203, 251)">The longer the time travel more storage space will be occupied</span> to store the data and this will contribute to higher storage costs.