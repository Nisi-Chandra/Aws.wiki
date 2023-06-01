# Introduction

Canary deployment is a technique to reduce the risk of introducing a new software version in production by slowly rolling out the change to a small percentage of users before rolling it out to the entire infrastructure and making it available to everybody. 

 The method will incrementally deploy the new version, making it visible to new users in a slow fashion. As you gain confidence in the deployment, you may deploy it  to replace the current version in its entirety.

Similar to a BlueGreenDeployment ,  In blue-green deployment you serve the current application version on one half of your environment (Blue) and deploy your new application to the other (Green) without affecting the blue environment. In canary deployment we can introduce the new software revision of the application to a small set of users before making it available to everyone , so that you could test the new version of application with your beta users before rolling it out to larger audience.  

 A classic load balancer and Network load balancers are Layer 4 load balancers in which it routs the traffic to attached instances port through on the Load balancers ports based on the receiving TCP Packet source/destination port in a routing algorithm say round robin fashion. 

An Application load balancer works based on HTTP/HTTPS layer 7 Inspection at the OSI application layer. An application load balancer will take routing decisions based on the value in the HTTP/HTTPS request headers, message content, URL type etc. To enable canary deployment, we wanted to route traffic to different instances based on the header value received from the client

Here in this article I will show, how to set up a canary deployment using application load balancer. : 

Lets see how this can be done with an example.

Step 1 : Create a Launch configuration.
Step 2 : Create an Autoscaling Group
Step 3 : Create a Target Group
Step 4 : Attaching Target group to the AutoScaling group
Step 5 : Create an Application Load Balancer With ACM Certificates
Step 5 : Adding Additional HTTP Port 80 Listener 
Step 6 : Managing 443 Rules
Step 7 : Route53 Alias Setup

 

Lets look in to the details of canary deployment : 
 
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

 Auto Scaling group name : shopping-app-version-1 

Launch configuration : Click on Switch to launch configuration : Select the Launch configuration "shopping-app-version-1" we have created.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/b8c39971-ac0c-487e-862b-aeea23e9a4ba)

Network : Under Network section, Select the default VPC, Select the Availability zones as ap-sounth-1a and ap-south-1b and click on Next :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/86902ead-8e2e-44cb-9f09-6494a3eae7b4)

Load balancing : Not Selecting.
Health checks : Health check grace period :120 seconds Proceed to Next 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/b53d8907-4de3-4b11-80f8-70da18482764)


**Group size** :  Specify the size of the Auto Scaling group by changing the desired capacity. You can also specify minimum and maximum capacity limits. Your desired capacity must be within the limit range.

**Desired capacity** : Represents the initial capacity of the Auto Scaling group at the time of creation. An Auto Scaling group attempts to maintain the desired capacity.

**Minimum capacity** : Represents the minimum group size. When scaling policies are set, an Auto Scaling group cannot decrease its desired capacity lower than the minimum size limit. Maximum capacity: Represents the maximum group size.

**Maximum capacity** : Represents the maximum group size. When scaling policies are set, an Auto Scaling group cannot increase its desired capacity higher than the maximum size limit.

Scaling policies

Dynamic scaling policy - dynamically resize your Auto Scaling group to meet changes in demand

As of now, choosing None to use static scaling policy
 
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/c7f0d574-9c83-406f-9e45-edb71d03f4d2)

Tag Name : The autoscaling group will add these tags to instances when they are launched automatically.

We are giving the Tag Name as : Version1.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/cc6446d2-d0ca-4817-a081-c7c7dd6273f1)

Review : 

In this page, we can review the AutoscalingGroup configuration and if any section need to be modified, click on edit option on the same section to make changes :

 
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/02238ab1-842d-4972-b68f-f8b8e4f8743e)

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/3ca3b106-8802-40e1-82ad-14de8d1b18e7)

#  Step 3 : Create a Target Group

 Now, we can create a Target Group for the Instances.

A Target group tells a load balancer where to direct traffic to : EC2 instances, fixed IP addresses; or AWS Lambda functions, amongst others. When creating a load balancer, you create one or more listeners and configure listener rules to direct the traffic to one target group.

 In the EC2 management console, Click on Target Group under Load Balancing : 

Click on Create Target Group

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/3c396ea4-acc6-4ecb-8239-16c6ded0624d)

Choose a target type : Instances

Provide the Target group name :shopping-app-version-1

Port : 

