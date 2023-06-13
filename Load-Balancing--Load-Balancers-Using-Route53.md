In this article, we will see how to Load balance load balancers in different regions using weighted routing.

# Route53 Weighted Routing :

Weighted routing helps to associate multiple resources with a single domain name (nisichandra.in or subdomain name (shopping.nisichandra.in) and choose how much traffic is routed to each resource. This can be useful for a variety of purposes, including load balancing and testing new versions of software.

To configure weighted routing, we have to create records that have the same name and type for each of your resources. You assign each record a relative weight that corresponds with how much traffic you want to send to each resource. Amazon Route 53 sends traffic to a resource based on the weight that you assign to the record as a proportion of the total weight for all records in the group:			 
				
For example, if you want to send a tiny portion of your traffic to one resource and the rest to another resource, you might specify weights of 1 and 255. 
You can use weighted routing policy for records in a public or private hosted zone.

# Deployment Architecture : 

We will see how we can load balance, multi region load balancers using weighted routing:

First, we will create two application load balancers in US East(Ohio) and US East N.Virginia.

1. Application load balancer in US East(Ohio) region : shopping.nisichandra.in
2. Application Load balancer in US East N.Virginia :   shopping.nisichandra.in

Then we will configure the load balancers "shopping.nisichandra.in"  with weighted routing.


![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/36e13838-e412-4930-87b5-1cd8fbc74437)

                 ##  Load balancing, multi region load balancers Using Amazon Route 53


We can see the detailed steps involved in it.

# Steps : 

* Step  1. Create two Instance in Ohio Region 
* Step  2. Create two  Instance in North Virginia
* Step  3. Create Target Group in US East(Ohio) Region 
* Step  4. Create Target Group in US East N.Virginia Region 
* Step  5. Create Application Load Balancer in US East (Ohio) Region with ACM certificates
* Step  6. Create Application Load Balancer in US East N.Virginia  with ACM certificates
* Step  7. Apply Weighted Routing for "shopping.nisichandra.in" using Route 53.

# Step  1. Create two Instance in Ohio Region 

Select the region as East(Ohio) from AWS console and proceed with creating an Instance "Instance-ohio-1" and "ohio-instance-2".  

Step 1.a: In order to create instance, first of all make sure that you have created a key pair and security group.

Step 1.b: Provide the Instance name and Select the AMI as Amazon Linux AMI :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/45d6285b-3bc7-4c93-bd4b-d8040febd3ee)

Step 1.c: Select the Instance type :t2.micro, Key pair :Ohio key pair, Network settings Subnet Info Availability Zone :us-east-2a.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/62e76070-4ec3-43d1-84a1-d804523f87e5)

Step 1.d: Firewall (security groups)   

A security group is a set of firewall rules that control the traffic for your instance. Add rules to allow specific traffic to reach your instance. Provide the security group you have created : Freedom.

Step 1.e: You may try creating Instance with below User data:

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/a227efdd-5e4c-417a-b3b6-25687cb0a51d)

Step 1.f:Now click on Instance Launch. Now the Instance "ohio-instance-1" has been created. 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/7a058751-c425-497f-9d21-cfb053448e71)

Step 1.g :  Create an Instance "ohio-instance-2" with AMI : Amazon LINUX AMI  : 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/160689c9-63aa-4eb5-9909-a6bcfb61bc4c)

Step 1.h: Select the Instance type :t2.micro, Key pair :Ohio key pair, Network settings Subnet Info Availability Zone :us-east-2b : 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/c6945c84-8971-476b-91a2-12969ddb3942)

Load the Instance with below User Data : 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/a227efdd-5e4c-417a-b3b6-25687cb0a51d)

Step 1.h: Now click on Instance Launch. The Instance "ohio-instance-2" has been created. 

# Step  2. Create two Instance in North Virginia Region 

Step 2.1a :  From AWS console, move to Us East N Virginia Region and proceed with creating an Instance "Instance-Virginia-1"  and "Instance-Virginia-2".
  in us-east-1a and us-east-1b Availability Zones. You need to create security Group and key pair for North Virginia Region to create the Instances.

Instance 1 Creation : 

Provide the Instance Name as  "Instance-Virginia-1" and AMI as Amazon Linux AMI ,Instance type :t2.micro : 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/11d648de-1ed4-48c5-b99b-3ddc93457fc4)

Provide the Key pair : ( You have created ) nisi-virginia, Network settings Subnet Info Availability Zone :us-east-1a ; Security Group : freedom : 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/6272dd61-f028-4153-823f-9775d45573b6)

Load the Instance with below User Data : 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/055f4eaa-3a7c-483b-ab1a-bc0c940d651a)

