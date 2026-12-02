# Bulk loading
It's the process of loading source system data file in batches from cloud storage to tables in Snowflake at <span style="color:rgb(216, 203, 251)">regular intervals of time</span>.
- Bulk loading uses COPY statement.
- Set up a scheduler to run the COPY in an interval.
- Data latency is higher.
- It's a simpler and lower cost option.
- Supports JSON, AVRO, ORC, PARQUET, XML and CSV.
# Near real time loading
Refers to process of frequently <span style="color:rgb(216, 203, 251)">ingesting data into tables with low latency</span>.
- It's <span style="color:rgb(216, 203, 251)">event driven</span> and runs on the occurrence of the event which is the arrival of a file on cloud storage.
- Near real time loading is <span style="color:rgb(216, 203, 251)">done with Snowpipe</span> in Snowflake.
- Files processed in near real time loads tend to be <span style="color:rgb(216, 203, 251)">smaller than those used in bulk loads</span>.
- <span style="color:rgb(216, 203, 251)">Credit savings</span> in cases when files appear intermittently.
# Real time loading
Involves <span style="color:rgb(216, 203, 251)">continuously ingesting data into snowflake tables</span> immediately as it is created or updated in the source systems.
- Latency is a few seconds.
- There is <span style="color:rgb(216, 203, 251)">no scheduling</span>.
- It's done with the help of <span style="color:rgb(216, 203, 251)">Apache Kafka</span> and using a Snowflake connector for Apache Kafka.
- <span style="color:rgb(216, 203, 251)">Higher cost</span> when compared to builk loading and near real time loading.
- Only supports Avro and JSON file formats.
# Data unload
It's the <span style="color:rgb(216, 203, 251)">process of exporting data</span> also known as unloading data from Snowflake tables to external storage.
- Unloading data uses the COPY statement.
- Join multiple tables in the COPY statement.
- Unloading data supports COPY options:
	- OVERWRITE = TRUE
	- SINGLE = TRUE|FALSE
	- HEADER = TRUE|FALSE
	- MAX_FILE_SIZE
	- COMPRESSION = GZIP|BZ2|NONE|AUTO
- Data can be unloaded in Snowflake in the following formats.
	- CSV.
	- Parquet.
	- JSON.
	- ORC.
	- XML.
	- Avro.