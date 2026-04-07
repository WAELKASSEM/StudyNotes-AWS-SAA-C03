* Amazon #Neptune : Fully managed graph database
* Amazon #KeySpaces : Apache Cassandra is an open-source NoSQL distributed database
* Amazon #QLDB: QLDB stands for ”Quantum Ledger Database”, Used to review history of all the changes made to your application data over time.
	* Difference with Amazon Managed Blockchain: no decentralization component, in accordance with financial regulation rules
* Amazon #Timestream : Fully managed, fast, scalable, serverless time series database
* #VMImport / #VMExport : Migrate existing applications into EC2
* AWS #ServerMigrationService (SMS) : Incremental replication of on-premises live servers to AWS
	* Copies your on premises infrastructure to AWS . A process called Lift and shift process .
* AWS #ApplicationDiscoveryService : Gather information about your on-premises servers to plan a migration
	* Agent-Less Discovery : discovers VMs, performance history
	* Agent-Based Discovery : discovers more info like running processes, network connections between processes , CPU usage 
* AWS #Backup : 
	* Backup all storage services
	* supports PITR
	* create Backup policies also known as Backup Plans:  
		* backup frequency 
		* Retention
		* transfer to cold storage
	*  Enforce a WORM (Write Once Read Many) using AWS Backup Vault Lock
	* #DynamoDb has AWS Backup integration by default.

* #CloudFormation – Service Role :  IAM role that allows CloudFormation to create/update/delete stack resources on your behalf, Give ability to users to create/update/delete the stack resources even if they don’t have permissions to work with the resources in the stack, User must have iam:PassRole permissions.
	* Instance Scheduler on AWS : AWS solution deployed through CloudFormation (not a service) • Automatically start/stop your AWS services to reduce costs (up to 70%)
	* The Resources Section is the only required section in a cloud formation template.
*  #VMwareCloudOnAWS enables migration and extension of on-premises VMware environments to the cloud.

- Amazon #AppFlow is a fully-managed integration service that enables you to securely exchange data between software as a service (SaaS) applications, such as Salesforce, and AWS services, such as Amazon Simple Storage Service (Amazon S3) and Amazon Redshift.

- AWS #BatchProcessing lets developers, scientists, and engineers across industries efficiently run hundreds of thousands of batch computing jobs while optimizing compute resources, providing the ability to focus on analyzing results and solving problems.
	- Batch Relies on EC2 instances and doesn't have a time limit like lambda.

- AWS #Outposts is a family of fully managed solutions delivering AWS infrastructure and services to virtually any on-premises or edge location for a truly consistent hybrid experience. Outposts solutions allow you to extend and run native AWS services on premises, and is available in a variety of form factors, from 1U and 2U Outposts servers to 42U Outposts racks, and multiple rack deployments.
* AWS #Wavelength enables developers to build applications that require edge computing infrastructure to deliver low latency to mobile devices and end users or increase the resiliency of their existing edge applications. Wavelength deploys standard AWS compute and storage services to the edge of communications service providers' (CSP) networks. You can extend a virtual private cloud (VPC) to one or more Wavelength Zones. You can then use AWS resources such as Amazon Elastic Compute Cloud (Amazon EC2) instances to run the applications that require low latency or edge resiliency within the Wavelength Zone, while seamlessly communicating back to your existing AWS services deployed in the parent [AWS Region](https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-regions-availability-zones.html).
* #DeviceFarm : Test your applications on cloud devices
* #Pinpoint : targeted notifications to customers
* #HealthDashboard : dashboard for all public health checks. offers a personal dashboard for your health checks and a dashboard for AWS services.
* #Proton : Infrastructure as code templates lifecycle manager.
* #WellArchitectedTool : Guidance for your architecture
* #ElasticTranscoder : cloud media converter
* #MigrationHub : AWS Migration Hub provides a centralized platform to track and manage your migration projects, offering tools and guidance to simplify the migration process to AWS.
* #Artifact : Access to diverse compliance documents
* #CloudHsm : Dedicated hardware for secure key storage and cryptographic operations.
* #Ram : Resource Access Manager is a service that allows you to **securely share your AWS resources** across multiple accounts or within your AWS Organization.

