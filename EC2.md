Elastic Cloud Compute

---
#Ec2 #Efs #Ebs #ComputeOptimizer

---

### Fast Snapshot restore
Restoring an EBS snapshot to an existing EC2 instance is not directly supported by AWS. For fast restore , there is the Fast Snapshot restore feature
* Normally, when you create a new EBS volume from a snapshot, **The data isn't fully loaded right away.**
- Instead, the data is lazily loaded from Amazon #S3 (where snapshots are stored).
- The first time you access each block of the volume, there's **higher latency** (slower performance), because the data has to be pulled from the snapshot source.
- With **Fast Snapshot Restore (FSR)** : The volume is **fully initialized** when it's created. There's **no delay** when accessing any block of data. The volume performs at its **maximum provisioned speed** from the start.

---
### EFS
EFS is significantly more **expensive** than #S3 for storing large volumes of static or infrequently accessed data.
You pay for storage _and_ throughput, so it’s not cost-effective for mostly-read or infrequently accessed catalogs.
- EFS is only Linux based Ami compatible, capacity scales automatically
- EFS performance modes :
	- Performance mode : General and Max/IO
	- Throughput mode : Bursting, Provisioned, elastic
- EFS Storage Tiers : Standard, IA, Archive (same as s3 for pricing logic) => maximum days for lifecycle policies is 365 days.
- EFS Availability : Standard (Multi AZ) and One AZ

---
### EBS
* EBS volume types: [Amazon EBS volume types - Amazon EBS](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html) 
- Only SSD volumes can be used as boot volumes.
- Only io1/io2 can use  EBS multi attach feature but with with a cluster aware file system. 
	- Note : The volume queue length is the number of pending I/O requests for a device. The Maximum Ratio is 50:1 for io1 , a 10gib devices offers a max I/O of 500 IOPS.
- EBS-Encryption is preserved on copy restore etc... ( Encryption state is unchanged)
- You can change EBS volume types in production.
$$
IOPS = Throughput / Block Size
$$
* For io1 provisioned IOPS we use this formula : 
$$
	 IOPS  = 50 * Storage
$$
* For io2 provisioned IOPS we use this formula 
	$$ IOPS = 500 * Storage $$

| Storage | Max Storage(Tb) | Max Throughput(Mb/s) | Max IOPS |
| ------- | --------------- | -------------------- | -------- |
| gp3     | 16              | 1000                 | 16000    |
| io1     | 16              | 1000                 | 64000    |
| io2     | 64              | 4000                 | 256000   |


---
### EC2 Features
* EC2 has two storage types: 
	* Network-attached: EBS and EFS 
	* Hardware: EC2 Instance Store => is a high performance disk but ephemeral (lost when ec2 is terminated or shut down) - instances that have instance store are the **i** family
- EC2 user-data script runs with root privileges and only when the instance is started.
- EC2 has 3 main family types : compute, storage and memory
- EC2 instance connect : connect to your instance from the browser
- For EC2 windows and Linux on demand : billing is per second, for other OS billing is by the hour.
- EC2 Public-IP changes on reboot, if you want a fixed IP , use Elastic-IP.(up to 5 per account)
- An EC2 instance communicates on the network using an ENI (elastic network interface), something that shares the properties of a virtual network card. hence an ENI can be moved across instances. ENI is bound to one AZ. Security groups are a property of the eni.
- EC2-Hibernate is equivalent to SLEEP on your windows PC : OS State is preserved on the **Encrypted EBS** Volume then restored. Hibernation doesn't pass 60 days. (Available for OnDemand ,Reserved , and Spot instances), requires to be explicitly enabled.
- EC2 default EBS is deleted on termination unless chosen otherwise
---
### Instance Types
- EC2 convertible reserved instance :  like reserved but can you can change the instance type, OS, tenancy=physical host etc.
- EC2 savings plan : like Reserved instance but family and region cannot change and you commit to a workload billed at dollar/hour.
- EC2 dedicated host : a server with ec2 support dedicated to customer
- EC2 dedicated-instance: your ec2 instance run on dedicated hardware , but without placement control and can change on reboot.
- EC2 reserved instance : reserve instances for 1 or 3 years.
- EC2 capacity reservation : Reserve capacity in a specific AZ, charged with on demand rate.
- EC2 Spot Instances Strategies: 
	- spot block : are a type of Spot Instance that runs continuously for a specified duration, ranging from 1 to 6 hours. Unlike regular Spot Instances, Spot Blocks are not interrupted during their specified duration, providing more stability for your workload.
	- max spot price.
- EC2 Spot Instances can be reserved via a fleet that follows the following strategies: 
	- capacity optimized
	- price optimized
	- diversified
	- price and capacity optimized 
	

---
### Placement Groups 
- Cluster Placement Group : Enable Enhanced Networking for faster throughput between instances. Adding instances later might cause capacity error because not enough space on the same hardware. Restart all instances together to migrate them to another set of hardware.
- Spread Placement Group :
	- Spread means on multiple AZ
	- Instances in the same AZ and belonging to the same placement group are on different hardware. Hence an important restriction (7 instance per AZ max for the same placement group)
- Partition-Placement-Group :
		- On multiple AZs
		- 7 partition per AZ , and each partition has multiple ec2 instances. instances of different partitions do not share the same physical hardware.
	

---
### AMI
- AMI or amazon machine image are built for a specific region but can be copied across regions.
- To copy an AMI to another account : Launch Permission, add the target account id.

---
### Compute Optimizer
Rightsizing recommendations for #Ec2, #Ebs, #Lambda and #Ecs on Fargate.

---

### Networking

* ENI : Elastic Network Interface, a Logical component for most of your networking needs.
* ENA : The Elastic Network Adapter is a physical component designed to provide Enhanced Networking to your EC2 instances.
* EFA : The Elastic Fabric Adapter is an Elastic Network Adapters (ENAs) with additional OS-bypass capabilities. This allows customers to run high levels of inter-instance communication, such as HPC applications on AWS at scale on. Used with **Cluster Placement Group** often.
