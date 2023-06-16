# Amazon RDS 

RDS stands for Relational Database Service. It’s managed Database service, that uses SQL query language. It allows the creation of a database in the cloud that is managed by AWS.Amazon Relational Database Service (Amazon RDS) is a collection of managed services that makes it simple to set up, operate, and scale databases in the cloud. It supports six different databases including a commercial option such as SQL Server and Oracle, with RDS your database operations are managed by AWS, leaving your team free to focus on innovation. Amazon RDS handles instance failover, data backups, and software updates

This article provides a basic overview of RDS and step-by-step guidance for creating an RDS database and replicas.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/1dae06ff-9f5e-4b9d-b136-87b3f3e2798c)

## RDS Components

## 1. DB Instances

A DB instance is an isolated database environment in the Amazon Web Services Cloud. The basic building block of Amazon RDS is the DB instance.

DB instances can contain one or more user-created databases. You can have up to 40 Amazon RDS DB instances

## DB Instance Classes

Amazon RDS supports three types of instance classes

A. Standard classes (includes m classes)

B. Memory optimized classes (includes r and x classes)

C. Burstable classes (includes t classes)

## 2. DB engines

A DB engine is the specific relational database software that runs on your DB instance. Amazon RDS currently supports the following engines:

1. MariaDB

2. Microsoft SQL Server

3. MySQL

4. Oracle

5. PostgreSQL

Each DB engine has its own supported features, and each version of a DB engine can include specific features.

## 3. Amazon RDS storage

Amazon RDS uses Elastic Block Storage (EBS) volume for DB and logs storage

There are three types of storage in Amazon RDS

General Purpose SSD (also known as gp2 and gp3)

1. General Purpose SSD storage offers cost-effective storage that is acceptable for most database workloads that aren’t latency sensitive.

2. Provisioned IOPS SSD (also known as io1)

Provisioned IOPS storage is a storage type that delivers predictable performance and consistently low latency.

3. Magnetic (also known as standard)

Amazon RDS also supports magnetic storage for backward compatibility.

## 4. AWS RDS Security

At -rest Encryption( for data stored in the databases and is not moving through networks)

1. Database master & replicas encryption using AWS KMS must be defined at launch time.

2. If the master is not encrypted, the read replicas cannot be encrypted

To encrypt an UN-encrypted DB, go through a DB snapshot & restore it as encrypted.

In flight Encryption (For data that moves over a network.)

TLS-ready by default, use the AWS TLS root certificate client side

IAM Authentication
IAM roles to connect to your DB

Security Groups
Control Network Access to your RDS DB

## 5. RDS Storage Auto Scaling

Helps you to Increase storage on your RDS DB instance dynamically.

When RDS detects you are running out of free database storage, it scales automatically.

Need to set maximum storage threshold(maximum limit for DB storage)

Automatically modify storage if:

1. Free storage is less than 10% of allocated storage

2. low storage lasts at least 5 minutes

3. 6 hours have passed since last modifications

You cannot SSH into your instance.

Because its manages service, we do not have access to underlying ec2 instance

Use cases Of RDS : 

Web and mobile applications
Enterprise applications
Online games
Various versions of Amazon RDS and Amazon Aurora are used by start-ups for powerful and scalable applications on AWS.

## Read replicas

Read replicas, as the name suggests, help scale reads. We can create up to 5 read replicas within the same AZ, across AZs, or across regions.
Amazon RDS uses the asynchronous replication method for the DB engine to update the read replica whenever there is a change to the primary DB instance.
Read replicas are used for only reads (SELECT) Not INSERT, UPDATE, DELETE.

 ![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/3058f709-5d3d-4359-8862-90e0568b6e28)

Network Cost

In AWS there is a network cost when data goes from one AZ to another For RDS read replicas with the same region, you don’t pay that fee

## Amazon RDS Multi-AZ

Amazon RDS automatically creates a primary database (DB) instance
Replicate every single change in Master DB, whenever an application write anything in master DB that change also needs to also be in standby DB
We get only DNS name in case there is any issue in the master there will be automatically fail-over to standby DB.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/fe49ea95-e26d-4338-b775-a79c550f22f4)

# creating AWS RDS Instance

Follow the below step for creating your own AWS RDS Instance

To get started, navigate to the Amazon RDS Console. On the main page, Select the region in which you want to create a DB ap-south-1. 

Amazon RDS Console >> Click on Create :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/85ddff1b-1004-46aa-92cb-7ca81177e771)

Click on the Create database to create a new database. This initiates the database creation wizard. The database creation wizard includes templates to make it easier to configure the settings for your Amazon RDS database.

Choose a database creation method : Standard create : This will set all of the configuration options, including ones for availability, security, backups, and maintenance. 

Engine options : We are selecting "MySQL" here.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/1fedc6b2-383a-4e3b-ab67-23a628c9bb30)

MySQL Community : The MySQL you wish to choose. Engine Version : MySQL 5.7.42

Templates : Choose a sample template to meet your use case.

