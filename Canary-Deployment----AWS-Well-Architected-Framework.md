# Introduction

Canary deployment is a technique to reduce the risk of introducing a new software version in production by slowly rolling out the change to a small percentage of users before rolling it out to the entire infrastructure and making it available to everybody. 

 The method will incrementally deploy the new version, making it visible to new users in a slow fashion. As you gain confidence in the deployment, you may deploy it  to replace the current version in its entirety.

Similar to a BlueGreenDeployment ,  In blue-green deployment you serve the current application version on one half of your environment (Blue) and deploy your new application to the other (Green) without affecting the blue environment. In canary deployment we can introduce the new software revision of the application to a small set of users before making it available to everyone , so that you could test the new version of application with your beta users before rolling it out to larger audience.  

 A classic load balancer and Network load balancers are Layer 4 load balancers in which it routs the traffic to attached instances port through on the Load balancers ports based on the receiving TCP Packet source/destination port in a routing algorithm say round robin fashion. 

An Application load balancer works based on HTTP/HTTPS layer 7 Inspection at the OSI application layer. An application load balancer will take routing decisions based on the value in the HTTP/HTTPS request headers, message content, URL type etc. To enable canary deployment, we wanted to route traffic to different instances based on the header value received from the client

Here in this article I will show, how to set up a canary deployment using application load balancer. : 

Lets see how this can be done with an example.

Here whole process has been explained in  sections as Website Version 1, website version2, Website version 3 deployments.


# I . Version 1 Deployment :

Step 1 : Create a Launch configuration.
Step 2 : Create an Autoscaling Group
Step 3 : Create a Target Group
Step 4 : Attaching Target group to the AutoScaling group
Step 5 : Create an Application Load Balancer With ACM Certificates
Step 6 : Adding Additional HTTP Port 80 Listener 
Step 7 : Managing 443 Rules
Step 8 : Route53 Alias Setup

## II. Version 2 Deployment :

Step 9 : Create a Launch configuration.
Step 10 : Create an Autoscaling Group
Step 11 : Create a Target Group
Step 12 : Attaching Target group to the Autoscaling group
Step 13 : Managing 443 Rules


## III. Version 3 Deployment :

Step 14 : Create a Launch configuration.
Step 15 : Create an Autoscaling Group
Step 16 : Create a Target Group
Step 17 : Attaching Target group to the Autoscaling group
Step 18 : Managing 443 Rules

Lets look in to the details of canary deployment : 
 
# I . Version 1 Deployment :

# Step 1 : Create a Launch configuration.

Launch configuration is the template/configuration of the EC2 instances that the AutoScalingGroup is going to create

To create launch configuration,

Step 1.a : In the EC2 management console, Click on Launch configuration under Auto Scaling : 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/3c489603-a00e-402e-a014-c797666d086d)

Step 1.b : **Enter the Name of the launch configuration** : shopping-app-version-1

Step 1.c : Select the AMI to be loaded in to the EC2 instance that the AutoScaling Group is going to create.  We are selecting the default AMI . [ You can avail the AMI ID from Instance >> Launch Instance : 

Step 1.d : Choose Instance type  as t2.micro.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/3c129ff5-2d6c-46fc-b487-35259f5722a9)
 
Additional configuration

Request Spot Instances - If the instance that are created by AutoScalingGroup is spot instance, you are going to save money on the billing part. But remember that spot instances are the instances that are created by AWS from the unused compute capacity as per AWS choice when the capacity needed for AWS, the instance would be terminated by AWS anytime and new instance with new IPs would be created. There wont be any prior notice about the interruption in the instances. Hence you would lose the data. Choose spot instances according to your application's flexibility.

Enable EC2 instance detailed monitoring within CloudWatch

Choose whether EC2 instances are enabled for detailed or basic monitoring. The default is free, basic monitoring, where instance metrics are available in 5-minute periods. You can enable detailed monitoring, where instance metrics are available in 1-minute periods for an additional charge. After you enable detailed monitoring, when you use this launch configuration, the Auto Scaling group can have associated scaling policies that scale on Amazon EC2 instance metrics with a 1-minute frequency.

