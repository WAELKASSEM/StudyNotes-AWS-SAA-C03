Relational Database Service

---
#Rds #Aurora #Aurora-Serverless #Aurora-Global #Babelfish #ElastiCache #ElastiCache

---

#### Features
* Cross region read replicas.
* RDS Storage-Auto-Scaling used for unpredictable workload. but you have to set maximum-storage-threshold.
* RDS-Custom: full admin access to the underlying OS and the database . Managed Oracle and Microsoft SQL Server Database with OS and database customization. Allows SSH.
* Supports Sync Replication
* RDS Automated-Backups last for 1-35 days , set 0 to disable.
* Has Support For Enhanced Monitoring.
* Multi-Az Db has synchronous replication.

#### Notes
* No network-fees for synchronization with read replicas in the same region.
* RDS Has Standby Instance , Aurora doesn't.
* Moving an RDS from single AZ to multi-AZ happens with zero-downtime.
* Restoring RDS/Aurora creates a new database.
* RDS proxy is never publicly accessible (must be accessed from VPC) 
* IAM DB Authentication only supported for MySQL and PgSQL
* RDS Oracle doesn't have support for RMAN

---
### Aurora

#### Features
* Has pgsql and mysql drivers only
* Support for cross region replication
* Automated-failover for master in less than 30 seconds
* Aurora has **quorum** based read/writes : 
	* 4 instances need to validate the write operation.
	* 3 instances need to validate the read operation
	* data is spread on 6 instances across 3
* Has support for Custom Endpoints
* #Aurora-Serverless : Automated database instantiation and auto- scaling based on actual usage. Pay by the second, sometimes cost effective.
* #Aurora-Global 1 primary region and up to 5 secondary regions.
* #Aurora-Machine-Learning :  fraud detection, ads targeting, sentiment analysis, product recommendations (out of the box machine learning for your aurora )
* Aurora Automated-Backups last for 1-35 days, cannot be disabled.
* Has Support for RDS proxy.
	
	
#### Notes
* Aurora is more expensive
* Aurora storage grows in increments of 10 up to 128**TB**
* #Babelfish Allows Aurora PostgreSQL to understand commands targeted for MS SQL Server (T-SQL)
* Restoring Aurora creates a new database.
* Aurora Database Cloning is **faster** than snapshot & restore
	* Uses  **copy on write** protocol : Initially, the new DB cluster uses the same data volume as the original DB cluster (fast and efficient – no copying is needed) • When updates are made to the new DB cluster data, then additional storage is allocated and data is copied to be separated

---

### ElasticCache 
#### Redis
* Supports Sets and Sorted Sets.
* Data Durability using AOF (append only file) persistence.

#### Memcache
* Backup and restore Serverless
* Non-persistent
* No-high-availability (replication)
* Multi-node for partitioning of data (sharding)
* Auto Discovery : the ability for client programs to automatically identify all of the nodes in a cache cluster, and to initiate and maintain connections to all of these nodes.

---