Now the Instance "Instance-Virginia-1" has been created.

Next we need to create the second instance Instance-Virginia-2 : 

Provide the Instance Name as  "Instance-Virginia-2" and AMI as Amazon Linux AMI ,Instance type :t2.micro : 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/5cafacf6-4c4a-425a-93d4-a74fb802e8b8)

Provide the Key pair : ( You have created ) nisi-virginia, Network settings Subnet Info Availability Zone :us-east-1b : 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/d1ce8db8-9212-491d-89d1-a2bef9cdabe9)

Provide the Security Group : freedom and Load the Instance with below User Data : 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/fcebde93-ce35-4e75-bf33-ca4931424ebf)

Now the Instance "Instance-Virginia-2" has been created.

# Step 3: Create Target group in US East (Ohio) Region : 

First we are going to create Target group in Ohio Region : 

From AWS console ,Select Ohio Region and Click on target Group .Provide a name for Target Group: "Ohio-tg".

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/f309c809-4057-437a-84a4-54550377c3e7)

Provide the health check details :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/700c0f3a-6646-4961-92aa-cbc747ab74eb)

Add the instances to Target Group and Create target Group : 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/802003f2-89fa-41d9-8ed1-06388b5d0c37)

Now the target group has been created :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/c246f7bd-ae4e-46d1-ba0f-9d44fca1b28c)

# Step 4: Create Target group in North Virginia : 

From AWS console,  Click on target Group . Provide a name for Target Group : "virgina-tg".
 
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/b5f66d48-9018-4566-9e4a-a0f251ff77f2)

Protocol : HTTP : Port : 80 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/c7e8fc78-d5b7-4ad0-86cf-d1a6c8fa067f)

Provide the health check details :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/33a6bb9f-5257-4836-bdbd-30752d14a9b8)

Add the instances to Target Group and Create target Group : 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/a00d28f3-f505-498b-9c67-d0e887cd2e7b)

# Step 5 : Create an Application Load Balancer With ACM Certificates (Ohio Region):

Step 5.a : In the EC2 management console move to Ohio Region , Click on Load Balancer >> Load Balancer  >>

 ![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/89525469-717b-45a8-9ca1-8c7a84bd8b60)

Step 5.b : Application Load Balancer >> Create

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/0c2500d9-3a02-483d-a418-023978080a23)

Under Basic configuration :

Step 5.c : Provide the name of Application Load Balancer : "Ohio-load-balancer"

 ![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/c03ceaa5-8ceb-4718-a030-72b16ade7a59)

Step 5.d : Under Network mapping : Select the Availability Zones, we have used for Instance creation. The load balancer routes traffic to targets in these Availability Zones only. Availability Zones that are not supported by the load balancer or the VPC are not available for selection.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/0c11b889-8847-432d-ac68-19a9aca85855)

Select The Security Group : A security group is a set of firewall rules that control the traffic to your load balancer.

Step 5.f : Select an existing security group : freedom

Step 5.g : Listeners and routing : 

A listener is a process that checks for connection requests using the port and protocol you configure. The rules that you define for a listener determine how the load balancer routes requests to its registered targets.: Here we are defining the rules for 443 port number. 

If a request comes with https protocol for  443 port , The default Action we select as Forward to the Target Group we created  "Ohio-tg" . Please note that the Default action is a forward action that you define for the default rule. This means that if the conditions for none of the listener's rules are met, then the action for the default rule is performed.

 ![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/700b407d-e385-4583-bfa2-9b039b0b0354)

Now under Secure listener settings in Load balancer, we need to configure Security Policy. Load balancer uses a Secure Socket Layer (SSL) negotiation configuration, known as a security policy, to negotiate SSL connections with clients.

In order to have an SSL, you can purchase and issue certificate for your domain from AWS Certificate Manager (ACM).

Use AWS Certificate Manager (ACM) to provision, manage, and deploy public and private SSL/TLS certificates for use with AWS services and your internal connected resources. ACM removes the time-consuming manual process of purchasing, uploading, and renewing SSL/TLS certificates.

Step 5.h : # ACM : 

With AWS Certificate Manager (ACM) we can provision and manage SSL/TLS certificates for your AWS based websites and applications. We use ACM to create or import and then manage a certificate. You must use other AWS services to deploy the certificate to your website or application.

Step 5.h.1 : 

AMC Certificate Request Demo : 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/8ac8e185-7bc6-4195-a1fc-026396017a61)

Requesting for a public Certificate : 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/ed57d567-5fbb-446d-a21b-9404d99ae549)

