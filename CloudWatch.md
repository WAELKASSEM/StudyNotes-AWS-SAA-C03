
---
#CloudWatch #CloudWatch-Logs-Subscriptions #EventBridge  #CloudTrail 
#Config #Xray

---

### CloudWatch
#### Metric
* Dimension : is an attribute of a metric (instance id, environment, etc…) (up to 30 dimensions)
* Metrics have timestamps
* Metrics belong to namespaces
* Can create CloudWatch dashboards of metrics
* Can create CloudWatch Custom Metrics
* **Streams** : 
	* Stream Continuously the metrics to a kinesis data firehose then its destination
	* Stream Continuously the metrics to a 3rd party like Data dog
	* Metrics data is numerical
* LogGroups :  arbitrary name, usually representing an application
#### Sources
* #VPC Flow Logs
* SDK
* #Route53 DNS Logs
* #CloudTrail logs
* #Lambda Logs
* Elastic #Beanstalk
* #EC2 
* #ApiGateway
#### Log Insights
* It’s a query engine, not a real-time engine
* Search and analyze log data stored in CloudWatch Logs
#### Exports and Logs Subscriptions

* #S3 Export : Not real time, The API call is `CreateExportTask`
* #CloudWatch-Logs-Subscriptions : Get a real-time log events from CloudWatch Logs, Send to Kinesis Data Streams, Kinesis Data Firehose, or Lambda. Has support for a Subscription Filter => a textual pattern based filter.
*  #Cross-Account Subscription – send log events to resources in a different
* #EC2 : you need to run a cloud-watch agent to send logs 
	* CloudWatch Logs **Agent** & **Unified** Agent  are for EC2 and on premises servers
		* Unified collects additional server metrics (RAM)
		* Centralized configuration using #SSM Parameter Store
#### Alarm Targets :
* Send notification to #SNS
* Trigger Auto Scaling Action
* Stop, Terminate, Reboot, or Recover an #EC2 Instance
* 1 Alarm = 1 metric , you can create composite alarm.
### Other Types of insights:
* CloudWatch **Application Insights** :
	* Automatic dashboard to troubleshoot your application and related AWS services
* CloudWatch **Contributors Insights**:
	* Find “Top-N” Contributors through CloudWatch Logs
* CloudWatch **Lambda Insights**
* CloudWatch **Container Insights**

---
### Event Bridge
Formerly CloudWatch Events

#### Event Bus Types :
* Default: for AWS Services (build failed, new user,...)
* Partner Event Bus : Datadog and zendesk
* Custom Event Bus: for custom apps.
#### Notes :
* Schema Registry : EventBridge can analyze the events in your bus and infer the schema.
* To aggregate all events from your AWS Organization in a single AWS account or AWS region use a resource based policy on a specific event bus


---

### CloudTrail : 
Get an history of events / API calls made within your AWS Account by: CLI , SDK, AWS Services, Console
#### Cloud Trail Events Type : 
* Management Events
* Data Events: -not logged by default -(lambda invoke, s3 actions)
* Cloud Trail  Insights Events: continuously analyzes write events to detect unusual patterns . Anomalies appear in the CloudTrail console. Event is sent to Amazon S3. An #EventBridge event is generated (for automation needs)
* Events are stored for 90 days in CloudTrail
* Can Log Events to CloudWatch logs or S3.

---
### Config  
Helps **record configurations and changes over time** ,it's a per region service.
* AWS Config Rules does not prevent actions from happening **NoDeny**
* Automate remediation of non-compliant resources using #SSM(Systems Manager) Automation Documents.
* AWS Config has a managed rule named acm-certificate-expiration-check to check for **expiring certificates** (configurable number of days) 
* **CloudTrail**: logs _the event_ (who changed what)
- **Config**: records _the resulting state_ of the resource

---
### XRAY 
Receive trace data from your applications. Compile data from your AWS resources to determine bottlenecks in your cloud architecture. Trace user requests through your application while meeting your security and compliance objectives. Remove data silos and get the information you need to improve user experience and reduce downtime. It's aws telemetry and observability framework.