Launch as EBS-optimized instance

EBS-optimized instance would improve the performance of the instance but it would cost additional.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/e76f8262-ed4c-40a7-90e1-41cce7f45094)

Advanced details :

Step 1.ec : Enter the User data for the creating Instance using this launch configuration : We are giving Blogapp-Version-1 to display in the website.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/4b9802d7-f173-4f8e-8323-2936fc8f829e)

Storage(volumes)

You can use this section to specify additional EBS volumes or instance store volumes when you launch your instances, or edit the settings of the root volume.

Step 1.f : Create a new security Group or attach an existing Security Group.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/31b74cba-de50-4b84-a5eb-d2a81e18af6b)

Step 1.g : Security groups

Assign a security group >> Select an existing security group

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/4a495f30-bdd8-458f-a757-2d0f09678650)
Key pair (login)

Step 1.h : Key pair options >> choose an existing key pair. [You may also create a new key pair]

Existing key pair >> Select the keypair which you have already created and having the private key of the same in your local

Step 1.i : Enable "I acknowledge that I have access to the selected private key file (nisi-amzon.pem), and that without this file, I won't be able to log into my instance."

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/4b65f9a0-ece6-4288-be1e-d1b72f4418ef)

Step 1.j : Click on Create Launch Configuration.


# Step 2: Create an AutoScaling Group :

Step 2.a : In the EC2 management console, Click on AutoScaling Groups under Auto Scaling : 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/3565b69a-4949-46b1-ba32-5693d28853c0)

Step 2.b : Auto Scaling group name : shopping-app-version-1 

Step 2.c : Launch configuration : Click on Switch to launch configuration : Select the Launch configuration "shopping-app-version-1" we have created.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/b8c39971-ac0c-487e-862b-aeea23e9a4ba)

Step 2.d : Network : Under Network section, Select the default VPC, Select the Availability zones as ap-sounth-1a and ap-south-1b and click on Next :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/86902ead-8e2e-44cb-9f09-6494a3eae7b4)

Step 2.e : Load balancing : Not Selecting.
Step 2.f : Health checks : Health check grace period :120 seconds Proceed to Next 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/b53d8907-4de3-4b11-80f8-70da18482764)


Step 2.g : ****Group size**** :  

Specify the size of the Auto Scaling group by changing the desired capacity. You can also specify minimum and maximum capacity limits. Your desired capacity must be within the limit range.

****Desired capacity**** : 

Represents the initial capacity of the Auto Scaling group at the time of creation. An Auto Scaling group attempts to maintain the desired capacity.

****Minimum capacity**** : 

Represents the minimum group size. When scaling policies are set, an Auto Scaling group cannot decrease its desired capacity lower than the minimum size limit. Maximum capacity: Represents the maximum group size.

****Maximum capacity**** : 

Represents the maximum group size. When scaling policies are set, an Auto Scaling group cannot increase its desired capacity higher than the maximum size limit.

Step 2.h : Scaling policies

Dynamic scaling policy - dynamically resize your Auto Scaling group to meet changes in demand

As of now, choosing None to use static scaling policy
 
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/c7f0d574-9c83-406f-9e45-edb71d03f4d2)

Step 2.i : Tag Name : The autoscaling group will add these tags to instances when they are launched automatically.

Step 2.j : We are giving the Tag Name as : Version1.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/cc6446d2-d0ca-4817-a081-c7c7dd6273f1)

Step 2.k Review : 

In this page, we can review the AutoscalingGroup configuration and if any section need to be modified, click on edit option on the same section to make changes :

 
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/02238ab1-842d-4972-b68f-f8b8e4f8743e)

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/3ca3b106-8802-40e1-82ad-14de8d1b18e7)

