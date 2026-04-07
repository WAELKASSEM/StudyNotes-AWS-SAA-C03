
---
#SnowBall #Fsx #StorageGateway #TransferFamily #DataSync

---
#### Snowball Edge
Snowball Edge has two families compute and storage optimized
* Snow cone / Snowball / Snowmobile

---
### AmazonFSx
Launch 3rd party high-performance file systems on AWS

* AmazonFSx for Windows (File Server) : Can be mounted on Linux #Ec2 instances, SMB protocol support. Doesn't support block storage
* AmazonFSx for **Lustre** (Linux Cluster) : Seamless integration with #S3, can be **used** from on-premises servers (VPN or Direct Connect). High Performance Computing (HPC)
	* Has Two modes 
		* Scratch File System => no data replication,
		* Persistent File System => data replication.
* AmazonFSx for **NetApp ONTAP** : File System compatible with NFS, SMB, iSCSI protocol(block level storage emulator). Works with multiple OS and  cloud services.
* AmazonFSx for OpenZFS : Same as ONTAP but only supports NFS

---
### Storage Gateway
Bridge between on-premises data and cloud data
* **S3 File Gateway** : Most recently used data is cached in the file gateway (NFS and SMB file systems).
* **FSx File Gateway** : Local cache for frequently accessed data, Native access to AmazonFSx for Windows File Server.
* **Volume Gateway** : Block storage using iSCSI protocol backed by #S3, #Ebs snapshots are generated on cloud.
* **Tape Gateway** : For Magnetic Tapes, Backups to #S3.
* SMB Protocol has integration with Active Directory (AD) for user authentication

---

### AWS Transfer Family
A fully-managed service for file transfers into and out of Amazon #S3 or Amazon #Efs using the FTP protocol
* AWS Transfer for FTP
* AWS Transfer for FTPS (FTP over SSL)
* AWS Transfer for SFTP 

---

### AWS Data sync 
used to transfer data on premises to AWS or from AWS to AWS while preserving permissions
* Can transfer directly to #S3 **glacier**
* cannot filter data by creation date.