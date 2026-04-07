Virtual Private Cloud

---
#Vpc #InternetGateway #NatGateway #Nacl #Vpc-Peering #PrivateLink #Vpc-Endpoints #DirectConnect

---


- **Transit Gateways:** Facilitates traffic routing between multiple VPCs, VPNs, and AWS Direct Connect.
- public IPV4 addresses are charged


---
### CIDR
Classless inter domain routing
- IPv4 is on 32 bits hence 4 octets
	- 192.168.0.0/32 => no bit can change
	- 192.168.0.0/31 => 2^(32-31 bits can change) => 192.168.0.0 , 192.168.0.1
	- 192.168.0.0/16 => 2^(32-16 bits can change) => 192.168.0.0 to 192.168.255.255
- IANA established certain common values for IPs : 
	- 10.0.0.0 – 10.255.255.255 (10.0.0.0/8) => in big networks 
	- 172.16.0.0 – 172.31.255.255 (172.16.0.0/12) => AWS default VPC in that range 
	- 192.168.0.0 – 192.168.255.255 (192.168.0.0/16) => e.g., home networks
	- All the rest of the IP addresses on the Internet are Public.
- You can have a soft limit of 5 VPCs in an AWS Region
- Max CIDR per network is 5,
	- Min Value is /28
	- Max Value is /16
	- all are private IPs !
- AWS Reserves 5 addresses in each **subnet**: 
	- Example: if CIDR block 10.0.0.0/24, then reserved IP addresses are: 
		- 10.0.0.0 – Network Address 
		- 10.0.0.1 – reserved by AWS for the VPC router 
		- 10.0.0.2 – reserved by AWS for mapping to Amazon-provided DNS 
		- 10.0.0.3 – reserved by AWS for future use 
		- 10.0.0.255 – Network Broadcast Address. AWS does not support broadcast in a VPC, therefore the address is reserved
	

---
### Internet Gateway 
-  Allows resources (e.g., EC2 instances) in a VPC connect to the Internet 
	- It scales horizontally and is highly available and redundant 
	- Must be created separately from a VPC 
	- One VPC can only be attached to one IGW and vice versa 
	- Internet Gateways on their own do not allow Internet access Route tables must also be edited
	
---
### Bastion Host 
- Instance in your public subnet, that you SSH into, then you connect to your instances in private subnet.

---
### Route Tables 
- we direct traffic using the most specific route that matches the traffic. This is known as the longest prefix match.
- table entry : <Destination,Target> (IP,ARN)

---
### Nat Instance
- Instance in a public subnet that allows instances in a private subnet to access the internet
	- Must disable EC2 setting: Source / destination Check 
	- Must have Elastic IP attached to it 
	- Route Tables must be configured to route traffic from private subnets to the NAT Instance
	- Pre-configured Amazon Linux AMI is available 
	- Inbound: Allow HTTP / HTTPS traffic coming from Private Subnets 
	- Allow SSH from your home network (access is provided through Internet Gateway)
	- Outbound: Allow HTTP / HTTPS traffic to the Internet
	

---
### Nat Gateway
- AWS-managed NAT, higher bandwidth, high availability, no administration
	- Pay per hour for usage and bandwidth 
	- NATGW is created in a specific Availability Zone, uses an Elastic IP 
	- Can’t be used by EC2 instance in the same subnet (only from other subnets) 
	- Requires an IGW (Private Subnet => NATGW => IGW) 
	- 5 Gbps of bandwidth with automatic scaling up to 100 Gbps 
	- No Security Groups to manage / required

---
### NACLs
Network Access Control Lists (NACLs)
- Are stateless, which means that they do not track the state of a connection or session. This implies that if a rule allows specific inbound traffic, the corresponding outbound traffic must be explicitly allowed by another rule. For example, if you allow inbound traffic on port 80, you must also create a separate rule to allow the outbound traffic on port 80. 
- Unlike Security Groups, which are stateful and automatically allow return traffic, NACLs require manual configuration for both inbound and outbound traffic.
-  NACL are like a firewall which control traffic from and to **subnets**  
- One NACL per subnet, new subnets are assigned the Default NACL 
- You define NACL Rules: 
	-  Rules have a number (1-32766), higher precedence with a lower number 
	- First rule match will drive the decision 
	- Example: if you define #100 ALLOW 10.0.0.10/32 and #200 DENY 10.0.0.10/32, the IP address will be allowed because 100 has a higher precedence over 200  
	- The last rule is an asterisk * and denies a request in case of no rule match 
	- AWS recommends adding rules by increment of 100 