#  Step 3 : Create a Target Group

 Now, we can create a Target Group for the Instances.

A Target group tells a load balancer where to direct traffic to : EC2 instances, fixed IP addresses; or AWS Lambda functions, amongst others. When creating a load balancer, you create one or more listeners and configure listener rules to direct the traffic to one target group.

Step 3.a :  In the EC2 management console, Click on Target Group under Load Balancing : Click on Create Target Group

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/3c396ea4-acc6-4ecb-8239-16c6ded0624d)

Step 3.b :Choose a target type : Instances

Step 3.c : Provide the Target group name :shopping-app-version-1

Step 3.d : Port : 

By default, a load balancer routes requests to its targets using the protocol and port number that you specified when you created the target group.
Instance Port : 80 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/8390030e-d897-4952-a8e7-6a48baac23c4)

Step 3.e : Health checks : 

The associated load balancer periodically sends requests, per the settings  provided, to the registered targets to test their status.
Health check protocol :HTTP
Health check path : /index.php

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/28aadcb3-b40f-477b-8617-e6accbb34ea1)

Step 3.f : Under Advanced health check settings Set up below parameters::

Healthy threshold : 2 

It is the number of consecutive health checks successes required before considering an unhealthy target healthy 

Unhealthy threshold : 2
It is the number of consecutive health check failures required before considering a target unhealthy.

Timeout : 5 seconds
It is the amount of time, in seconds, during which no response means a failed health check.

Interval : 30 seconds
It is the approximate amount of time between health checks of an individual target

Success codes :200 
The HTTP codes to use when checking for a successful response from a target. You can specify multiple values (for example, "200,202") or a range of values (for example, "200-299").

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/370b60a7-c234-425b-be81-434b06a4bcf2)

Step 3.g : Register targets : 
This is an optional step to create a target group. However, to ensure that your load balancer routes traffic to this target group you must register your targets. Here we are not selecting the targets.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/d6eebf8c-f40e-4a18-b64a-a71ab1f87fa5)

Step 3.h : Click on Create Target Group. A Target Group with name shopping-app-version-1 will be created.

# Step 4 : Attaching Target group to the AutoScaling group.

 Step 4.a : In the EC2 management console, Click on Autoscaling Group under Auto Scaling. Select the Autoscaling Group "Shopping-app-version-1" to Edit and attach the Target Group.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/4739958c-8d89-454e-90cb-d0a75911fca8)

Step 4.b : Under Load balancing option,  select "Application, Network or Gateway Load Balancer target groups" and select the Target group we created "Shopping-app-version-1 | HTTP" and click on update.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/8ccd5496-d934-489a-833a-8eac39428c83)

Step 4.c : Now the Instances are added to the Target Group. 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/8fbe0492-5dc1-4c07-a2c0-55d036b76c02)

Step 4.d : We can access the websites and make sure that the sites are loading fine with "blogapp-version1" content.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/6a33817e-1af8-48d6-8cf9-3e90235cea4b)

 # Step 5 : Create an Application Load Balancer With ACM Certificates :

Step 5.a : In the EC2 management console, Click on Load Balancer >> Create Load Balancer  

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/10ad22c6-09b6-4d99-95ad-758aa26b9001)

Step 5.b : Application Load Balancer >> Create

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/0c2500d9-3a02-483d-a418-023978080a23)

Under Basic configuration :

Step 5.c : Provide the name of Application Load Balancer : Shopping-app

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/5746b94c-5a1d-41f0-a7f8-57cb90db0068)

Step 5.d : Under Network mapping : Select at least two Availability Zones and one subnet per zone. The load balancer routes traffic to targets in these Availability Zones only. Availability Zones that are not supported by the load balancer or the VPC are not available for selection.

Select The Security Group : A security group is a set of firewall rules that control the traffic to your load balancer.

Step 5.f : Select an existing security group : freedom

Step 5.g : Listeners and routing : 