1. If you are creating this database to use in production, you should choose the production template. Here you have full control over every option.

2. If you wanted to have a free tier setup, you would select the Free tier option, this would pre-select some options for the free tiers.

3. If you had a dev-test environment, then it would pre-select the option for dev-test.

Here, we’ll modify every option, Hence I’m going to use  "free tier" as a template

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/d39d4c52-b1ad-472f-a3e0-610da6ef4a01)

In the Settings section, give your database a name, and set the master user name and password. Make sure to write it down because you need them to connect to your database.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/9a9cb781-8f59-4f25-93f2-687f561387c2)

Next, choose the database instance size.

This is the size of the underlying EC2 instance.

We have three classes

1. Standard classes

2. Memory-optimized classes

3. Burstable classes.

and within it, You should make this choice based on your estimated capacity. If you want to increase or decrease your database instance size in the future, Amazon RDS allows you to do that easily.

It will incur some downtime to change your database size. Here selecting as a burstable class and including previous generation classes. Choose db.t2.micro, which is within the free tier.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/15f005c3-54f0-4445-b468-83c93e2f3ab2)

Next, configure the storage options for your Amazon RDS database.

There are two storage options in Amazon RDS: general purpose and provisioned IOPS, or I/O operations per second.
Now for storage type, if you are in production, use an Io1 type of EBS volume
Here will use gp2 type of volume which is within the free tier, and has lower performance.


We can also enable storage Auto Scaling, which will automatically increase the size of the EBS volume in case we are starting to near a threshold.we want to remain within the free tier, going to use Do not create a standby Instance, but if you want to have a standby database instance, choose to Create a standby instance

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/2aac5055-6e37-4d82-ab8e-374739187e49)

Now for connectivity, we have two options

1. Don’t Connect to an EC2 Compute Resources

2. Connect to EC2 Compute Resources,

This is in case you wanted to make sure that there is connectivity between a specified EC2 instance and your RDS database. The configuration in terms of networking will be done automatically, So you don’t have to handle security groups.

As we are going to look at all the options. So selecting don’t connect to an EC2 compute resource.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/fd4207f4-558a-47ac-89f9-3e884aac0a22)

Choose the VPC. The VPC defines the virtual networking environment for this DB instance : We are selecting Default VPC.[After a database is created, you can't change its VPC.] 

DB subnet groupInfo : Choose the DB subnet group. The DB subnet group defines which subnets and IP ranges the DB instance can use in the VPC that you selected. Default 
 
If you want to have public access, here I want to access this database from my own computer, hence selecting yes.

Public access : RDS assigns a public IP address to the database.  Amazon EC2 instances and other resources outside of the VPC can connect to your database. Resources inside the VPC can also connect to the database. Choose one or more VPC security groups that specify which resources can connect to the database. 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/58e11013-5854-4b79-a9d4-daefc125e42b)

Next, we need to choose or create a security group. Here I’m selecting the existing security group ""Freedome".

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/92d257ad-1d69-4e01-aaa1-b707b8a78c52)

RDS Proxy: RDS Proxy is a fully managed, highly available database proxy that improves application scalability, resiliency, and security. We are not selecting it here.

 The port to connect to the database on MySQL is 3306.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/64ee600e-1229-4728-b3be-657b0bd05b6b)

In terms of database authentication, We are providing Password authentication : Authenticates using database passwords.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/afc4fc1c-81d8-4def-a8ad-bf23ca237f64)

There are some additional configuration options you can configure, including settings for backups, monitoring, maintenance, and automated upgrades. The default settings work for most situations.

Here, we are setting Initial database name under "Database options", Amazon RDS create a database in the DB during the launch time itself.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/51c36f92-b7f4-4191-910e-2986e2ce8ced)

We are enabling the backup, which creates a point-in-time snapshot of your database. This will create the snapshot of your EBS volume. Not the databases alone. 

In order to create read replicas, Backup option need to be enabled.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/59df4924-4c96-49f0-a5eb-e9d37ffe7151)

Deletion protection : Enable deletion protection will Protects the database from being deleted accidentally. While this option is enabled, you can’t delete the database.

The end of the database creation wizard shows you the estimated monthly costs for your database instance. Click on Create database to create your database instance.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/1e8809d0-13dc-457f-8d77-9575fda5996e)
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/e6bfb415-2a88-4916-893d-a6addffbd1bf)

When your database is ready to use, its Status is Available. Endpoint is required for connecting to RDS DB
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/ad0cd69a-5597-476b-abf3-065d2da86e52)
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/0b5507d1-c43c-4167-a751-dd167fc30869)

Now we are going to connect the MYSQL Server we have created using the DB end point.

The database "wordpress" is created during the launch itself.
 
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/da2d3cf2-5904-4db2-a27a-00c5a5ef4431)

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/21a242b1-673e-472e-a1d6-3e3d6136b59c)

# Creating  Read replicas :

 Now we are going to create the read replicas : 