By default, a load balancer routes requests to its targets using the protocol and port number that you specified when you created the target group.
Instance Port : 80 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/8390030e-d897-4952-a8e7-6a48baac23c4)

Health checks : 

The associated load balancer periodically sends requests, per the settings  provided, to the registered targets to test their status.
Health check protocol :HTTP
Health check path : /index.php

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/28aadcb3-b40f-477b-8617-e6accbb34ea1)

Under Advanced health check settings Set up below parameters::

Healthy threshold :2 
It is the number of consecutive health checks successes required before considering an unhealthy target healthy 
Unhealthy threshold :2
It is the number of consecutive health check failures required before considering a target unhealthy.
Timeout : 5 seconds
It is the amount of time, in seconds, during which no response means a failed health check.
Interval 30 seconds
It is the approximate amount of time between health checks of an individual target
Success codes :200 
The HTTP codes to use when checking for a successful response from a target. You can specify multiple values (for example, "200,202") or a range of values (for example, "200-299").

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/370b60a7-c234-425b-be81-434b06a4bcf2)

Register targets : 
This is an optional step to create a target group. However, to ensure that your load balancer routes traffic to this target group you must register your targets.

Here we are not selecting the targets.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/d6eebf8c-f40e-4a18-b64a-a71ab1f87fa5)

Click on Create Target Group. A Target Group with name shopping-app-version-1 will be created.

# Step 4 : Attaching Target group to the AutoScaling group.

In the EC2 management console, Click on Autoscaling Group under Auto Scaling. Select the Autoscaling Group "Shopping-app-version-1" to Edit and attach the Target Group.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/4739958c-8d89-454e-90cb-d0a75911fca8)

Under Load balancing option,  select "Application, Network or Gateway Load Balancer target groups" and select the Target group we created "Shopping-app-version-1 | HTTP" and click on update.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/8ccd5496-d934-489a-833a-8eac39428c83)

Now the Instances are added to the Target Group. 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/8fbe0492-5dc1-4c07-a2c0-55d036b76c02)

We can access the websites and make sure that the sites are loading fine with "blogapp-version1" content.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/b413226c-9e97-41a2-aede-290963eefd9c)

# Step 5 : Create an Application Load Balancer With ACM Certificates :

In the EC2 management console, Click on Load Balancer >> Create Load Balancer  

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/10ad22c6-09b6-4d99-95ad-758aa26b9001)

Application Load Balancer >> Create

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/0c2500d9-3a02-483d-a418-023978080a23)

Under Basic configuration :

Provide the name of Application Load Balancer : Shopping-app

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/5746b94c-5a1d-41f0-a7f8-57cb90db0068)

Under Network mapping : Select at least two Availability Zones and one subnet per zone. The load balancer routes traffic to targets in these Availability Zones only. Availability Zones that are not supported by the load balancer or the VPC are not available for selection.

Select The Security Group :

Security groups :

A security group is a set of firewall rules that control the traffic to your load balancer.

Select an existing security group : freedom

Listeners and routing : 

A listener is a process that checks for connection requests using the port and protocol you configure. The rules that you define for a listener determine how the load balancer routes requests to its registered targets.: Here we are defining the rules for 443 port number. 

If a request comes with https protocol for  443 port , The default Action we select as Forward to the Target Group we created Shopping-app-version-1 Please note that the Default action is a forward action that you define for the default rule. This means that if the conditions for none of the listener's rules are met, then the action for the default rule is performed.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/7806152d-e423-4542-b21d-2c0f299c8f79)

ACM : 

With AWS Certificate Manager (ACM) you can provision and manage SSL/TLS certificates for your AWS based websites and applications. You use ACM to create or import and then manage a certificate. You must use other AWS services to deploy the certificate to your website or application.

Now under Secure listener settings in Load balancer, we need to configure Security Policy. Load balancer uses a Secure Socket Layer (SSL) negotiation configuration, known as a security policy, to negotiate SSL connections with clients.

In order to have an SSL, you  can purchase and issue certificate for your domain from AWS Certificate Manager (ACM).

Use AWS Certificate Manager (ACM) to provision, manage, and deploy public and private SSL/TLS certificates for use with AWS services and your internal connected resources. ACM removes the time-consuming manual process of purchasing, uploading, and renewing SSL/TLS certificates.

Here, I am loading the certificate created for nisichandra.in domain from ACM. This certificate will automatically be added to the listener certificate list.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/24bdc0fe-2817-4765-8dde-f4b6fd08ac09)