A listener is a process that checks for connection requests using the port and protocol you configure. The rules that you define for a listener determine how the load balancer routes requests to its registered targets.: Here we are defining the rules for 443 port number. 

If a request comes with https protocol for  443 port , The default Action we select as Forward to the Target Group we created Shopping-app-version-1 Please note that the Default action is a forward action that you define for the default rule. This means that if the conditions for none of the listener's rules are met, then the action for the default rule is performed.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/7806152d-e423-4542-b21d-2c0f299c8f79)

Step 5.h : # ACM : 

With AWS Certificate Manager (ACM) you can provision and manage SSL/TLS certificates for your AWS based websites and applications. You use ACM to create or import and then manage a certificate. You must use other AWS services to deploy the certificate to your website or application.

Now under Secure listener settings in Load balancer, we need to configure Security Policy. Load balancer uses a Secure Socket Layer (SSL) negotiation configuration, known as a security policy, to negotiate SSL connections with clients.

In order to have an SSL, you  can purchase and issue certificate for your domain from AWS Certificate Manager (ACM).

Use AWS Certificate Manager (ACM) to provision, manage, and deploy public and private SSL/TLS certificates for use with AWS services and your internal connected resources. ACM removes the time-consuming manual process of purchasing, uploading, and renewing SSL/TLS certificates.

Here, I am loading the certificate created for nisichandra.in domain from ACM. This certificate will automatically be added to the listener certificate list.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/24bdc0fe-2817-4765-8dde-f4b6fd08ac09)

Step 5.i : Now Click on Create Load Balancer.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/f101d2d3-ec23-450b-8f5b-149b03aaea41)

Now the Load balancer has been created and It will be functional with in a minute.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/2bd04a08-9a35-48e0-a408-e985279b9f92)

# Step 6 : Adding Additional HTTP Port 80 Listener 

 Step 6.a : Now from Load balancers, Select the Load balancer we have created "Shopping-app". Under the Listeners Tab we can see the Load balancer port 443 rule. A listener checks for connection requests on its port and protocol. Traffic received by the listener is routed to target groups according to its rules. Here we are opening another Listner port 80 for Load balancer by clicking "Add Listner" option

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/b6b4b8aa-ba69-4c23-a7ed-439b62036d51)

 Step 6.b : Listener details: HTTP:80 
 Step 6.c : Protocol :HTTP
 Step 6.d : Port : 80 
 Step 6.e : Default Action : Specify the default actions for traffic on this listener : **Redirect**
 Step 6.f : Protocol :HTTPS
 Step 6.g : Port : 443 
 Step 6.h : Status code :301 Permanently Moved
 Step 6.i : Click on Add.
Now the new Port 80 listener is opened.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/19799195-5d9b-4da6-b895-58a789ff5966)

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/d089f643-2333-4033-b2ea-317780366c1f)

# Step 7 : Managing 443 Rules

Now we are editing Rules of Listener 443 . 

Step 7.a : For that Select on Protocol: Port 443 and  Click on Actions >> Manage Rules :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/7f189e0a-5138-4cd7-8928-ca15287cb43d)

Step 7.b : You may see the HTTPS 443: default action rule over there. 

Step 7.c : Now we can add new rule By clicking on the + symbol available on the top menu. Then click on insert rule.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/652121a2-eb65-4c75-b1f9-91a2b6b989b7)

Step 7.d : We can Insert Rule by clicking on Add condition option and Select host header to set rules based on host header value in the HTTPS requests.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/61583639-aaa2-492a-99eb-1fd73aa41175)

Step 7.e : We can set the IF host header value as shopping.nisichandra.in. and the THEN add action filed value "Forward to" Select the Target Group, where the request has to be routed.

Step 7.f : Then click on the tick mark and Save the rule.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/4be8112b-f217-4a8b-9255-f6c799bbeb0e)

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/14036a22-a10d-4a7e-8e17-2ea1febf6210)

