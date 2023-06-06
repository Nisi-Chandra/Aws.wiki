# Introduction :

Amazon Elastic Block Store (EBS) is an easy-to-use, scalable, high-performance block-storage service designed for Amazon Elastic Compute Cloud (Amazon EC2). It is a major disk management service provided by Amazon Web services (AWS).
 
# Amazon Elastic Block Store (EBS):

Amazon Elastic Block Store (EBS) is a block-level storage service provided by Amazon Web Services (AWS). It offers persistent and durable block storage volumes that can be attached to Amazon EC2 instances. EBS volumes provide storage for applications, databases, and operating systems, similar to a traditional hard drive.

Elastic Volumes is the main key feature of EBS volumes. With Elastic Volumes, we can dynamically resize EBS volumes without stopping the associated EC2 instance. This allows us to easily increase or decrease storage capacity as per the customer changing needs, providing flexibility and cost optimization.

# EBS root volume 

The "root EBS volume" is the volume created along with the Ec2 instance during instance launch time. Root volume contain OS and application files. We can increase the root volume and additional volume online.  Please note that Amazon does not provide support for reducing the EBS volume.

# Instance Creation : 

First of all, we are going to create an EC2 Instance "webserver" with 8 GB root volume.

1. Create an EC2 Instance

Step 1 : IN AWS console, Under Instances >> Create Instances:

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/8d56de8c-ce2d-4ea1-9f9f-217e32ab11ea)

Step 2 : Creating the Instance named : Webserver 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/cdf35c87-a4bf-4f78-a33a-ba1648431e22)

Step 3 : Application and OS image : Default Amazon Linux Image 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/7e04ddac-130c-425b-969f-2ebc0e219c44)

Step 4 : Instance type : t2.micro

Step 5 : Key Pair : We need to provide the key pair to Amazon EC2 when we create the instance, and then use that key pair to authenticate when you connect to the instance. Create a new key pair or use the existing key pair.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/e3c3bb82-44cc-4d34-8a8c-5658e2c8b94a)

Step 6 : Storage : Default  8 Gb root volume

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/b84b1403-5930-464c-a7e7-697cfe7b0531)

Step 7 : Provide a user data script to install httpd service in the instance and enable the same. The click on Launch configuration.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/1f44f6c9-cc8b-40bc-a2ee-0af9877e3a8c)

Step 8 : Now the Instance has been launched. We can verify the instance Apache installation using public DNS name. We will get the Default page "It Works". We can also put a sample website contents in /var/www/html folder and access the public DNS name to display the website. 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/774c6cf5-e19d-4169-99d0-478ca9828da8)

Step 9 : Website files uploaded to /var/www/html folder : 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/2a729e73-3e21-4107-af9b-b297a8420d0b)

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/e474f05d-2e5b-4c2b-bcb8-4f86adc76707)

Step 10 : Disk structure 

The created EC2 Instance has the disk structure as shown in the below picture.

It has a xvda 8 GB disk [Root EBS volume ] and 3 partitions ; in that xvda1 is mounted to / partition. The / partition contains all the OS and application related files.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/b72ec06e-a16e-4249-b782-84593ffe8164)

# Use Case Scenarios :

Now we will see some of the use case scenarios with EBS volumes management : 
 
# Use case : 1 

Use case : 1  Mount the Apache document root directory /var/www/html folder to an additional 1 GB EBS Volume.

![EC2-image-1](https://github.com/Nisi-Chandra/Aws/assets/134756912/fb32d8df-1a06-4306-a4b0-206f99b26c07)

Here, we will be adding an additional 1 GB EBS Volume to the Instance and mounting Apache Document root separately to it.

The EC2 instance and the EBS volume storage server [ from where the EBS  volume storage created for the instance] are should be in the same Availability Zone. Here note that, we need to add the additional 1 GB volume to the instance ; from the same Availability Zone.

Step 1 : Confirm the Availability Zone where the Instance has been launched. : ap-south-1a ; Mumbai Region. 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/edcaf13e-30a5-402d-9052-6c89dfd2865a)

Step 2 : Create the additional 1 GB volume :

You may find the Disk creating option "Volume" Under Elastic Block Store Option Available under EC2 Console.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/aa1b9c87-c94c-4a04-8a89-dbb668595f83)

The existing Instance root volumes will be displayed over there. Click on "Create Volume" to create the volume.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/460e7617-b173-437c-8d24-d767b0a54a57)

