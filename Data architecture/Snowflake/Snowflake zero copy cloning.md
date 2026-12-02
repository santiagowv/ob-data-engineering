It's a feature that <span style="color:rgb(216, 203, 251)">allows us to create a copy of a database, schema or table instantly</span> without duplicating the underlying data.
- Data is not replicated, the cloned table will use the same data from the source table.
- When a database or schema is clone all objects inside are also cloned.
# What are the advantages of Zero Copy Cloning
## Instant creation and time saving
<span style="color:rgb(216, 203, 251)">Cloning is instantaenous and is a metadata operation</span> because it does not involve copyin data. The clone <span style="color:rgb(216, 203, 251)">references the same micro-partitions as the original object</span>.
## No additional storage costs initially
<span style="color:rgb(216, 203, 251)">Additional storage is needed only when data changes</span> in either the original table or the clone.
## Credit saving
Since it's a metadata operation, there is no credit consumption.
## Zero copy with time travel
We can create a database, schema or table with the state of the data in the past.
# Zero copy cloning use cases
## Refreshing lower environments
<span style="color:rgb(216, 203, 251)">Lower environments like DEV and QA need regular refreshing</span> with data from PROD. Zero Copy cloning can be used to create a new DEV and QA database and the older one can be dropped.
## Data needed beyond time travel expiration
If we need to <span style="color:rgb(216, 203, 251)">store a copy of a database, schema or table beyond 90 days</span> we can use Zero Copy cloning to create a never expiring copy of the data.
## Need for static data
<span style="color:rgb(216, 203, 251)">Execution of AI/ML generally needs static data</span> if it runs on changing data it will lead to model instability.
# Priviliges inheritance in Zero copy cloning
- When cloning a table <span style="color:rgb(216, 203, 251)">the access privileges granted on the source table is not inherited by the cloned table</span>.
- When cloning a database or schema <span style="color:rgb(216, 203, 251)">all child objects contained in the cloned database or schema inherit all the priviliges</span>.
- The database or schema does not inherit the priviliges granted on the source container.