Step 7.g : Now, we need to edit  HTTPS 443: default action rule. You may click on the pencil icon on top and near to the default rule to edit it.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/b4301251-16a1-43c8-9f82-988eea4d47c3)

Step 7.h : We can mention the rule as below : 

IF(all match) : Requests otherwise not routed
Delete the present default rule and set as below : 
Add action >> Return Fixed Response >> Response code :503 ; Content-Type :text/ html ;Response body : <p> Site Not Found </p>; click on the tick mark and Update.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/1802d8b0-5fc7-4f4b-9a32-39426456923e)

# Step 8 : Route53 Alias Setup

Now we need to point the record shopping.nisichandra.in via Route53 Hosted Zone.

Amazon Route 53 is a highly available and scalable Domain Name System (DNS) web service. Hosted zone is a
 container for records, which include information about how you want to route traffic for a domain and all of its subdomains. A hosted zone has the same name as the corresponding domain. Regarding Route53 domain Registration, you may refer the [DOC](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/welcome-domain-registration.html).

https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/welcome-domain-registration.html for more details

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/9aa4a7e9-0425-43f1-bb9e-5568b1dc3e00)

Step 8.a : IN Amazon EC2 console, you may find the Route 53 Service and under DNS management, you can find the hosted zone. Once you click on the Hosted zone, you can view the Hosted Zones and by click on the domain name, you will be able to add the desired records.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/b8e8a34e-349d-401c-bf2b-ad9ae3c1dedc)

Step 8.b : You may click on Create Record option and add the records.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/2d305c8e-3abd-49aa-bccc-a1eb70f2d1c7)

Step 8.c : Here, I am adding the record shopping.nisichandra.in aliasing to the load balancer. The aliasing will helps to assign the IP address directly to the instance's public IP address without a CNAME setup and there by facilitates faster DNS resolution.

Record name: Shopping
Alias: Enable by drag and Select
Route traffic to : Alias to Application and Classic Load Balancer
Choose Region : Asia Pacific Mumbai [ap-south-1a]
Choose Load Balancer : dualstack.Shopping-app-732104280.ap-south-1.elb.amazonaws.com
Click on Create.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/68b5cac9-f626-4aba-9624-cd814c4197bc)

Step 8.d : Now we can test the Website by accessing **http://shopping.nisichandra.in** .   When the customers access shopping.nisichandra.in it will be redirected to https://shopping.nisichandra.in as per the Port 80 rule redirection option we have set and the traffic is routed to "blogapp-version1" target group instances. It will display " blogapp-version1 " content with https://shopping.nisichandra.in URL.
Once you call http://shopping.nisichandra.in/,

## II. Version 2 Deployment :

# Step 9 . Create launch configuration for version2 Software.

Step 9.a : In the EC2 management console, Click on Launch configuration under Auto Scaling : 
Step 9.b :**Enter the Name of the launch configuration** : shopping-app-version-2
Step 9.c: Select the AMI to be loaded in to the EC2 instance that the AutoScaling Group is going to create.  We are selecting the default AMI . [ You can avail the AMI ID from Instance >> Launch Instance : 
Step 9.d : Choose Instance type  as t2.micro.
Step 9.e : Advanced details :
 Enter the User data for the creating Instance using this launch configuration : We are giving Blogapp-Version-2 as content in the website.
Step 9.f : Create a new security Group or attach an existing Security Group.
Step 9.g: Key pair options >> choose an existing key pair
Step 9.h Enable "I acknowledge that I have access to the selected private key file (nisi-amzon.pem), and that without this file, I won't be able to log into my instance."
Step 9.i : Click on Create Launch Configuration.
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/24cf34fb-376e-44f7-bce4-772d993826a4)
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/2682612b-6ee7-45f8-8413-00469449424e)

