Hosting WordPress on Public and Database on Private Subnet in a VPC

In this article I will demonstrate how to create VPC, Subnet, Internet Gateway, Nat Gateway, Elastic IP, Routing Table using AWS. Also I will deploy two EC2 Instance on Public Subnet for hosting WordPress and managing SSH access.  I will create one EC2 Instance on Private Subnet for hosting MariaDB Database.

As you know, WordPress is a free and open-source content management system written in PHP and paired with a MySQL or MariaDB database. MariaDB is a community-developed, commercially supported fork of the MySQL relational database management system (RDBMS), intended to remain free and open-source software under the GNU General Public License.

Requirement of a secured architecture :

Requirement: We have to create a WordPress installation for a customer with all the security as much as possible.

For implementing the high security, we host WordPress software front end in a public facing EC2 server and the backend database in a dedicated private Subnet EC2 server. We Deploy an EC2 Instance called Bastion server for SSH login function management in a public subnet.

Backend access structure :

1. Bastion server SSH should be accessible from my ip- only.
2. Front end Ec2 Instance SSH should be accessible from a Bastion Server.
3. The database backend SSH access will be possible only through Bastion Server.

So as per this design, WordPress frontend will be public to the clients and the Database will not be accessible from the outside world.

# Here are the detailed Steps for a Quick View :

1. Create a VPC called WordPress VPC
2. Create and attach the Internet Gateway for the VPC.
3. Create the Subnets associated with the VPCs.
4. Create and assign route table for Private and public subnet 
5. Create NAT gateway and edit the routes
6. Create Security Groups.
7. Create a Key pair
8. Create Instances
9. Database Installation and configuration
10. WordPress Configuration and Installation

Lets have an in-depth view on the steps:

# Step 1. Create a VPC called WordPress VPC (Selecting Region as Ohio Region).
    VPC  >> Create VPC
                 VPC Settings :
                             Resources: VPC Only
                             Name Tag : WordPressVPC
CIDR Block : 172.16.0.0/16
                             
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/9eaf126b-df3a-4c45-86ad-969b522bd906)

# Step 2. Create and attach the Internet Gateway for the VPC.
 
 VPC  >> Internet gateways >> Create Internet gateway >>

   Your VPC's Default Gateway will be present over there. You may rename it to default Gateway.
 
Step 2.a Create an Internet gateway named : Wordpress-igw

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/00ce6ac2-7805-4f95-b718-1c0e8d3640af)

Step 2.b Attach the Internet Gateway to the VPC WordPressVPC
 
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/8529349e-bd8f-45c2-b5fc-3ae7ca44c9ff)

Now you may Edit VPC settings >> DNS settings >> Enable DNS hostnames for public DNS name.
VPC, default Route table can be renamed to Wordpress-Public

# Step 3 : Create the Subnets associated with the VPCs.

Note : There will be three Subnets present by default, which belongs to default VPC's subnets. We need to create new Subnets for the WordPress VPC . A public subnet is a subnet in which the instance has the public IPV4 address and the route table associated with that instance should have a Internet Gateway entry added. For a Private subnet, there may or may not have the public IP address; and there wont be any entry for Internet Gateway in the routing table. There might be a entry for  NAT gateway for internet access from the private subnet. The public can not access private subnet instances.

 Subnet Creation Details:

Step 3.a - 1 st Subnet :

VPC ID : WordPressVPC ID
Subnet settings:
Subnet name : WordPress-Public-1
Region : US East (Ohio)/us-east-2a
IPv4 CIDR block: 172.20.0.0/18

Step 3.b- 2nd  Subnet :

VPC ID : WordPressVPC ID
Subnet settings:
Subnet name : WordPress-Public-2
Region : US East (Ohio)/us-east-2b
IPv4 CIDR block: 172.20.64.0/18


Step 3.c - 3rd Subnet :

VPC ID : WordPressVPC ID
Subnet settings:
Subnet name : WordPress-Private-1
Region : US East (Ohio)/us-east-2c
IPv4 CIDR block: 172.20.128.0/18


![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/fca6c2d1-f6d1-4953-8477-70489696dc78)

Step 3.d

Now we need to edit Subnet settings of all the public subnets ( WordPress-Public-1 & WordPress-Public-2) and  Enable auto-assign public IPv4 address for automatically assigning IPv4 public IP address for the Ec2 Instances that are getting created in Public subnet.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/09a9c8ba-63db-4338-aba1-5db3bc5d3286)


# Step 4. Create and assign route table for Private subnet 

Route table settings : 
Name : Wordpress-Private
VPC : WordPressVPC ID
Tag Name : Wordpress-Private

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/a28ca7b1-81e8-415d-9743-3b24e23700fb)

Step :4.a Attach route table

Select the WordPress-Private-1 Subnet >> Right Click >> Edit route table association >> Select WordPress-Private >> Save

Step :4.b There will be a default Routing table associated with every VPC. We can rename the WordPressVPC default Route table to WordPress-public. Now We need to add the Edit routes >> add 0.0.0.0/0  Target : Internet Gateway >>WordPress-igw - to make public communication possible.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/889a632f-96cd-4c73-a093-8e1e84165ba1)

Step : 4.c Select the WordPress-Private-1 Subnet >> Right Click >> Edit route table association >> Select WordPress-Private >> Save
 
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/81e8e310-05e0-4979-afee-f5ad37548545)

Step : 4.d Select the WordPress-Public-1 Subnet >> Right Click >> Edit route table association >> Select WordPress-Public >> Save

Step : 4.e Select the WordPress-Public-2 Subnet >> Right Click >> Edit route table association >> Select WordPress-Public >> Save

# Step 5. Create a NAT gateway.

