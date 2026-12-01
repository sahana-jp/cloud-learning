# AWS First Principles

### AWS core service category 
* Compute : Running application and workloads
* Storage : Storing and retreiving data
* Database : Structured database management
* Networking : Connectivity and traffic managment
* Security : Protection and access control
* Monitoring : monitoring health of the services

### Main problem S3 solves 
* Unlimites storage in the cloud
Store as much data as you want with no capacity planning or management. 

### Main problem EC2 solves
* On demand servers
Get servers in minutes instead of months with no hardware investment

### Main problem RDS solves
* similiar to EC2
* managed database
* RDS gives us automate database administration.
* Run database without being an database expert.

### Main problem Dynamo DB solves
* Infinite database scale. Database performance remain consistent regardlessof size or traffic. 
* Dynamo DB is more expensive than RDS.This takes away the way we manage and store database. 
* In RDS we can specify size but for Dynamo DB record keeps growing. 

### Main problem VPC (Virtual Private Cloud) solves 
* Provides private cloud network creates completely isolated network environment within public cloud. 
* Get our own network in cloud. That we can manage , we can deploy sevices to , we can connect to the public internet. 
* This gives isolated network 

### Main problem cloud front solves ?
* Global content delivery - serve content quickly to the user anywhere in the world. 

### Main problem IAM solves ?
* Central access control
* How we setup access for everything and anything we go to IAM. 
* IAM is central access control. 
* IAM gives us precise control on who can access where AWS service, across AWS environment.
* To provide access to user we go to IAM.

### Main problem cloud watch solves 
* Visibility of seeing how resources are being used. 
* cloud watch gives us unified visibility, i.e we can see and understand everything that's happening in our AWS environment in single space. 
* Basically it is infrastructure monitoring

### Main problem cloud trail solves 
* Records who did what in AWS environment.
* Cloud Trail records and tells who did what the AWS environment. 

