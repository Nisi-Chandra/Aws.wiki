In this article, we will see how to Load balance load balancers in different regions using weighted routing.

# Weighted routing :

Weighted routing lets you associate multiple resources with a single domain name (example.com) or subdomain name (acme.example.com) and choose how much traffic is routed to each resource. This can be useful for a variety of purposes, including load balancing and testing new versions of software.

To configure weighted routing, you create records that have the same name and type for each of your resources. You assign each record a relative weight that corresponds with how much traffic you want to send to each resource. Amazon Route 53 sends traffic to a resource based on the weight that you assign to the record as a proportion of the total weight for all records in the group:


					Formula for how much traffic is routed to a given resource: 
						weight for a specified record / sum of the weights for all records.
				
For example, if you want to send a tiny portion of your traffic to one resource and the rest to another resource, you might specify weights of 1 and 255. The resource with a weight of 1 gets 1/256th of the traffic (1/(1+255)), and the other resource gets 255/256ths (255/(1+255)). You can gradually change the balance by changing the weights. If you want to stop sending traffic to a resource, you can change the weight for that record to 0.

You can use weighted routing policy for records in a public or private hosted zone.

# Deployment Architecture : 

We will see how we can achieve the same:

First , we will create two application load balancers in Ohio  and North Virginia  different regions.

1. Application load balancer in Ohio region : shopping.nisichandra.in
2. Application Load balancer in North Virginia : shopping.load.nisichandra.in

Then we will configure the load balancers "shopping.nisichandra.in"  with weighted routing.

Now We can see the detailed steps involved in it.

# Steps : 

Step  1. Create two Instance in Ohio Region 
Step  2. Create two  Instance in North Virginia
Step  3. Create Target Group in Ohio Region 
Step  4. Create Target Group in North Virginia
Step  5. Create Application balancer in Ohio Region with ACM certificates
Step  6. Create Application balancer in North Virginia  with ACM certificates
Step  7. Apply weighted routing for "shopping.nisichandra.in" using Route 53.

# Step  1. Create two Instance in Ohio Region 

Select the region as Ohio from AWS console and proceed with creating an Instance "Instance-ohio-1"  "ohio-instance-2".  

Step 1.a: In order to create instance, first of all make sure that you have created a key pair and security group.

Step 1.b: Provide the Instance name and Select the Amazon Linux AMI :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/45d6285b-3bc7-4c93-bd4b-d8040febd3ee)

Step 1.c: Select the Instance type :t2.micro, Key pair :Ohio key pair, Network settings Subnet Info Availability Zone :us-east-2a.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/62e76070-4ec3-43d1-84a1-d804523f87e5)

Step 1.d: Firewall (security groups)   

A security group is a set of firewall rules that control the traffic for your instance. Add rules to allow specific traffic to reach your instance. Provide the security group you have created : Freedom.

Step 1.e: You may try creating Instance with below User data:

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/a227efdd-5e4c-417a-b3b6-25687cb0a51d)

Step 1.f:Now click on Instance Launch. Now the Instance "ohio-instance-1" has been created. 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/7a058751-c425-497f-9d21-cfb053448e71)

Step 1.g :  Create an Instance "ohio-instance-2" in Availability Zone :us-east-2b with same user data.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/160689c9-63aa-4eb5-9909-a6bcfb61bc4c)

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/c6945c84-8971-476b-91a2-12969ddb3942)

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/a227efdd-5e4c-417a-b3b6-25687cb0a51d)

Step 1.h:Now click on Instance Launch. Now the Instance "ohio-instance-2" has been created. 

# Step  2. Create two Instance in North Virginia Region 

Step 2.1a :  From AWS console, move to North Virginia Region and proceed with creating an Instance "Instance-Virginia-1"  "Instance-Virginia-2".  in us-east-1a and us-east-1b Availability Zones. You need to create security Group and key pair for North Virginia Region to create the Instances.

Instance 1 Creation : 
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/11d648de-1ed4-48c5-b99b-3ddc93457fc4)
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/6272dd61-f028-4153-823f-9775d45573b6)
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/055f4eaa-3a7c-483b-ab1a-bc0c940d651a)

Now the Instance "Instance-Virginia-1" has been created.