A NAT gateway is a Network Address Translation (NAT) service. You can use a NAT gateway so that instances in a private subnet can connect to services outside your VPC but external services cannot initiate a connection with those instances.

You may create Create NAT gateway by following below steps:

AWS >> VPC >> NAT Gateway >> Create NAT gateway.

Details to be provided : 

Name :Wp-backend-NAT
Subnet :NAT should be placed in a  Public Subnet (You may place it in either WordPress-Public-1 or WordPress-Public-2)
Elastic IP allocation ID: Click on Allocate Elastic IP.
Tags : Add tag to identify the NAT gateway Name : Wp-backend-NAT
Click on Create NAT gateway.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/ba68f0ee-1aa3-4286-adc7-d542d05439cd)

Step 5.a : Add the NAT gateway to Private route table.
VPC >> Route tables >>  Wordpress-Private >> Edit routes >>add  0.0.0.0/0  Target :NAT Gateway >> Wp-backend-NAT- to make public communication possible.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/4907b466-5c9f-439f-8e98-8313fe1d772b)

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/597ac2eb-8632-48ec-96cd-e9eb8e435e36)

# Step 6 : Create Security Groups.

In this step, we need to create necessary security groups for the instances.

Step : 6.a : Create a Security group for Bastion Server: Bastion-sg 

In this Bastion-sg Security group, SSH access is allowed from my-ip only. ( To ensure high security)

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/5b4078f0-a1fe-41d4-b360-b36485205c5d)

Step : 6.b : Create a Security group for Wp-Front-end-Server : Wp-frontend-sg

In this Wp-frontend-sg Security group, http and https access is allowed from all IP4 address and SSH access is allowed from bastion server.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/ea02e1bf-e4b1-46f5-b63c-8346365f79ee)

Step : 6.c Create a Security Group for wp-Backend instance : Wp-backend-sg

In this Wp-backend-sg, SSH access is allowed from Bastion server and 3306 port is allowed from Wp-Front-end-Server

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/a9a872da-1f4d-414c-9eb3-cd4ffb55c0a9)

# Step 7 : Create a Key pair 

Create a key pair for accessing the Instances. 

We need to provide the key pair to Amazon EC2 when we create the instance, and then use that key pair to authenticate when you connect to the instance.

# Step 8 : Create Instances.

Step 8.a . Create Instance :  Bastion-Server 

EC2 >> Instances >> Launch an instance 

Name : Bastion-Server 
VPC: WordPress-VPC
Application and OS Images (Amazon Machine Image) : Amazon Linux 2023  AMI 
Instance type : t2.mycro
Key pair : key-pair.pem
Network Settings : 
VPC : WordPressVPC
Subnet :Wordpress-public-1
Auto-assign public IP : Enabled (As per Step 3.d )
Firewall (Security Group) : Bastion-sg 
Launch Instance.

Step 8.b . Create Instance : Wp-frontend-Server 

EC2 >> Instances >> Launch an instance 
Name : Wp-frontend-Server 
VPC: WordPress-VPC
Application and OS Images (Amazon Machine Image) : Amazon Linux 2023  AMI 
Instance type : t2.mycro
Key pair : key-pair.pem
Network Settings : 
VPC : WordPressVPC
Subnet :Wordpress-public-1
Auto-assign public IP : Enabled (As per Step 3.d )
Firewall (Security Group) : frontend-sg 
Launch Instance.

Step 8.c . Create Instance : Wp-backend-Server 

EC2 >> Instances >> Launch an instance 
Name : Wp-backend-Server 
VPC: WordPress-VPC
Application and OS Images (Amazon Machine Image) : Amazon Linux 2023  AMI 
Instance type : t2.mycro
Key pair : key-pair.pem
Network Settings : 
VPC : WordPressVPC
Subnet :Wordpress-Private-1
Auto-assign public IP : Disabled (As per Step 3.d )
Firewall (Security Group) : frontend-sg 
Launch Instance.

Step 8.d You may verify the connectivity to Internet for all the instances.

# Step 9 : Database Installation and configuration

Step 9.1 Set up the Database server using below steps:

Step 9.1a # sudo yum install mariadb105-server -y
Step 9.1b # sudo systemctl restart mariadb.service
Step 9.1c # sudo systemctl enable mariadb.service
Step 9.1d # sudo mysql_secure_installation ; 

Switch to unix_socket authentication [Y/n] need to be provided as NO.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/f6a2af79-ecb1-4c97-bd1d-413e3231fb5e)

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/d30791df-66e6-4923-99f7-90bea63c6479)
 
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/c1d2e8ff-f670-4a0b-a99c-bbb02a24b545)

# Step 10. WordPress Configuration 

Setup WordPress Environment : 

Step 10.a Install  httpd php php-mysqlnd services

 - sudo yum install httpd php php-mysqlnd

Step 10.b Restart and enable httpd php php-mysqlnd services
 
 - sudo systemctl restart php-fpm.service httpd.service
 - sudo systemctl enable php-fpm.service httpd.service

Step 10.c : Install WordPress:

 - wget https://wordpress.org/wordpress-6.0.tar.gz

Step 10.d : Extract and copy to Apache document root and set proper Apache permission.
 
Step 10.e : Copy wp-config-sample.php to wp-config.php and set the DB name, DB User , DB Password and DB Host address (Backend server Private IP).

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/c0a4f734-813a-4cf5-b690-96e11f4738ac)

Access the website using Front end server's Public DNS Name : You can see the installation page and you may set up and install wordPress.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/037d4564-620f-475a-936a-526e693e5d7b)

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/4dc354ea-03c4-486d-9b19-8a41f7c7bfb4)

 
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/9880ac47-ab0b-4166-a7fe-64ea0bcf92d1)


By following the above steps you may host a WordPress website by applying high security for the database.

Hope this article helps you! See you again..!
