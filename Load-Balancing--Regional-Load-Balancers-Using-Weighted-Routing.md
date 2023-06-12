In this article, we will see how to Load balance load balancers in different regions using weighted routing.

Weighted routing lets you associate multiple resources with a single domain name (example.com) or subdomain name (acme.example.com) and choose how much traffic is routed to each resource. This can be useful for a variety of purposes, including load balancing and testing new versions of software.

To configure weighted routing, you create records that have the same name and type for each of your resources. You assign each record a relative weight that corresponds with how much traffic you want to send to each resource. Amazon Route 53 sends traffic to a resource based on the weight that you assign to the record as a proportion of the total weight for all records in the group:


					Formula for how much traffic is routed to a given resource: 
						weight for a specified record / sum of the weights for all records.
				
For example, if you want to send a tiny portion of your traffic to one resource and the rest to another resource, you might specify weights of 1 and 255. The resource with a weight of 1 gets 1/256th of the traffic (1/(1+255)), and the other resource gets 255/256ths (255/(1+255)). You can gradually change the balance by changing the weights. If you want to stop sending traffic to a resource, you can change the weight for that record to 0.

You can use weighted routing policy for records in a public or private hosted zone.

We will see how we can achieve the same:

First , we will create two application load balancers in Ohio  and North Virginia  different regions.

1. Application load balancer in Ohio region : shopping.nisichandra.in
2. Application Load balancer in North Virginia : shopping.load.nisichandra.in

Then we will configure the load balancers "shopping.nisichandra.in"  with weighted routing.

Now We can see the detailed steps involved in it.

Step  1. Create two Instance in Ohio Region 
Step  2. Create two  Instance in North Virginia
Step  3. Create Target Group in Ohio Region 
Step  4. Create Target Group in North Virginia
Step  5. Create Application balancer in Ohio Region 
Step  6. Create Application balancer in North Virginia
Step  7. Apply weighted routing for "shopping.nisichandra.in" using Route 53.

Step  1. Create two Instance in Ohio Region 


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

Step 2 : From AWS console, move to North Virginia Region and proceed with creating an Instance "Instance-Virginia-1"  "Instance-Virginia-2".  in us-east-1a and us-east-1b Availability Zones. You need to create security Group and key pair for North Virginia Region to create the Instances.

Instance 1 Creation : 
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/11d648de-1ed4-48c5-b99b-3ddc93457fc4)
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/6272dd61-f028-4153-823f-9775d45573b6)
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/055f4eaa-3a7c-483b-ab1a-bc0c940d651a)

Now the Instance "Instance-Virginia-1" has been created.


 Instance 2 Creation : 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/5cafacf6-4c4a-425a-93d4-a74fb802e8b8)
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/d1ce8db8-9212-491d-89d1-a2bef9cdabe9)
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/fcebde93-ce35-4e75-bf33-ca4931424ebf)

Now the Instance "Instance-Virginia-2" has been created.

Step 2: Create Target group in Ohio Region and North Virginia : 

First we are going to create Target group in Ohio Region : 

From AWS console ,Select Ohio Region and Click on target Group .  Provide a name for Target Group: "Ohio-tg".

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/f309c809-4057-437a-84a4-54550377c3e7)

Provide the health check details :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/700c0f3a-6646-4961-92aa-cbc747ab74eb)

Add the instances to Target Group : 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/802003f2-89fa-41d9-8ed1-06388b5d0c37)

From AWS console,  Click on target Group . Provide a name for Target Group : "virgina-tg".

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/9dcea754-fc9f-42c0-9b2b-92774bab2e80)

 Add the instances to Target Group : 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/a00d28f3-f505-498b-9c67-d0e887cd2e7b)



 