Next we need to create the second instance Instance-Virginia-2 : 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/5cafacf6-4c4a-425a-93d4-a74fb802e8b8)
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/d1ce8db8-9212-491d-89d1-a2bef9cdabe9)
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/fcebde93-ce35-4e75-bf33-ca4931424ebf)

Now the Instance "Instance-Virginia-2" has been created.

# Step 3: Create Target group in Ohio Region : 

First we are going to create Target group in Ohio Region : 

From AWS console ,Select Ohio Region and Click on target Group .  Provide a name for Target Group: "Ohio-tg".

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/f309c809-4057-437a-84a4-54550377c3e7)

Provide the health check details :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/700c0f3a-6646-4961-92aa-cbc747ab74eb)

Add the instances to Target Group and Create target Group : 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/802003f2-89fa-41d9-8ed1-06388b5d0c37)

Now the target group has been created :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/c246f7bd-ae4e-46d1-ba0f-9d44fca1b28c)

# Step 4: Create Target group in North Virginia : 

From AWS console,  Click on target Group . Provide a name for Target Group : "virgina-tg".
 
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/939b8f03-e2a8-4984-b79a-3f71e69a55a4)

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

 Step 5.d : Under Network mapping : Select at least two Availability Zones and one subnet per zone. The load balancer routes traffic to targets in these Availability Zones only. Availability Zones that are not supported by the load balancer or the VPC are not available for selection.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/0c11b889-8847-432d-ac68-19a9aca85855)

Select The Security Group : A security group is a set of firewall rules that control the traffic to your load balancer.

Step 5.f : Select an existing security group : freedom

Step 5.g : Listeners and routing : 

A listener is a process that checks for connection requests using the port and protocol you configure. The rules that you define for a listener determine how the load balancer routes requests to its registered targets.: Here we are defining the rules for 443 port number. 

If a request comes with https protocol for  443 port , The default Action we select as Forward to the Target Group we created  "Ohio-tg" . Please note that the Default action is a forward action that you define for the default rule. This means that if the conditions for none of the listener's rules are met, then the action for the default rule is performed.

 ![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/700b407d-e385-4583-bfa2-9b039b0b0354)

Step 5.h : # ACM : 

With AWS Certificate Manager (ACM) you can provision and manage SSL/TLS certificates for your AWS based websites and applications. You use ACM to create or import and then manage a certificate. You must use other AWS services to deploy the certificate to your website or application.

Step 5.h.1 : 

AMC Certificate Request Demo : 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/8ac8e185-7bc6-4195-a1fc-026396017a61)

Requesting for a public Certificate : 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/ed57d567-5fbb-446d-a21b-9404d99ae549)

We need to provide the fully qualified domain name for the SSL purchase.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/38e1381a-2d30-4925-b2f6-e16df04d0627)

We are providing DNS validation as default method of verification

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/2ef66a15-1c93-4230-b264-fe58f92875a2)

Now under Secure listener settings in Load balancer, we need to configure Security Policy. Load balancer uses a Secure Socket Layer (SSL) negotiation configuration, known as a security policy, to negotiate SSL connections with clients.

In order to have an SSL, you  can purchase and issue certificate for your domain from AWS Certificate Manager (ACM).

Use AWS Certificate Manager (ACM) to provision, manage, and deploy public and private SSL/TLS certificates for use with AWS services and your internal connected resources. ACM removes the time-consuming manual process of purchasing, uploading, and renewing SSL/TLS certificates.

Here, I am loading the certificate created for nisichandra.in domain from ACM. This certificate will automatically be added to the listener certificate list.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/8a8521cb-b760-44e7-ae4c-b26e074316dc)
 
Step 5.i : Now Click on Create Load Balancer.

Now the Load balancer has been created and It will be functional with in a minute.

 
# Step 6 : Adding Additional HTTP Port 80 Listener 

 Step 6.a : Now from Load balancers, Select the Load balancer we have created "Ohio-load-balancer". Under the Listeners Tab we can see the Load balancer port 443 rule. A listener checks for connection requests on its port and protocol. Traffic received by the listener is routed to target groups according to its rules. Here we are opening another Listner port 80 for Load balancer by clicking "Add Listner" option

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/5d9f7853-da0b-44b2-82de-2fd63ec5edf0)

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