We need to provide the fully qualified domain name for the SSL purchase.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/38e1381a-2d30-4925-b2f6-e16df04d0627)

We are providing DNS validation as the method of validation

The Certificate will list with Pending validation Status. We need to Validate the request by clicking create records in Route53. Once the records are added to Route53, the Certificate request will be validated and  the status will changed to "Issued".

Here, I am loading the certificate created for nisichandra.in domain from ACM. This certificate will automatically be added to the listener certificate list.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/8a8521cb-b760-44e7-ae4c-b26e074316dc)
 
Step 5.i : Now Click on Create Load Balancer.

Now the Load balancer has been created and It will be functional with in a minute.
 
# Step 5.j : Adding Additional HTTP Port 80 Listener 

 Step 5.j.a : Now from Load balancers, Select the Load balancer we have created "Ohio-load-balancer". Under the Listeners Tab we can see the Load balancer port 443 rule. A listener checks for connection requests on its port and protocol. Traffic received by the listener is routed to target groups according to its rules. Here we are opening another Listener port 80 for Load balancer by clicking "Add Listener" option

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/5d9f7853-da0b-44b2-82de-2fd63ec5edf0)

 Step 5.j.b : Listener details: HTTP:80 
 Step 5.j.c : Protocol :HTTP
 Step 5.j.d : Port : 80 
 Step 5.j.e : Default Action : Specify the default actions for traffic on this listener : **Redirect**
 Step 5.j.f : Protocol :HTTPS
 Step 5.j.g : Port : 443 
 Step 5.j.h : Status code :301 Permanently Moved
 Step 5.j.i : Click on Add.
Now the new Port 80 listener is opened.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/55f3752c-35f2-4da1-b12b-86107d4d6db4)

# Step  6. Create Application balancer in North Virginia  with ACM certificates

Step 6.a : In the EC2 management console move to Virginia Region , Click on Load Balancer >> Load Balancer >>

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/c775ff19-7e18-4cd2-af5b-2799499f4311)

Step 6.b : Application Load Balancer >> Create

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/c3b56dbf-87ca-4f3c-abc4-c2a15ea0a9fa)

Under Basic configuration :

Step 6.c : Provide the name of Application Load Balancer : "Virginia-load-balancer"

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/791fe31a-c01f-4c1b-a742-cdbb5b7fda65)

Step 6.d : Under Network mapping : Select at least two Availability Zones and one subnet per zone. The load balancer routes traffic to targets in these Availability Zones only. Availability Zones that are not supported by the load balancer or the VPC are not available for selection.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/8667f38a-a4d5-49ea-a3af-426b1ab9d8c4)

Step 6.e: Select The Security Group : A security group is a set of firewall rules that control the traffic to your load balancer.

Step 6.f : Select an existing security group : nisi-freedom

Step 6.g : Listeners and routing :

A listener is a process that checks for connection requests using the port and protocol you configure. The rules that you define for a listener determine how the load balancer routes requests to its registered targets.: Here we are defining the rules for 443 port number.

If a request comes with https protocol for 443 port , The default Action we select as Forward to the Target Group we created "virginia-tg". Please note that the Default action is a forward action that you define for the default rule. This means that if the conditions for none of the listener's rules are met, then the action for the default rule is performed.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/cb7698f5-b522-44f1-8b7f-12367f2bc849)

Now under Secure listener settings in Load balancer, we need to configure Security Policy. Load balancer uses a Secure Socket Layer (SSL) negotiation configuration, known as a security policy, to negotiate SSL connections with clients.

In order to have an SSL, you can purchase and issue certificate for your domain from AWS Certificate Manager (ACM) from US East N.Virginia Region,

Here, I am loading the certificate created for nisichandra.in domain in Virginia region from ACM. This certificate will automatically be added to the listener certificate list.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/4c85df0b-2086-4a71-a72a-e4910643ea20)

Step 6.i : Now Click on Create Load Balancer.

Now the Load balancer has been created and It will be functional with in a minute.

Step 6.j : Adding Additional HTTP Port 80 Listener

Now from Load balancers list, Select the Load balancer we have created "Virginia-load-balancer". Under the Listeners Tab we can see the Load balancer port 443 rule. A listener checks for connection requests on its port and protocol. Traffic received by the listener is routed to target groups according to its rules. Here we are opening another Listener port 80 for Load balancer by clicking "Add Listener" option.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/6c261962-eb38-4caa-a1f5-e8694444f48f)

Adding another Listener port 80 for Load balancer:

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/428f302d-3919-490a-bdb3-89b575c3da20)

# Step 6.k : Managing 443 Rules

Now we are editing Rules of Listener 443 . 

