
---
#Lambda #DynamoDb #ApiGateway #StepFunctions #Cognito

---
### Lambda
* Lambda maximum execution time is 15minutes.
* **Reserved Concurrency** :  limit of parallel executions.
* **Throttling** Behavior : 
	* if synchronous invocation => return Throttle Error - 429  
	* If asynchronous invocation => retry automatically and then go to DLQ.
* **Startup Modes** : 
	* Cold Start : first request for new instances takes more then the rest.
	* Provisioned concurrency : lambda execution environments are kept running, **you pay even while not executing.**
	* Snap Start : Lambda initializes your function , Takes a snapshot of memory and disk state of the initialized function . Snapshot is cached for low-latency access. Improves your Lambda functions performance up to 10x at no extra cost for Java, Python & .NET
* **Lambda At Edge** :
	* Lambda functions written in NodeJS or Python
	* Scales to 1000s of requests/second
	* Viewer Request,Origin Request,Origin Response,Viewer Response.
	* Access to request body
* By default, your Lambda function is launched outside your own #Vpc (in an AWS-owned VPC).
	* Lambda in your VPC : You must define the VPC_ID, the Subnets and the Security Groups. Lambda will create an ENI (Elastic Network Interface) in your subnets.
* Invoking Lambda from #Rds & #Aurora Supported for RDS for PostgreSQL and Aurora MySQL
* You can invoke a lambda using the function url.

---

### DynamoDB
Consists of tables. Each table has rows(items) of max size 400kb. Each row consists of attributes that have different types : Scalar Types, Set Types and Document Types ( List, Map)
* DynamoDB, queries only exist by primary key or indexes
* DynamoDB – Read/Write Capacity Modes :
	* On Demand Mode
	* Provisioned Mode (default): Pay for provisioned Read Capacity Units (RCU) & Write Capacity Units (WCU), can add auto scale RCU and WCU
* DynamoDB Accelerator **DAX** : 
	* Fully-managed, highly available, seamless **in memory** cache for DynamoDB
	* Doesn’t require application logic modification (compatible with existing DynamoDB APIs)
	* it's an **Individual objects cache - Query & Scan cache** unlike other caches like Redis where you store aggregation results.
* DynamoDB – Stream Processing : Ordered stream of item-level modifications (create/update/delete) in a table.
* DynamoDB Global Tables : 
	* Must enable DynamoDB Streams as a pre-requisite
	* Applications can READ and WRITE to the table in any region
	* Active-Active replication
* Backups for disaster recovery:
	* PITR : Point-in-time recovery to any time within the backup window, optionally enabled for the last 35 days
	* OnDemand Backup
* Dynamo DB Has an integration with #S3 for Backups/restore
* Primary Key : Partition Key + Sort Key . Higher number of partitions => better I/O performance and avoids creating a `hot` partition (partition that is a lot more accessed than others)

---
### API Gateway
* Endpoint Types :
	* Private
	*  Regional
	* Edge Optimized (default): For global clients ,Requests are routed through the CloudFront Edge locations (improves latency)  ,The API Gateway still lives in only one region
* Security Types :
	* Custom Domain Name HTTPS security through integration with AWS Certificate Manager (ACM) 
		* If using Edge-Optimized endpoint, then the certificate must be in **us-east-1**,
		* Must setup CNAME or Alias record in #Route53
	* User Authentication through IAM, Cognito, custom logic
	

---
### Step Functions  
Build serverless visual workflow to orchestrate your Lambda functions.
 

---

### Amazon Cognito
* Cognito User Pools CUP:  Create a serverless database of user for your web & mobile apps. Sign in functionality for app users.
* Cognito Identity Pools **Federated Identities** : Get identities for “users” so they obtain temporary AWS credentials . 
	* Users source can be Cognito User Pools, 3rd party logins, etc...

---	