# Step 10 : Create an Autoscaling Group for version2 Software As mentioned in Step 2.
  Step 10.a : In the EC2 management console, Click on AutoScaling Groups under Auto Scaling : 
  Step 10.b : Auto Scaling group name : shopping-app-version-2
  Step 10.c : Launch configuration : Click on Switch to launch configuration : Select the Launch configuration "shopping-app-version-2" we have created.
  Step 10.d : Network : Under Network section, Select the default VPC, Select the Availability zones as ap-sounth-1a and ap-south-1b and click on Next :
  Step 10.e  : Load balancing : Not Selecting.
  Step 10.f : Health checks : Health check grace period :120 seconds Proceed to Next 
  Step 10.g : Group size : Desired capacity : 2 Minimum capacity : 2 Maximum capacity : 2
  Step 10.h : Scaling policies As of now, choosing None to use static scaling policy
  Step 10.i :We are giving the Tag Name as : Version2 and click on "Create AutoScaling Group".

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/aa5e6586-5be8-4ce1-9c93-9c5732bf7cc0)
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/c02f194c-4f5b-42ff-ad47-595ccd70b3f7)

# Step 11 : Create a Target Group for version2 software As mentioned in Step 3

 Step 11.a : In the EC2 management console, Click on Target Group under Load Balancing  >> Click on Create Target Group
 Step 11.b : Choose a target type : Instances
 Step 11.c : Provide the Target group name :shopping-app-version-2
 Step 11.d : Port :Instance Port : 80 
 Step 11.e : Health checks : 
 Step 11.f : Health check protocol :HTTP
 Step 11.g : Health check path : /index.php
 Step 11.h : Under Advanced health check settings Set up below parameters::
 Step 11.i : Healthy threshold :2 
 Step 11.j : Unhealthy threshold :2
 Step 11.k : Timeout : 5 seconds
 Step 11.l : Interval 30 seconds
 Step 11.m : Success codes :200 
 Step 11.n : Register targets : Not Selecting the targets.
 Step 11.o : Click on Create Target Group. A Target Group with name shopping-app-version-2 will be created.

# Step 12 : Attaching Target group to the Autoscaling group
Step 12.a : In the EC2 management console, Click on Autoscaling Group under Auto Scaling. Select the Autoscaling Group "Shopping-app-version-2" to Edit and attach the Target Group.
  Step 12.b : Under Load balancing option,  select "Application, Network or Gateway Load Balancer target groups" and select the Target group we created "Shopping-app-version-2 | HTTP" and click on update.
  Step 12.c : Now the Instances are added to the Target Group.
Step 12.d : We can access the websites and make sure that the sites are loading fine with "blogapp-version2" content.

# Step 13 : Managing 443 Rules
Now we are editing Rules of Listener 443 to  introducing a new software version2 in production by slowly rolling out the change to a small percentage of users : 

 Step 13.a For that Select on Protocol: Port 443 and  Click on Actions >> Manage Rules : Click on the pencil icon to edit the rules.

 Step 13.b Edit the rule for Hostheader shopping.nisichandra.in THEN Filed [ Click on the pencil icon to edit] Forward to Section.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/a3659753-960f-47ca-b1d3-9dd8247f5fc4)

 Step 13.c Select shopping-app-version-2 Target group and traffic distribution to 50% and 50%. 

With this setup, 50% of users will see Software verison1 and the next 50% will see the latest Software verison2.  We can easily manage the traffic distribution pattern eg : [90%,10%] [80%,20%] through this architecture. This canary deployment helps to test the new version of application with beta users before rolling it out to larger audience.  

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/7ae9cb06-f126-453b-a1a2-8129090e01b5)
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/23b6e4b0-70e6-4aa3-9e6e-e3e36ab4243d)

You can see https://shopping.nisichandra.in/ showing both the versions : blogapp-version1 and blogapp-version2

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/e910e2f0-36ea-4982-81d3-64cf808e256b)
 
# Group-level stickiness - Target Group Stickiness

