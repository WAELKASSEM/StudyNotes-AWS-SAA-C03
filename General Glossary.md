* **Anycast IP** : all servers hold the same IP address and the client is routed to the nearest one
* **Unicast IP**: one server holds one IP address
* **Top Level Domain TLD** : .com, .us, .in, .gov, .org, …  
* **Second Level Domain**  SLD : amazon.com, google.com, …
* Domain Registrar is not a DNS service. you just buy the domain. may have some DNS features.
* **One way trust** (From A to B) : A can access resources from B but B can't access resources from A.
* **RPO** : Recovery Point , Point in time after-which there is data loss
* **RTO** : Recovery Time, Point in time before-which the application is down
* **OLAP** : online analytical processing (analytics and data warehousing)
* **ETL** : Extract, Transform and load.
* **Edge Computing** : is to process data on edge locations(probably without internet connectivity)
* **CORS** : Cross Origin Resource Sharing
	* Allow requests from web browser on domain1 to domain2
	* use /Options on domain2 to get options for requests coming from domain1
	 `Access-Control-Allow-Methods: GET, PUT, DELETE,Access-Control-Allow-Origin: http://my-bucket-html.s3-website.us-west-2.amazonaws.com'
* Common Ports:
	22 = SSH (Secure Shell) - log into a Linux instance
	21 = FTP (File Transfer Protocol) – upload files into a file share
	22 = SFTP (Secure File Transfer Protocol) – upload files using SSH
	3389= RDP (Remote Desktop Protocol) – log into a Windows instance
* **Highly Available** means that a service or system is **designed to operate continuously with minimal downtime**, even in the face of failures such as hardware problems, Availability Zone outages, or other disruptions.
* **user-level services** and **account-level services** refer to the **scope** at which a service or action is applied—either to individual users within an account or to the entire AWS account itself.