Step 2 :  Volume type : Default Option : General Purpose SSD (gp2) . General Purpose SSD (gp2 and gp3) volumes support a minimum size of 1 GiB and a maximum size of 16 TiB (16,384 GiB).

Step 3 : Size : 1 GB

Step 4 : Availability Zone : ap-south-1a

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/4f4082e9-5961-46c3-8986-bda469a52566)

Step 5 : Tag : Name : Webserver-docroot . Tags are a good way to organize and display AWS resources in the AWS Management Console.
 
Step 6: Click on create
 
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/3945e441-ee14-4334-9d97-fedd942f9eef)

Now the 1 GB Volume has been created; and it is not connected to any instances.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/47c5a04b-6e37-4e49-95f2-250172f728b4)

The next step is to attach the 1 GB additional Volume to the instances "webserver" we created.

Step 7: Right click on the new Volume created and click on Attach Volume.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/f0653032-78f3-47d8-8e64-0cd1972342a2)

Step 8 : In the Instance section, Select the Instance "Webserver" from the dropdown options. 

Step 9 : Device Name : Default : /dev/sdf : AWS Recommended device names for Linux: /dev/sda1 for root volume. /dev/sd[f-p] for data volumes.

Step 10 : Then Click on Attach Volume.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/4407c93a-ca5f-40bf-85a8-7a9eefe10c18)

Step 11 : Now the volume will be attached to the instance. We can check the same by lsblk command:

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/b70005bd-67f4-4ce7-8edf-6ffea29d43da)

Step 12 : Next, we will need to partition the attached drive xvdf:

 Command : sudo fdisk /dev/xvdf 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/b640bb06-f38f-4c93-9e9c-50eccad71a50)

Step 13 : Formatting the drive /dev/xvdf1 :

 Command : sudo mkfs -t ext4 /dev/xvdf1

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/345d94c7-d242-4d23-abc3-89a47b950876)

Step 14 : Mounting the drive : /dev/xvdf1

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/9ec5a24c-4501-46f7-a411-7f9d46f68e96)

Step 15 : Verify the disk usage :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/8b3541de-0c7b-4d93-b1ae-9115fd016931)

Now we have added 1 GB additional volume to an EC2 Instance and mounted /var/www/html to that volume.

# Use case 2

## Increasing additional volume size :

Here we are increasing the EBS volume size from 1 GB to 2 GB.

In Aws, we can expand the EBS volume size online. The volume size can be expanded, when the disk is in use. 

Also we need to aware that in AWS console, there is no provision to shrink the EBS volume size. 

## Important note : During the disk expansion, we need to keep in mind that, once the disk is expanded, it will be locked for next 6 hours time for any further expansions. We can not do any expansion operations within the 6 hours time.

As this is the Aws default setup, we have to make sure that, we are expanding the disk to the required size during the initial expansion.  

A pictorial representation of EBS volume, Partition and Filesystem of 1 GB.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/e1f339cd-db59-4a43-a5ea-41120a3dc292)

## Increasing the EBS volume size from 1 GB to 2 GB.

Steps  1 :  In Aws console,  Elastic Block Store >> "Volume" you may identify the additional volume created "webserver-docroot". Right click , you may find the Modify Volume option 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/6cb36fb6-7ad4-425c-842a-a212e8bc7b31)

Steps 2 : You may change the volume size from 1 GB to 2 GB and click on Modify option.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/4cdbdced-43e0-4855-a696-4dc40e8f6bcd)

After you increase the size of an EBS volume  you must use file system–specific commands to extend the file system to the new, larger size. You can do this as soon as the volume enters the optimizing state.

To extend a file system on Linux we need to extend the partition first then the filesystem.

Steps 3 : Click on modify and proceed further.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/b6993777-c580-44ff-8737-b429a2965aca)

Now once you check the disk details, we can see that the disk size is increased. But not the filesystem and data (df -h) 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/67e76575-1cbf-4467-adea-6986809789a8)

Steps 4 : Now we need to expand the partition size :  

To extend the partition, we need to use the growpart command and specify the partition to extend.

sudo growpart /dev/xvdf   1

We can see that the disk size ( from amazon console) and partition size ( using growpart command ) are expanded to 2 GB. The disk usage df -h output is still showing 1 GB of size. 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/827ce421-c355-4ad2-9af5-6a035dd6bc43)

