
---
#Athena #Quicksight #Athena-Federated-Query #Redshift #OpenSearch #Emr #Glue #LakeFormation #Flink #DataExchange


---
### Athena  
* Uses standard SQL language to analyze data stored in Amazon S3. Supports CSV, JSON, ORC, Avro, and Parquet. 
* Used with Amazon #Quicksight for reporting/dashboards.
* Useful Tips
	* Use Columnar Data
	* Use Compression
	* Partition datasets in S3 for easy querying on virtual columns : `s3://athena-examples/flight/parquet/year=1991/month=1/day=1/`

---
### Athena Federated Query
 * Allows you to run SQL queries across data stored in relational, non-relational, object, and custom data sources (AWS or on-premises).
 * Uses Data Source Connectors that run on AWS Lambda to run Federated Queries (e.g., CloudWatch Logs, DynamoDB, RDS, …)

---
### Redshift
Redshift is based on PostgreSQL, It’s OLAP .Has a SQL interface for performing the queries. BI tools such as Amazon #Quicksight or #Tableau integrate with it.
* It has Two modes: 
	* Provisioned Cluster : Choose EC2 instance Type and Reserve Instances)
	* Serverless cluster.
* Redshift has Multi-AZ mode for some clusters
* Redshift has incremental snapshots (only what has changed is saved) , Automated: every 8 hours, every 5 GB, or on a schedule. Set retention between 1 to 35 days.
* Load Data into Redshift using #Kinesis-Data-Firehose , #S3 Copy Command, or JDBC Driver.
* Redshift Spectrum : Query data that is already in S3 without loading it.

---
### Amazon OpenSearch
* With OpenSearch, you can search any field, even partial matches. A service used with another database.
* Ingestion from #Kinesis-Data-Firehose , AWS IoT, and #CloudWatch  Logs

---
### Amazon EMR  
EMR stands for “Elastic MapReduce” , EMR helps creating Hadoop clusters (Big Data) to analyze and process vast amount of data.

---
### Amazon Quicksight  
* Serverless machine learning-powered business intelligence service to create interactive dashboards.
* In memory computation using SPICE engine if data is imported into Quicksight. 
* Define  Users (standard version) and Groups (enterprise version) => These users & groups only exist within Quicksight, not IAM !!

---
### Amazon Glue 
Managed  **ETL** service from multiple sources.
* **Data Catalog** : Using crawlers, it extract a lot of information from data and make it available for analysis.
* **Glue Studio** : new GUI to create, run and monitor ETL jobs in Glue
* Glue **DataBrew** : clean and normalize data using pre-built transformation
* **Glue Job Bookmarks** : prevent re-processing old data
* **Glue Streaming** : ETL jobs that run continuously, consuming data from streaming sources.

---
### Amazon Lake Formation 
* Data Lake : central place to have all your data for analytics purposes
* Built on top of AWS Glue
* Fine-grained Access control for your applications (row and column-level)

---
### Amazon Managed Service for Apache Flink 
Flink:  is a framework for processing data streams.
Integrates with : 
* Amazon #Msk (Managed Streaming for Apache Kafka)
* #Kinesis-Data-Streams

---
### Data Exchange
Easily find, subscribe to, and use third-party data in the cloud.
Ingest Data into #S3 , Query Data using #Redshift 

---
### Data Pipeline
Deprecated.

---
