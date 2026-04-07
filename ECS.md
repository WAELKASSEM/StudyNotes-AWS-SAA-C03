Elastic Container Service

---
#Ecs #Fargate #Eks #AppRunner #App2Container

---
#### Launch Types
  - #EC2: You manage the infrastructure and instances.
  - #Fargate: AWS manages the infrastructure; no instance management required.
#### IAM Roles
- **EC2 Instance Profile** : Handles Docker configuration and secrets; used by EC2 Launch Type.
- **ECS Task Role** : Grants permissions to running instances for accessing AWS services.
#### ECS Service Auto Scaling
automatically increase/decrease number of tasks (tasks has the number of containers running)
		- Scheduled Scaling
		- Step Scaling using #CloudWatch 
		- Target Tracking
- **Scaling for EC2 Launch Type:**
		- ASG Scaling: Scale your ASG based on CPU Utilization.
		- Cluster Provider Scaling: Scales ECS tasks and adds instances based on provisioned capacity.
#### Notes
- #Nlb  recommended only for high throughput / high performance use cases, or to pair it with #PrivateLink
-  You create a task definition , you run tasks that use this definition, each task can have multiple containers running.
- Using #Ecs or #Eks **Anywhere** service allows to run the services on premises.

---

### Elastic Kubernetes Service
- **Node Types:**
		- Self Managed Nodes :Created and maintained by the administrator.
	    - Managed Node Groups : Part of an ASG managed by EKS.
	    - AWS #Fargate Nodes: Serverless Kubernetes nodes managed by AWS.
  - EKS Distro : allows you to have EKS binaries so you can manage them in your own infrastructure.
  - Set up Karpenter 
	  - Install the Kubernetes Metrics Server to the Amazon EKS cluster and activate the Horizontal Pod Autoscaling
	- and Enable, the Cluster Autoscaler for efficient and easy autoscaling

---

### AWS App Runner
- Deploy containers directly to AWS—no infrastructure management required.
- less control though

---

### AWS App2 Container
- CLI tool for migrating applications to the cloud by packaging them into Docker containers and ECS tasks. it does the discovery automatically .....
- For Java and .net

---
