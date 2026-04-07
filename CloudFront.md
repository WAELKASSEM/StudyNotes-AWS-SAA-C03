Amazon's Content Delivery Network

---
#S3 #EC2 #ALB  #NLB #CloudFront 

---
### Origins

* #S3 bucket : using **OAC** (origin access control policies)
* VPC-Origin ( #Ec2, #Alb, #Nlb)
* Custom Origin (HTTP) 


---
### Functions

* Lightweight functions written in JavaScript
* Used to change Viewer requests and responses
* Sub-ms startup times, millions of requests/second
* No Access to request body
* Max Execution time less than a second

---
### NOTES

* Blocklist and Allowlist
* CloudFront is in **us-east-1**
* CloudFront to internet is Cheaper than S3 to Internet
* S3 to CloudFront is close to being free.
* Use **signed cookies** for the following cases:
	* You want to provide access to multiple restricted files
	* You don’t want to change your current URLs.
* Implement an origin failover by creating an origin group that includes two origins

---

