
---
#Kinesis #Kinesis-Data-Streams #Kinesis-Data-Firehose #Kinesis-Data-Analytics 
#Kinesis-Video-Streams 

---
### Data Stream

#### Features
* Data retention is up to 365 days, **can't delete data**.
* Consumers can replay data.
* Capacity Modes
	* On-demand mode
		* Pay per stream per hour & data in/out per GB
	* Provisioned mode : **you provision shards essentially**
		* Choose number of shards
		* Each shard gets 1MB/s in (or 1000 records per second)
		* Each shard gets 2MB/s out
		* You pay per shard provisioned per hour
* Kinesis guarantees ordering of records with the same **Partition Key**.

#### Notes 

* **Shard**  is the base throughput unit of a Kinesis data stream.
* **Record** is the data structure that is sent to shards. Its size is up to 1MB. A record consists of partition key , hash (optional), data blob up to 1mb.
* A Kinesis Client Library (KCL) is to read data from shards
* A Kinesis Producer Library (KPL) is to write data to shards
 ```python
response = kinesis.put_record(
    StreamName=stream_name,
    Data=data.encode('utf-8'),
    PartitionKey=partition_key
)
```

---
### Kinesis Data Firehose
Also known as : AWS Data Firehose

-  Easiest way to **load streaming data into AWS services** or 3rd parties like:
        - Amazon #S3
        - Amazon #Redshift
        - Amazon #OpenSearch
        - #Splunk: another observability platform.
- Supports data transformation with  #Lambda.
- Near real time with buffering capability based on size / time

---
### Kinesis Data Analytics

* Supports two main types of applications:
	* Run SQL queries on streaming data in real time.
	* Run **Apache Flink** apps (Java, Scala ,python written apps using the Flink framework) for advanced stream processing.
- Use cases: real-time dashboards, alerts, and monitoring.

---
