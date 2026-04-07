Amazon's DNS. 53 in reference to DNS port.

---
#Route53

---
### DNS Record Types

*  A : maps a hostname to IPv4
* AAAA : maps a hostname to IPv6 
* CNAME : maps a hostname to another hostname (only for non root domain name)
			* The CNAME points to **another hostname**, and that hostname **must ultimately resolve to an A or AAAA record**,
			* Can’t create a CNAME record for the top node of a DNS namespace (Zone Apex) 
			* Example: you can’t create for example.com, but you can create for www.example.com
* NS : Name Servers for the Hosted Zone - Control how traffic is routed for a domain
* All record types require a TTL
---
### Features 

* Authoritative DNS : customer can update DNS records.
* Alias Record Type (A or AAAA) :  Points a hostname to an AWS resource(DNS Name). it's free of charge and supports native health checks. works with root domain name too. No TTL support as changes are automatically detected. 
* Hosted-Zones : A container for records that define how to route traffic to a domain and its subdomains. 
	* Public-Hosted-Zones – contains records that specify how to route traffic on the Internet (public domain names).
	* Private-Hosted-Zones – contain records that specify how you route traffic within one or more VPCs (private domain names)
---
### Alias Records Supported Targets: 

* Elastic Load Balancers #Alb
* #CloudFront Distributions
* #ApiGateway
* #ElasticBeanstalk environments
* #S3 Websites
* #VPC Interface Endpoints
* #GlobalAccelerator accelerator
* #Route53 record in the same hosted zone
* You cannot set an ALIAS record for an #Ec2 DNS name
---
### Routing Policies:

* Simple : no health checks, can return multiple A/AAAA records.
* Weighted : health checks, 0% for a record stops traffic for a resource.
* Latency-Based : health checks, latency measured on traffic between users and AWS regions.
* Geolocation
* Geo-proximity : requires using traffic flow, can add bias.
* IP-Based
---
### Notes
* Each record In Route53  must be in a **hosted zone**.
* Route 53 HTTP-Health-Checks are only available for public resources. Because, Route 53 Health Checkers are outside of your #VPC .
* To Health Check a private resource : Create a #CloudWatch metric + alarm and configure the health checkers to check the alarm.
---
