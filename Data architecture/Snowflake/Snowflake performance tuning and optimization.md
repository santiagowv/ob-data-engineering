# Data caching
It's the <span style="color:rgb(216, 203, 251)">process of temporarily storing query results or frequently accessed data in memory for reuse</span> by queries leading to time and credit saving.
## Results cache
- Stores the results of <span style="color:rgb(216, 203, 251)">queries that have been previously executed</span>.
- Snowflake <span style="color:rgb(216, 203, 251)">bypasses the need to re-execute the query</span>.
- It does not consume credits and is much faster.
- <span style="color:rgb(216, 203, 251)">Cached results are stored for 24 hours by default</span>, but the cache is invalidated if the underlying data changes.
- It <span style="color:rgb(216, 203, 251)">can be re-used across different sessions</span> in the same account.
- <span style="color:rgb(216, 203, 251)">If the order of the columns or case in the query changes the result cache will not be used</span> because the query is not identical.
- Queries which have <span style="color:rgb(216, 203, 251)">functions that produce nondeterministic results can't use the result cache</span>.
- The results cache is in the cloud services layer of snowflake.
## Local disk cache
- Designed to cache data that may need to be re-read from a cloud storage.
- Stores <span style="color:rgb(216, 203, 251)">data that has been read from Snowflake cloud storage</span> during query execution (Eg: COPY).
- <span style="color:rgb(216, 203, 251)">Local disk cache is in the SSD</span> (Hard drive) storage of the virtual warehouse.
- Snowflake looks for requested data in the local disk cache if and only it is not able to find it in the results cache.
- If data is not found in either of the two caches <span style="color:rgb(216, 203, 251)">it will go back to S3 to fetch the data</span>.
- <span style="color:rgb(216, 203, 251)">Intermediate query results of a complex query is stored in the local disk</span> cache for use if needed.
- The local disk cache <span style="color:rgb(216, 203, 251)">persists as long as the virtual warehouse is running</span>. The local disk cache is lost when the warehouse is suspended or deleted.
## Metadata cache
- Stores information like <span style="color:rgb(216, 203, 251)">table names and their column names</span> in the cache.
- Statistics <span style="color:rgb(216, 203, 251)">like MIN, MAX and row counts are made available from the metadata cache</span> instead of the table.
- <span style="color:rgb(216, 203, 251)">Object dependencies</span> are stored in the metadata cache.
- <span style="color:rgb(216, 203, 251)">Reduces time needed to parse the query</span> as references to tables and columns are available in the cache.
# Micro-partitions
It's a unit of data storage that efficiently <span style="color:rgb(216, 203, 251)">organizes, manages and stores data</span>. It divides the table data into micro-partitions when data is being loaded.
- <span style="color:rgb(216, 203, 251)">Every micro-partition is stored in columnar storage</span>, allowing for efficient compression and faster query performance.
- <span style="color:rgb(216, 203, 251)">Micro-partitions are immutable</span>. New data or updates result in new micro-partitions being created. It <span style="color:rgb(216, 203, 251)">supports features like time travel</span>.
- **Automatic partitioning:** snowflake <span style="color:rgb(216, 203, 251)">automatically creates micro-partitions</span> based on its analysis of the data most suitable for partitioning.
	- <span style="color:rgb(216, 203, 251)">Partitioning is based on how data is naturally clustered during ingestion</span>, such as the order in which the data is loaded.