Step 6.k.a :  Select on "Protocol: Port 443" and  Click on Actions >> Manage Rules :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/99f5fbfa-b779-424c-a119-4ba6b0bf958f)

 Step 6.k.b : You may see the HTTPS 443: default action rule over there. 

Step 6.k.c : Now we can add new rule By clicking on the + symbol available on the top menu. Then click on insert rule.

 Step 6.k.d : We can Insert Rule by clicking on Add condition option and Select host header to set rules based on host header value in the HTTPS requests.

Step 6.k.e : We can set the IF host header value as shopping.nisichandra.in. and the THEN add action filed value "Forward to" Select the Target Group, where the request has to be routed.

Step 6.k.f : Then click on the tick mark and Save the rule.
 
 ![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/a48fd96a-b3b1-42f2-954d-b2308af859d2)

Step 6.k.g : Now, we need to edit  HTTPS 443: default action rule. You may click on the pencil icon on top and near to the default rule to edit it.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/b4301251-16a1-43c8-9f82-988eea4d47c3)

Step 6.k.h : We can mention the rule as below : 

IF(all match) : Requests otherwise not routed
Delete the present default rule and set as below : 
Add action >> Return Fixed Response >> Response code :503 ; Content-Type :text/ html ;Response body : <p> Site Not Found </p>; click on the tick mark and Update.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/e253d708-f6ae-4e1f-8de5-5e09fe169c12)

# Step  7. Apply weighted routing for "shopping.nisichandra.in" using Route 53.

Now we need to point the record shopping.nisichandra.in via Route53 Hosted Zone "nisichandra.in" using alias and weighted routing method.

Amazon Route 53 is a highly available and scalable Domain Name System (DNS) web service. Hosted zone is a container for records, which include information about how you want to route traffic for a domain and all of its subdomains. A hosted zone has the same name as the corresponding domain. Regarding Route53 domain Registration, you may refer the [DOC](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/welcome-domain-registration.html).

https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/welcome-domain-registration.html for more details

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/9aa4a7e9-0425-43f1-bb9e-5568b1dc3e00)

Step 8.a : IN Amazon EC2 console, you may find the Route 53 Service and under DNS management, you can find the hosted zone. Once you click on the Hosted zone, you can view the Hosted Zones and by click on the domain name , you will be able to add the desired records.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/b8e8a34e-349d-401c-bf2b-ad9ae3c1dedc)

Step 8.b : You may click on Create Record option and add the records.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/2d305c8e-3abd-49aa-bccc-a1eb70f2d1c7)

Step 8.c : Here, I am adding the record shopping.nisichandra.in aliasing to the load balancer. The aliasing will helps to assign the IP address directly to the instance's public IP address without a CNAME setup and there by facilitates faster DNS resolution.

Record name: Shopping
Alias: Enable by drag and Select
Route traffic to : Alias to Application and Classic Load Balancer
Choose Region : US-East(Ohio)[Us-East-Ohio]
Choose Load Balancer : dualstack.Shopping-app-732104280.ap-south-1.elb.amazonaws.com
Click on Create.

 ![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/0b77cb32-018e-40e5-a1d4-63ba1b5d1ddd)

In weighted routing, we need to click on "Add another record and , set the next DNS record.

I am adding the record shopping.nisichandra.in aliasing to the load balancer in Virginia Region. The aliasing will helps to assign the IP address directly to the instance's public IP address without a CNAME setup and there by facilitates faster DNS resolution.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/c55e86f5-0e05-4f7c-869d-d7c02dcab11a)

Step 8.d : Now we can test the Website by accessing **http://shopping.nisichandra.in** .When the customers access shopping.nisichandra.in it will be redirected to https://shopping.nisichandra.in as per the Port 80 rule redirection option we have set and load balancer Listener Settings in each Us East (Ohio) and US East Virginia Regions.

The URL http://shopping.nisichandra.in/ will display the load balancer results from East (Ohio) and US East Virginia Regions simultaneously as we set equal Weight for the shopping.nisichandra.in Application Load Balancer Alias Weighted DNS Records.

 ![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/51089652-20db-4f80-ae7e-a23ca5eb3753)

The traffic will be routed to each load balancers created in Us East (Ohio) and US East Virginia Regions based on the Weight we have set in Ropute53. If we set 200 weight for US East Virginia Region Load balancer, the all the traffic will be routed to US East Virginia Region. We can ignore the traffic to Us East (Ohio) by settings its Weight value to zero.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/c8cfd4a4-f099-41dd-bb4f-581d60ee706c)

 
Thank you for reading..!
Hope it helped you..!