- Newly created NACLs will deny everything 
- NACL are a great way of blocking a specific IP address at the subnet level
- Clients connect to a defined port, and expect a response on an **ephemeral port**. hence we must create rules for ephemeral ports too.

---
### VPC Peering 
-  You can create VPC Peering connection between VPCs in different AWS accounts/regions
- You can reference a security group in a peered VPC (works cross accounts – same region)
- Privately connect two VPCs using AWS’ network 
- Must not have overlapping CIDRs 
- VPC Peering connection is NOT transitive (must be established for each VPC that need to communicate with one another) 
- You must update route tables in each VPC’s subnets to ensure EC2 instances can communicate with each other

---

### VPC Endpoints (AWS PrivateLink) 
- Every AWS service is publicly exposed (public URL) 
- VPC Endpoints (powered by AWS PrivateLink) allows you to connect to AWS services using a private network instead of using the public Internet  
- They’re redundant and scale horizontally 
- They remove the need of IGW, NATGW, … to access AWS Services 
- Types of Endpoints 
	- Interface Endpoints (powered by PrivateLink) 
		- Provisions an ENI (virtual network card with a private IP address) as an entry point (must attach a Security Group) 
		- Supports most AWS services 
		- $ per hour + $ per GB of data processed 
	- Gateway Endpoints 
			- Provisions a gateway and must be used as a target in a route table (does not use security groups) 
			- Supports both S3 and DynamoDB 
			- Free
	- AWS public services are services accessible via public endpoints. You don't always need VPC endpoints to use them, but using VPC endpoints can improve security and sometimes performance.
	

---
### VPC flow log
- VPC Flow Log Syntax 	`
 `<version><account-id><interface-id><srcaddr><dstaddr><srcport><dstport><protocol><packets><bytes><start><end><action><log-status>`
	can be dumped to CloudWatch Logs and S3

### VPN
refers to the connection between your VPC and your own on-premises network. Site-to-Site VPN supports Internet Protocol security (IPsec) VPN connections.
#### AWS VPN Cloud Hub 
Provide secure communication between multiple sites, if you have multiple VPN connections
#### AWS Site-to-Site VPN
* Customer Gateway (CGW)
* Virtual Private Gateway (VGW)
	* enable Route Propagation for the Virtual Private Gateway in the route table that is associated with your subnets to not configure vpn routes manually.
	* You can attach multiple CGW to VGW , this increases tunnels count but is not useful unless for failover. to increase active tunnels count ECMP (equal cost multi path routing) use transit gateway.
#### AWS Direct Connect  
 Traffic isn't on public internet. It's a physical connection , so data is private combine it with VPN.
* Customer Gateway ->AWS Direct Connect Endpoint -> VPC
* Customer Gateway ->AWS Direct Connect Endpoint -> **Direct Connect Gateway** -> **Multiple** VPC
* Connection Types:
	* Dedicated Connections: Request made to AWS first
	* Hosted Connections: Connection requests are made via AWS Direct Connect Partners
	* Lead times are often longer than 1 month to establish a new connection
* Direct connect traffic is not encrypted in transit but is private. add VPN for extra security

---

### Transit Gateway
* For having transitive peering between thousands of VPC and on-premises, hub-and-spoke (star) connection
* Supports IP Multicast (not supported by any other AWS service)
* Route Tables: limit which VPC can talk with other VPC

---

### Egress only Internet Gateway 
Internet Gateway for IPV6, instances with ipv6 can then directly access internet , no need for NAT because all ipv6 are public.

---
### VPC Subnet Sharing

> The **account that owns the VPC** (the **owner**) shares **one or more subnets** with other AWS **accounts** (called **participants**) using **AWS Resource Access Manager (RAM)**.

Once a subnet is shared:

- ✅ **Participants can:**
    
    - Launch and manage their own resources (EC2, RDS, etc.) in the shared subnets.
        
    - View and modify **only their own** resources.
        
- ❌ **Participants cannot:**
    
    - Modify or view the VPC itself (route tables, IGW, NACLs, etc.).
        
    - Access or interfere with **resources belonging to other participants** or the **VPC owner**.
        

> 🔁 Since all resources live in the **same VPC**, **routing is much simpler** — no VPC peering, NAT between VPCs, or Transit Gateway needed.

---