There are situations when we want the clients to experience the same version of the application for a specified duration. Or we want clients currently using the app to not switch to the newly deployed (green) version during their session. For these use cases, Group-level stickiness will help.
 When target group stickiness is enabled, the requests from a client are all sent to the same target group for the specified time duration. At the expiry of the duration, the requests are distributed to a target group according to the weight. ALB issues a cookie to maintain target group stickiness.

The target group stickiness is different from the already existing target stickiness (also known as [Sticky Sessions].(https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html#sticky-sessions)). Sticky Sessions makes sure that the requests from a client are always sticking to a particular target within a target group. Target group stickiness only ensures the requests are sent to a particular target group. Sticky sessions can be used in conjunction with the target group level stickiness.

 Step 13.d Select shopping-app-version-2 Target group and traffic distribution to 50% and 50% and  Group-level stickiness On Enable up to
 Click on Group-level stickiness Enable : Up to 1 Hour. 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/15924045-fc26-4375-a377-c3fb1fa036cf)

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/0e5f7ae3-a670-4509-ad80-24c860fec656)

Now the First browser severed software version will be displayed for one hour. Stickiness is applied to the target group. Not to the instances

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/ead6efd9-5390-4ac2-888f-480f810b3453)

Now we can test some of the use cases : 

Version2 : Distribution :100%; 
Version1 : Distribution : 0%
Group-level stickiness: Off

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/8311209e-81f4-46f6-9a41-33355e96d72a)

Result : 
The URL https://shopping.nisichandra.in/ will load with blogapp-version2 content always.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/b76e9e01-c937-471f-a22d-09d630b5f8be)

We can roll back to blogapp-version1 if any bug detects. We only need to change the traffic distribution here between new and old versions. Here the old version will cost you, even though we are not using. So in order to run the application in a cost effective way, we can set up the autoscaling group Desired, Minimum and Maximum capacity to 0 or half of the size. Whenever required, we can add the instances to Autoscaling Group and make the required software version up.

## III. Version 3 Deployment :

# Step 14 : Create a Launch configuration "shopping-app-version-3" for version3 Software.
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/d161c1ce-cb1d-4fe4-a1cc-665f4ecda63c)
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/583add75-4ed5-4fc2-aa8b-a29c9433e338)

Launch configuration shopping-app-version-3 has been created : 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/1f7e646e-5f6c-4643-ba40-51327828ea21)

# Step 15 : Create an Autoscaling Group "shopping-app-version-3" for version3 Software As mentioned in Step 2.
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/cd779290-3261-4043-92a9-9a94ec19d124)

# Step 16 : Create a Target Group shopping-app-version-3 As mentioned in Step 3
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/c0c3ae16-a779-47ec-99b4-0dffad8fb622)

# Step 17 : Attaching Target group to the Autoscaling group As mentioned in Step 4
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/7296bea5-0050-47ba-92c7-21274ab6002e)

# Step 18 : Managing 443 Rules

Now we are editing Rules of Listener 443 to  introducing a new software version3 in production.

For that Select on Protocol: Port 443 and  Click on Actions >> Manage Rules : Click on the pencil icon to edit the rules. Edit the rule for Hostheader shopping.nisichandra.in THEN Filed [ Click on the pencil icon to edit] Forward to Section.

Here we are applying the traffic distribution as below : 

blog-app-versoion-1 : 0%
blog-app-versoion-2 : 0%
blog-app-versoion-3 : 100%

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/a5a09bd8-a2b6-4c0a-9876-5d64bb2c2c9d)
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/b4e01173-acb7-4843-9115-7ea3e1e83b1e)

Now the traffic is fully routed to blog-app-versoion-3.
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/9bf1125c-ac04-42df-818b-a39121110f08)

Here, we are maintaining blog-app-versoion-1 and blog-app-versoion-2 software versions as it is, and at the same time introducing new software version blog-app-versoion-3. We can reduce the autoscaling group instances of unused versions to run in a cost optimized way.

As detailed above, The Canary AWS architecture helps to minimize the risk of introducing a new software version in production environment.

Thanks for reading..!