Now Click on Create Load Balancer.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/f101d2d3-ec23-450b-8f5b-149b03aaea41)

Now the Load balancer has been created and It will be functional with in a minute.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/2bd04a08-9a35-48e0-a408-e985279b9f92)

# Step 5 : Adding Additional HTTP Port 80 Listener 

Now from Load balancers, Select the Load balancer we have created "Shopping-app". Under the Listeners Tab we can see the Load balancer port 443 rule. A listener checks for connection requests on its port and protocol. Traffic received by the listener is routed to target groups according to its rules.

Here we are opening another Listner port 80 for Load balancerby clicking "Add Listner" option

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/b6b4b8aa-ba69-4c23-a7ed-439b62036d51)

Listener details: HTTP:80 
Protocol :HTTP
Port : 80 
Default Action : Specify the default actions for traffic on this listener : Redirect
Protocol :HTTPS
Port : 443 
Status code :301 Permanently Moved
Click on Add.
Now the new Port 80 listener is opened.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/19799195-5d9b-4da6-b895-58a789ff5966)

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/d089f643-2333-4033-b2ea-317780366c1f)

# Step 6 : Managing 443 Rules

Now we are editing Rules of Listener 443 . 

For that Select on Protocol: Port 443 and  Click on Actions >> Manage Rules :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/7f189e0a-5138-4cd7-8928-ca15287cb43d)

You may see the HTTPS 443: default action rule over there. 

Now we can add new rule By clicking on the + symbol available on the top menu. Then click on insert rule.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/652121a2-eb65-4c75-b1f9-91a2b6b989b7)

We can Insert Rule by clicking on Add condition option and Select host header to set rules based on host header value in the HTTPS requests.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/61583639-aaa2-492a-99eb-1fd73aa41175)

We can set the IF host header value as shopping.nisichandra.in. and the THEN add action filed value "Forward to" Select the Target Group, where the request has to be routed.

Then click on the tick mark and Save the rule.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/4be8112b-f217-4a8b-9255-f6c799bbeb0e)

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/14036a22-a10d-4a7e-8e17-2ea1febf6210)

 When the customers access shopping.nisichandra.in it will be redirected to https://shopping.nisichandra.in as per the Port 80 rule redirection option we have set. 
Now, we need to edit  HTTPS 443: default action rule. You may click on the pencil icon on top and near to the default rule to edit it.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/b4301251-16a1-43c8-9f82-988eea4d47c3)

We can mention the rule as below : 

IF(all match) : Requests otherwise not routed
Delete the present default rule and set as below : 
Add action >> Return Fixed Response >> Response code :503 ; Content-Type :text/ html ;Response body : <p> Site Not Found </p>; click on the tick mark and Update.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/1802d8b0-5fc7-4f4b-9a32-39426456923e)

# Step 7 : Route53 Alias Setup

Now we need to point the record shopping.nisichandra.in via Route53 Hosted Zone.

Amazon Route 53 is a highly available and scalable Domain Name System (DNS) web service. Hosted zone is a
 container for records, which include information about how you want to route traffic for a domain and all of its subdomains. A hosted zone has the same name as the corresponding domain. Regarding Route53 domain Registration, you may refer the [DOC](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/welcome-domain-registration.html).

https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/welcome-domain-registration.html for more details

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/9aa4a7e9-0425-43f1-bb9e-5568b1dc3e00)

IN Amazon EC2 console, you may find the Route 53 Service and under DNS management, you can find the hosted zone. Once you click on the Hosted zone, you can view the Hosted Zones and by click on the domain name, you will be able to add the desired records.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/b8e8a34e-349d-401c-bf2b-ad9ae3c1dedc)

 You may click on Create Record option and add the records.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/2d305c8e-3abd-49aa-bccc-a1eb70f2d1c7)

Here, I am adding the record shopping.nisichandra.in aliasing to the load balancer. The aliasing will helps to assign the IP address directly to the instance's public IP address without a CNAME setup and there by facilitates faster DNS resolution.

Record name:Shopping
Alias: Enable by drag and Select
Route traffic to : Alias to Application and Classic Load Balancer
Choose Region : Asia Pacific Mumbai [ap-south-1a]
Choose Load Balancer : dualstack.Shopping-app-732104280.ap-south-1.elb.amazonaws.com
Click on Create.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/68b5cac9-f626-4aba-9624-cd814c4197bc)

Now we can test the Website. Once you call https://shopping.nisichandra.in/, the traffic is routed to "blogapp-version1".