A read replica is a read-only copy of a DB instance. You can reduce the load on your primary DB instance by routing queries from your applications to the read replica. In this way, you can elastically scale out beyond the capacity constraints of a single DB instance for read-heavy database workloads.

To create the read replica of the Database, 

Click on the database you have created >> Actions >> Click on Create read replica.

Through this option, we are creating a replica DB instance from a source DB instance. This new DB instance will have the source DB instance's DB security groups and DB parameter groups.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/d7ae8591-c0e1-48d0-a358-a0e9ec73864d)


Provide DB instance identifier : DB instance identifier. This is the unique key that identifies a DB instance. This parameter is stored as a lowercase string (for example, mydbinstance) : zomato-read-11

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/baf7f9af-4a5e-45fc-88c6-58e92e3488f5)

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/f19c535f-f8bb-4ca4-b430-3c2cc20a84cc)

Availability : Single DB instance : Creates a writer DB instance with no reader DB instances.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/792f3386-de3f-48dd-bf7c-fe4e33505dc4)

Public access : Publicly accessible

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/b323bad9-03f5-4cc0-91f0-307131a20254)

Database authentication : Password authentication : Authenticates using database passwords. The DB username and password will be same as the Original DB configuration.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/223fb4ff-eac6-4162-84e3-dce49ce7807a)

There are some additional configuration options you can configure, including settings for backups, monitoring, maintenance, and automated upgrades. The default settings work for most situations.

Click on Create Replica.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/68e2fba6-a3c7-4c0f-9c49-4305c4146da3)

The read  Replica has been created.

The endpoint and connectivity details are shown :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/63122ad3-3ee8-4c28-89c8-a207d5028d8e)

We can try connecting the replica DB "zomato-read-11" and check the Database details : 

the replica is connecting fine with end point and the main DB instance data is present in the replica server also.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/1b515d06-bef0-4ff4-9ade-dc5e0ff07415)

Through the same method, we are going to create the second read replica "zomato-read-2" of main DB "zomato".

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/581f9fd3-c07e-4793-983e-65c368731620)

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/c5b95a24-07c8-4b20-975b-276354e6ca8c)
 
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/2712f513-2f74-46df-96a8-c809fe99e4f4)

Same as by default :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/8b86afe8-8242-464d-be9f-971f11e1ff90)

Single DB instance : Creates a writer DB instance with no reader DB instances.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/481e293d-229a-45a2-be80-113f875008d6)

Connectivity Settings :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/00c9d987-e2e1-400a-8ed1-5e12628cb6ed)

Now click on "create read replica"

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/1d0ff832-f80a-46f9-9a48-7ddd9cff2936)

The second read replica "zomato-read-2" also has been created.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/41955d28-15e2-47d7-969f-4920d7b10418)

We can try connecting the replica DB "zomato-read-2" and check the Database details : 

The replica is connecting fine with end point and the main DB instance data is present in the replica server also.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/3d295334-65de-4d81-90c1-689ecdbe489d)

Now we can upload some database contents to main DB "zomato" and  can test the replication.

Created a Database "Organization" . Then we have created a table "employees" inside the table and inserted the data in it.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/228f84a8-c18c-4652-a19e-ce4831527d22)
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/f37b278e-7fed-41c6-ac43-c6496701eff1)

Now if we check the read replicas, we can see the same data in those database also.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/f7a253cf-d369-475b-906d-dc32b96ff80a)

If we try to insert the data to replica databases, it will show error as the database is a read replica. We can not write data to it.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/016ec56e-021c-4e9b-913c-666a090b7e63)

# Load Balancing Read Replicas

Now we can load balance the read replica databases using route 53 weighted routing.

As there is no option to attach read replica Databases directly to a load balancer, We can only load balance read replica Databases using weighted routing. 

For that move to Route53 feature available in AWS console.

Route53  >> Hosted Zones >> nisichandra.in >> Create Record


![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/dea1d596-61d4-4634-bb87-c870b6c08933)

We need to create a CNAME Record with Weighted routing policy.

Record name : db
Value : End point of Read Replica 1 [zomato-read-11] : zomato-read-11.cjvahdghnb7i.ap-south-1.rds.amazonaws.com 
Routing policy : Weighted
Record ID : zomato-read-replica11

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/cf2e1efe-68f2-4e02-a32f-dfa62dd84c70)

Click on "Create Another record" and add CNAME and Weighted routing for  replica 2.


Record name : db
Value : End point of Read Replica 2 [zomato-read-2] : zomato-read-2.cjvahdghnb7i.ap-south-1.rds.amazonaws.com
Routing policy : Weighted
Record ID : zomato-read-replica11
and click on "Create records"

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/eb596a89-7e97-410b-9c87-dfc066a19093)

Now the records has been added :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/f4d82d7b-278a-46a4-b783-4bee7dbab8e9)

We can connect to database using the subdomain name we have created "db.nisichandra.in"

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/39f1bb4e-04a1-47d4-8750-5fd88e13f0c0)

The replicas will work based on a round robin algorithm, whenever the clients request comes.