## Metadata and pruning
It <span style="color:rgb(216, 203, 251)">stores metadata about each micro-partition</span> including information on the range of values for each column. This metadata allows Snowflake to perform partition pruning.
## Size
Each micro-partition <span style="color:rgb(216, 203, 251)">typically ranges from 50 MB to 500 MB</span> of uncompressed data.
# Clustering tables
It's the <span style="color:rgb(216, 203, 251)">equivalent of manual partitioning</span> is the process of explicitly telling Snowflake which column to use to create micro-partitions.
- A table is provided a cluster key (column name) during creation based on which Snowflake will cluster the table.
- They can be created by using the `CLUSTER BY` clause in the create table statement.
- Cluster key can be added to a table using the `ALTER TABLE STATEMENT` post creation.
## Why create a cluster key
- Snowflake generated <span style="color:rgb(216, 203, 251)">micro-partitions are not providing sufficient query performance</span>.
- Efficient query performance for large <span style="color:rgb(216, 203, 251)">tables where queries frequently filer or aggregate data based on specific columns</span>.
## Features of cluster keys
- Only 1 cluster key can be defined on a table, however <span style="color:rgb(216, 203, 251)">a cluster key can have more than 1 column in it</span>.
- If there is more than 1 column in the cluster key, <span style="color:rgb(216, 203, 251)">the data is organized by the first column and then by the second column</span> within the first column.
- Tables greater than <span style="color:rgb(216, 203, 251)">1 TB</span> can be food candidates for clustering. Unless default micro-partitioning is working correctly.
- <span style="color:rgb(216, 203, 251)">Frequent updates and deletes disrupts clustering and micro-partition data</span>. Snowflake works to recluster the data in the partition in the background using automatic clustering.
- Automatic clustering consumes serverless Snowflake credits.
- Larger tables and complex clustering keys <span style="color:rgb(216, 203, 251)">require more compute resources to cluster</span>.
# Scaling policy
- It <span style="color:rgb(216, 203, 251)">refers to how quickly a virtual warehouse will be provisioned when there is a demand for compute</span> because of queries that need to be processed.
- It also <span style="color:rgb(216, 203, 251)">determines how quickly a virtual warehouse will be de-provisioned</span> if the number of queries waiting to be processed fall below a certain threshold.
- It comes into play when multi-cluster warehouse is enabled and operating in auto-scale mode.
## Drivers
- How quickly a query needs to be processed.
- The amount of credits expected to be consumed.
## Types of scaling policies
- Variable <span style="color:rgb(216, 203, 251)">workloads with short spike or increase in demand</span> for compute for a short duration should use economy scaling policy.
- <span style="color:rgb(216, 203, 251)">Stable workloads with short spike or increase in demand</span> for compute for a short duration should use Economy scaling policy.
### Standard (default)
- Prevents/minimizes queuing by favoring <span style="color:rgb(216, 203, 251)">starting additional clusters over conserving credits</span>.
- The first clusters starts immediately when either a<span style="color:rgb(216, 203, 251)"> query is queued</span> or the system detects that there's one more query the currenly-running clusters can execute.
- <span style="color:rgb(216, 203, 251)">Each successive cluster waits to start 20 seconds</span> after the prior one has started.
- Shuts down after 3 consecutive successful checks which <span style="color:rgb(216, 203, 251)">determine whether the load on the least-loaded cluster could be redistributed without spinning up the cluster again</span>.
### Economy
- Conserves credits by favoring keeping running clusters fully-loaded rather than starting additional clusters, which <span style="color:rgb(216, 203, 251)">may result in longer runtimes</span>.
- Starts only if the system estimates there's enough <span style="color:rgb(216, 203, 251)">load to keep the cluster busy for at least 6 minutes</span>.
- Shuts down after 5 to 6 consecutive successful checks which <span style="color:rgb(216, 203, 251)">determine whether the load on the least-loaded cluster could be redistributed without spinning up the cluster again</span>.
# Query acceleration
It's a feature of Snowflake which can be enabled at the warehouse level to <span style="color:rgb(216, 203, 251)">improve complex query peformance</span>.
- <span style="color:rgb(216, 203, 251)">Provides serverless compute</span> to process queries which need additional compute to accelerate query processing.
## Scale factor
It's a <span style="color:rgb(216, 203, 251)">cost control mechanism</span> that allows us to set an upper limit on the amount of compute resources a warehouse can use for the query acceleration service.
![[Pasted image 20261129083308.png]]