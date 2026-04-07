
---
#Kms #Ssm #SecretsManager #Acm #Waf #Shield #FirewallManager
#GuardDuty #Inspector #NetworkFirewall #SecurityHub

---

### KMS 
Key Management Service
#### Types of KMS Keys
* AWS Owned Keys => you can't access
* AWS Managed Key: free => you can only see
* Customer managed keys(CMS) created in KMS
* Customer managed keys(CMS) imported
* KMS Multi Region are NOT global => Primary + Replicas

---
### SSM
AWS Systems Manager - Parameter Store
* Version tracking of configurations / secrets
* Optional Seamless Encryption using KMS
*  Secure storage for configuration and secrets
* Offers a Standard (free tier) and an advanced.
* Parameters Policies are for advanced only (i.e. TTL)
* Use AWS Systems Manager Session Manager to establish a remote SSH session.
* Use Patch when you want to patch OS packages to multiple EC2 instances.
* Run Command to patch everything including third party software.

---
### AWS Secrets Manager 
*  Integration with Amazon #RDS 
* Capability to Force Rotation of secrets every X days
* Multi Region Secrets :
	* Secrets Manager keeps read replicas in sync with the primary Secret
	* Ability to promote a read replica Secret to a standalone Secret

---
### ACM
AWS Certificate Manager ACM
* Free of charge for public TLS certificates
* Integrations with :
	* APIs on #ApiGateway 
	* #CloudFront Distributions
	* #Elb 
	* **NOT** with #EC2 directly
* You Can request certificates :
	* by performing a DNS validation process : Add a CNAME to your DNS on the domain registrar . [view how here]([python 3.x - How to validate domain with AWS certificate manager - Stack Overflow](https://stackoverflow.com/questions/53022605/how-to-validate-domain-with-aws-certificate-manager))
	* Or Import certificates , this doesn't have auto renewal , alerts start before 45 days (customizable.)

---
### WAF 
Web Application Firewall
Protects your web applications from common web exploits (Layer 7)
* Deploy on 
	* #Alb 
	* #ApiGateway 
	* #CloudFront 
	* #AppSync GraphQL API *
	* #Cognito User Pool
* Define **Web ACL** (Web Access Control List) Rules
	* IP Set: up to 10,000 IP addresses – use multiple Rules for more IPs 
	* HTTP headers, HTTP body, or URI strings Protects from common attack - SQL injection and Cross-Site Scripting (XSS) 
	* Size constraints, geo-match (block countries) 
	* Rate-based rules (to count occurrences of events) – for DDoS protection 
	* Web ACL are **Regional** except for #CloudFront 
	* A rule group is a reusable set of rules that you can add to a web ACL

---

### AWS Shield  
Layer 4
* **AWS Shield Standard**: 
		* Free service that is activated for every AWS customer 
		* Provides protection from attacks such as SYN/UDP Floods, Reflection attacks and other layer 3/layer 4 attacks
* **AWS Shield Advanced** :  
	* Optional DDoS mitigation service ($3,000 per month per organization) => this deploys WAF automatically
	* Protect against more sophisticated attack on Amazon EC2, Elastic Load Balancing (ELB), Amazon CloudFront, AWS Global Accelerator, and Route 53 
	* 24/7 access to AWS DDoS response team (DRP) 
	* Protect against higher fees during usage spikes due to DDoS • 
	* Shield Advanced automatic application layer DDoS mitigation automatically creates, evaluates and deploys AWS #WAF rules to mitigate layer 7 attacks
	

---
### AWS Firewall Manager:
* Manage Rules in all accounts of an AWS Organization
	* Rules are applied to new resources as they are created (good for compliance) across all and future accounts in your Organization
	* Examples : 
		* Amazon #Route53 Resolver DNS Firewall
		* AWS Network Firewall ( #Vpc Level)
		* Security Groups for #Ec2
		* AWS Shield Advanced 
		* WAF rules
	

---
### Amazon Guard Duty 
* Intelligent Threat discovery to protect your AWS Account
* Uses Machine Learning algorithms, anomaly detection, 3rd party data
	*  Input data includes: 
		* CloudTrail Logs 
		* VPC Flow Logs  
		* DNS Logs – compromised EC2 instances sending encoded data within DNS queries 
	*  Can protect against Crypto Currency attacks (has a dedicated “finding” for it)

---
### Amazon Inspector
*  only for #Ec2 instances, Container Images & #Lambda functions
*  Continuous scanning of the infrastructure, only when needed
*  Package vulnerabilities (EC2, ECR & Lambda) – database of CVE 
* Network reachability (EC2)

---


### AWS NetworkFireWall 
From Layer 3 to Layer 7 protection, Protect your entire Amazon VPC, inspect packets for malware inside your vpc and outgoing packets too.

---

### AWS Security Hub
is a comprehensive security service that provides a unified view of your security state across AWS accounts and services, helping you identify and **prioritize security issues.**
