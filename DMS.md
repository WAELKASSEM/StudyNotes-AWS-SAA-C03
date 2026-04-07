Data migration service
#Dms #Ec2 #Sct

---
### Features

* Continuous Data Replication using CDC.
* Supports Homogenous and Heterogenous migrations.
* The source database remains available during the migration. 
* Multi-AZ : Creates Stand by Replication Instance.
### Notes

* You must create an #Ec2 instance to perform the replication tasks. Called replication Instance.
* Heterogenous migrations require #Sct(Schema Conversion Tool), you Convert the Schema once.
* For Heterogenous migrations prefer using #Ec2 compute instances to optimize Data Conversion.

---
