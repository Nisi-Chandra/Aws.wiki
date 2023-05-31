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
Step 4 : Create an Application Load Balancer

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


Step 2: # Create an AutoScaling Group :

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

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/dd513311-0548-4530-813d-8f50b1d3088a)