We need to note that the df -h output always shows the filesystem size. So now we need to increase the filesystem size. 

Since the EBS volume contain data, we can not use reformat disk option, as it will wipe out all the data in the drive. In order to decide the filesystem expansion,  we need to know the filesystem type.

Steps 5 :Filesytem type can be viewed using below command.

 sudo lsblk -f

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/7c3b8f7d-2f4c-43c0-8e0c-bb7b16fc3fce)

Steps 6 :In order to increase the ext4 filesystem, we need to use "resize2fs" command. 

After resize2fs command, we can see that the disk space has been expanded. 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/6e3319ea-59f4-4e9f-8e27-8f78973cd179)

# Use case : 2 

## Root volume expansion.

Here, we are considering increasing webserver instance root volume 8 GB to 10 GB.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/b144c8c7-0262-47b7-801e-82f1aa371e0a)

Step 1 : First of all, we need to identify the webserver instance root volume from EC2 console >> EBS Block Store >> volume section. There will be multiple 8 GiB root volumes available under volume section based on the instances you have in your EC2 console >> Instances.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/95336ea9-2ea3-4f15-ada6-6a49610dea54)

Step 2 : We can find the root volume of Ec2 Instance from Instance >> Select Webserver Instance >> Storage Section >> Identify the Volume ID for "/dev/xvda" device.
 
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/1ab111bf-2a71-4425-ade0-1f02a1e0dc7f)

Step 3 : Once we click on that volume ID, we can directly move to that particular root volume to mange it. Now right click, you may see modify volume option.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/c18c4cbb-070d-40d2-b935-3ed23ef57b6c)

Step 4 : Now we can update the required disk size 10 GB and click on modify to upgrade the disk.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/57062d52-18d0-42e0-8e19-114bd237299c)

Step 5: Now the disk has been modified from amazon console.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/5e0ab667-c705-4b2a-9826-eee65ab3fbc7)

Step 6 : We can verify the same from the server as below :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/5c3c1922-8cfc-4241-9e5f-038211ff35f5)

Step 7 : The next action is to extend the partition /dev/xvda1 

As we done before, the partition can be resized using growpart command.

sudo growpart /dev/xvda 1

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/6dc1b81c-2422-4dee-a586-44abb14a115e)

Step 8 : Now we need to extend the filesystem. It is always recommended to check and confirm the filesystem type before proceeding with filesystem expansions.

 Here we can check the filesystem type using lsblk -f command :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/48d9b556-78b4-4b26-be9c-b34612fa01e5)

Here the filesystem type is xfs. For xfs filesystem, we should use "xfs_growfs".   We can use resize2fs command for ext2, ext3, ext4  filesystem expansions.

Syntax:

 xfs_growfs [options] mount-point

 Command : sudo xfs_growfs  -d /

Here / is the mount point of /sda1 partition.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/9d34ff8a-ef05-4f27-b150-d8605d5e325d)


# Special Use case 3 : 

## Decreasing Additional Volume size from 2 GB to 1 GB:

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/c707bfc2-0163-432d-b945-e649057665f1)

Currently there is no option to decrease the volume size from Amazon console. However we can opt for a different method that will result in volume reduction. Sometimes customers attach large size of EBS volume during purchase and often required to  reduce the size as part of cost optimization. We can opt this method to reduce the additional volume disk size of an EC2 instance to reduce the Amazon billing.

We can have a look on this tricky method :

Here we are reducing the 2 GB volume to 1 GB size.

Step 1 : Create a new volume : 

We can create the additional 1 GB volume from EC12 console >> Elastic Block Store >> Create Volume

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/4d487ef5-b4e4-4fcc-883a-15f74514fd28)

Step 2 :  Now we need to attach this 1 GB volume to the instance webserver.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/47682f1c-bd16-4317-8a29-e3bc798c6980)
 
Select the Instance "webserver" from Drop down Menu and attach the volume to the Instance. Here the device name displayed in the AWS console is /dev/sdg. here the letter "s" will be replaced with "xv"; so the device name in the instance is /dev/xvdg internally.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/f5f2db72-2ee1-4100-b7fd-75f4e0622717)

We can check the attached disk from instance using lsblk command.

We can see that  a new volume of 1 Gb size "xvdg" has been attached to the instance. 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/6c487f4f-6ebe-498b-9376-c5d0ec59c633)

Step 3 : Partition the disk

We need to partition the /dev/xvdg disk  : 

 sudo fdisk /dev/xvdg

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/a7fbdc16-227d-4284-aa5a-e950254bbdf9)

The partition has been created.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/3f71e3e1-acb7-46e2-9bc4-94730781fbf4)

Step 4 :  Disk formatting of /dev/xvdg 

sudo mkfs -t ext4 /dev/xvdg1

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/8ad14792-6d98-4eb5-8568-19101a03d635)

Step 5 : Mount the /dev/xvdg to temporary mount point /mnt

sudo mount /dev/xvdg1 /mnt

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/14f723ff-482f-43d4-872f-5993b266213f)

Step 6 : Copy the data in the additional volume 2 Gb to /mnt

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/09ef4a2b-b852-478f-b821-bd2868b1cbbe)

Step 7 :  Stop HTTP service as the /var/www/html/ and /mnt/ data to keep in sync.

sudo systemctl stop httpd.service

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/281dada6-66ac-4af0-8a55-2cd766d39033)

Step 8 :  Unmount /mnt and /xvdf1 (2gb drive).

 sudo unmount /dev/xvdf1
 sudo unmount /mnt

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/3c9f5a66-bb6c-4639-8f77-40ac9a6d2d6d)

Step 9 :  Mount /dev/xvdg1 permanently to /var/www/html/ from fstab

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/1b44e06b-e7e1-47ff-85b9-8eb3070d91f7)

Step !0 :  Now we need to mount  /dev/xvdg1 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/c18a3675-4bb4-40af-8861-fab71eb1d013)

Step 11 :  Now we no longer require 2 Gb volume "webserver-docroot", so that we can "detach" and then "delete" the volume from "Volumes" Section of AWS console.

Detach : 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/535de688-055b-4272-b744-93f72315d003)

Delete : 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/385f7aa0-1d39-4a89-97cc-ba361e1a9588)


By following the above method, we can reduce the disk size of EBS volume.

 




 







 


















# Amazon Elastic File System (EFS):

Amazon Elastic File System (EFS) is a scalable and fully managed file storage service provided by Amazon Web Services (AWS). It offers shared file storage that can be accessed concurrently by multiple Amazon EC2 instances and on-premises servers.

Here are the key features of Amazon EFS:

Scalability: EFS automatically scales storage capacity and throughput as you add and remove files, without the need to provision or manage the underlying infrastructure. It can handle a virtually unlimited number of concurrent connections and offers consistent low-latency performance.

Shared File System: Multiple EC2 instances and servers can access the same EFS file system simultaneously. This makes it suitable for applications that require shared access to files, such as content management systems, web serving, development environments, and data analytics.

Compatibility and Access: EFS supports the Network File System version 4 (NFSv4) protocol, which is a widely used file system protocol. You can mount EFS file systems on EC2 instances running Linux, Windows, or macOS, as well as on-premises servers.

Durability and Availability: EFS is designed to provide high durability and availability. It automatically replicates data across multiple Availability Zones within an AWS region, ensuring that your files are protected against hardware failures. It also provides built-in data redundancy and fault tolerance.

Performance Modes: EFS offers two performance modes to optimize performance for different workloads:

General Purpose Mode: It balances performance and cost for a wide range of applications and is suitable for most workloads.
Max I/O Mode: It is designed for applications that require higher levels of aggregate throughput and operations per second.
Lifecycle Management: EFS provides lifecycle management features that allow you to automatically optimize storage costs. You can define lifecycle policies to move files to lower-cost storage classes based on access patterns, reducing storage costs while still maintaining accessibility.

Security and Encryption: EFS supports encryption at rest and in transit. You can encrypt your data using AWS Key Management Service (KMS) and control access to your file system using AWS Identity and Access Management (IAM) policies.

Amazon EFS is a highly reliable and scalable file storage solution that simplifies the management of shared storage across multiple instances. It eliminates the need for managing file servers or dealing with capacity planning, allowing you to focus on your applications.
EBS and EFS serve different use cases. EBS is typically used for block-level storage requirements, such as boot volumes for EC2 instances and database storage. On the other hand, EFS is suitable for applications that require shared file storage, like content management systems, web servers, and big data analytics.

It's important to choose the right service based on your specific requirements and workload characteristics to optimize performance and cost.