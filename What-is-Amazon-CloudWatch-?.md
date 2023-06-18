# Amazon CloudWatch

Amazon CloudWatch is an AWS monitoring and management service which is designed for the purpose of monitoring and maintaining the services and resources which are used in AWS like Load balancers, EC2 Instances etc.

When we start an EC2 instance, the Amazon CloudWatch service connect to the corresponding hypervisor and collect all the parameter details like Disk I/O operations, CPU utilizations. Network utilizations etc. will record. 

Amazon CloudWatch service is working based on PULL model. CloudWatch service is collecting the data from Hypervisor and storing. The average utilization of the past one minute is recorded as the next data point.

Amazon CloudWatch will not store Memory related details. 

CloudWatch provides up to one-minute visibility of metrics and logs data, 15 months of data retention (metrics), and the ability to perform calculations on metrics. This allows us to perform historical analysis for cost optimization and derive real-time insights into optimizing applications and infrastructure resources.  

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/19aaa7f4-daa8-427c-9492-cb366717cec7)


CloudWatch will send the notification, only after breaching the mentioned number of threshold value Datapoints at a mentioned timeframe. For example, We can set the alarm to fire, when out of 5 datapoints window, 3 should reach the threshold value in a 60 minutes timeframe. [There will be a total of 60 Datapoints.]. The window will be considered as a sliding window across the Datapoints.

Suppose we have time and CPU utilization Graph as shown in the pic :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/e3e96014-fb4b-46d9-ac7a-95949630eae1)

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/28876ec1-089e-4005-9560-00495fda27aa)

Here, we have 10 Datapoints.

Threshold value to breach we have set as :  50

Datapoints to alarm : 3 out of 4 : Means, we can set CloudWatch to consider 4 Datapoints at a time and in that, if any 3 Datapoints reaches the threshold, alarm will trigger. It Define the number of datapoints [3] within the evaluation period [4] that must be breaching to cause the alarm to go to ALARM state.

Consecutive Data points will be considered for evaluation. For better understanding, we can consider this as a sliding Window frame [Window 1, Window 2, Window 3 as shown in graph]

Window 1 : Datapoint  : 20,40,30,50  : No Alarm will trigger. Since threshold value 50, and is reached only 1 time in a window.

Window 2 : Datapoint  : 40,30,50,60 : No Alarm will trigger. Since threshold value is 50, and is reached only 2 time in a window.

Window 3 : Datapoint  : 30,50,60,55 : Alarm will trigger. Since threshold value 50 is reached 3 times in a window frame.  

Window 4 : Datapoint  : 50,60,55,50 : Alarm will NOT trigger. Once the Alarm is triggered, it will continue in Alarm state, until a state change occur. 

Amazon CloudWatch provides a real time monitoring statistics. CloudWatch gives us actionable insights that help to optimize application performance, manage resource utilization, and understand system-wide operational health. 

Amazon CloudWatch by default shows 5 minutes average statistics in Free version. We can see the one minute average statistics in CloudWatch Paid version.

Amazon CloudWatch Architecture : 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/850bc2f5-7f12-4353-900e-241ee44afe21)


Now we will see how to set a CloudWatch Alarm for an EC2 instance in AWS console.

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

Step 7 : Provide a user data script to install, enable and restart httpd and crond services. We have also wrote a script to install Stress in the instance. stress is a workload generator tool designed to subject your system to a configurable measure of CPU, memory, I/O and disk stress. 

Then click on Launch Instance.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/680a9fb4-dcbb-463b-ac67-233277d9ee98)

 Step 8 : Now the Instance has been launched.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/774c6cf5-e19d-4169-99d0-478ca9828da8)

 ====
# Configuring CloudWatch monitoring for Auto Scaling instances :

Here We are Configuring the CloudWatch Alarm settings for Auto Scaling Group.

In order to create Autoscaling group, we can create a Launch Template.

1. Creating Launch Template:

Aws console > Under Instances Section > Launch Templates >> Click on Create "Launch Templates".

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/3812b1ca-1b04-4c15-9575-b061dd08b730)

Provide Launch template name and description :

 Launch template name : Dynamic-LT

Template version description : Dynamic-LT-version-1

Auto Scaling guidance : Select this if you intend to use this template with EC2 Auto Scaling

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/e21b4a98-4bad-41d1-8efe-971c0e73593b)

Application and OS Images Amazon Machine Image (AMI) : Amazon Linux 2023 : ami-057752b3f1d6c4d6c

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/3b8415e1-1f71-45de-a701-245a7de67262)

Instance type : t2.micro

Key Pair : Your key pair

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/21db1947-b83a-4f2d-a6dd-d332f66851ba)

Network Settings >> Security Group : Your Security Group.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/dd2049ae-db40-4db3-8e5c-357b8d8d2f74)
 
Storage : Default : 8 GB Root volume
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/ebb6931a-2b6a-4b56-a7e1-10b641c88d7d)

Resource tags  

Name : Dynamic-Instance-1

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/bdda64f9-25fc-419d-afaf-66f098d51586)

Under Advanced settings : 

Detailed CloudWatch monitoring : Enables you to monitor, collect, and analyze metrics about your instances through Amazon CloudWatch. Additional charges apply if enabled. Enable 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/4d3cc2af-ef6f-415f-9e3b-9ec981466d82)

Provide the Userdata and Click on Launch Template.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/20232d77-3375-4869-9f8f-67f067d6cab0)

Now the Launch Template has been created successfully.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/6ce9ea9d-c692-4d52-9d9c-2a6c8cb83882)

Click on "View Launch Templates", we can see the created "Launch Template"

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/0a7a9f7d-3aaa-42a9-9260-b441b0decd7a)

Step 2 : Now we are going to create Auto Scaling Group:

From AWS console > Auto Scaling >> Auto Scaling Groups >> Click on  "Create Auto Scaling Group"

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/6e9abc9e-1d63-432f-b54c-6d94104763ad)

Provide the Auto Scaling group name : Dynamic-asg and Load the Launch Template "Dynamic-LT" we have created .

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/29dfe346-b3c2-43c3-af7c-a7cecb291ca0)

Under Network settings >> Select the VPC and Subnets where the Instance to be launched : ap-south-1a and ap-south-1b

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/a61535bf-94c7-4256-9ea0-c69ae9492274)

Instance type requirements : You can keep the same instance attributes or instance type from your launch template, or you can choose to override the launch template by specifying different instance attributes or manually adding instance types.

Here, we are keeping the same as  launch template and click on Next.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/d77d37e2-106a-4bcc-8541-527a75ae465d)

Load Balancing : No Load Balancer.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/e7376dcd-0444-49d3-b10b-5a0971cb5988)

Health Check : 120 Seconds 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/9b2919f0-1208-4699-8a34-e62b86d2721e)

Under Additional settings >> Enable group metrics collection within CloudWatch : Enable

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/017b5f5a-a9dc-44a5-8c4d-c0e0c68b217c)

Configure group size and scaling policies :

Desired capacity : Represents the initial capacity of the Auto Scaling group at the time of creation.

Maximum capacity : This is the maximum number of instances that your autoscaling group can have

Minimum capacity : This is the minimum number of instances that your autoscaling group required.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/95e84c49-489b-44b3-b3a9-48f11472d432)

Scaling Policies : None 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/005b2686-6844-44d0-bff5-b964c4fb67b0)

Instance scale-in protection: If protect from scale in is enabled, newly launched instances will be protected from scale in by default.
We have not enabled this feature. Click on Next 
 
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/99fb203b-71c4-4697-9efa-e379f3d7a876)

Add notifications : Send notifications to SNS topics whenever Amazon EC2 Auto Scaling launches or terminates the EC2 instances in your Auto Scaling group

Click on Add Notification :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/3e4e8be1-b371-4951-9236-765b5460037c)

Click on Create a Topic :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/f2695491-4752-4c8c-aa1e-bf0ca1647cc9)

Provide SNS Topic and Recipient Eaail ID : 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/392c3ebb-b904-4afa-84f3-2923835ca4e1)

Add tags : Prove a Name Tag as Dynamic Instance and click on Next.
 
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/d8caefc7-bbb5-44a4-96f1-22b16aeec0fd)

Review and click on "Create Auto Scaling group" Now the Auto Scaling group has been created.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/bc00f32e-b827-412d-859e-f1445610c938)

Now Under Instances, a new instance "Dynamic-Instance" has been launched as per Autoscaling Group.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/9aa3242c-924a-47ca-aa77-efdf7d72faaf)

Now we can configure the Alert from CloudWatch that, if the server load (CPU utilization] is increasing, an automatic Scale Out has to take place. Normally these setups will be done for High end shopping websites, which gets more traffic.

Now, from AWS console Navigate to Services >> CloudWatch.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/4a83a66a-7fce-4dbe-add7-632841a681cd)

From CloudWatch >> Alarm Section >> Create Alarm

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/b593dd79-2f12-4891-81e8-158136eb0617)

Specify metric and conditions : Click on "Select Metric"
 
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/e646d723-3afc-4978-8ac0-4bc186840f6e)

Select "EC2"

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/a142b588-1b49-4eb8-9293-2cf44fe5b620)

Under Ec2 >>  Select By Auto Scaling Group" Metric

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/67983881-fedb-40ca-890a-33ef532738e7)

Here, CloudWatch has collected nearly 51 Metrics related to our Auto Scaling Group Dynamic-asg. We are selecting "CPUUtilization" metrics here. and Clcik on Select metric.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/a8e78b87-cb7d-4e5b-8812-8812779a0009)

Now we have to set up alert from "Specify metric and conditions" Section.

 ![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/c5681574-82f8-49ab-99d0-b421beeb7a5b)


By Default , the period is 1 Minutes.

Threshold type : Static : Use a value as a threshold
Whenever CPUUtilization is... : Define the alarm condition : We set as Greater/Equal >= threshold
than… : Define the threshold value [Must be a number] : 50 

Additional configuration : Datapoints to alarm : Define the number of datapoints within the evaluation period that must be breaching to cause the alarm to go to ALARM state : We are setting 3 out of 4

Missing data treatment : How to treat missing data when evaluating the alarm : Treat Missing Data as Missing. and Click on Next

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/4cd99694-835d-4469-b2f2-62aec49d0549)


Under Configure actions, we need to set when the Notification that should trigger by SNS.
Alarm state trigger : Define the alarm state that will trigger this action : In Alarm : The metric or expression is outside of the defined threshold.
Send a notification to the following SNS topic : Create a New Topic : The Email that need to trigger.
Create a new topic… : The topic name must be unique. : CloudWatch-Alarm-Load-Spike
Email endpoints that will receive the notification… : Add a comma-separated list of email addresses. Each address will be added as a subscription to the topic above. :Provide the email IDs, where the notification has to receive.
Click on "Create Topic"
Here Alarm is created by CloudWatch and Notification is generated by SNS.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/2a699261-55f2-447d-a88e-ce06e644dfc2)

Once we create the Topic, we will get a Subscription Email to the provided email ID. We need to confirm the  subscription to receive further SNS Alert Emails.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/88fd2661-52c3-436d-a639-f7c7067a6005)

Subscription Confirmed.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/3e930208-04e0-4b85-90a7-0f44e80e110b)

Now proceed to Next :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/6201290e-67c4-406a-897d-1357dfe2495a)

Add name and description :Provide name and description for the CloudWatch Alarm.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/74b93d68-9d2b-44c5-8bb5-597d73e7a0e1)

Next, Preview and create CloudWatch  Alarm by clicking "Create Alarm"

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/a9202813-d32a-4b66-ae46-a4f00b55e0a0)

Now the Alarm has been created and is in Insufficient Data Status. That Means, It is collecting the Metrics.

Now we are creating a Load decrease Alarm using the same steps we used before.
From CloudWatch >> Alarm Section >> Create Alarm

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/b593dd79-2f12-4891-81e8-158136eb0617)

Specify metric and conditions : Click on "Select Metric"
 
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/e646d723-3afc-4978-8ac0-4bc186840f6e)

Select "EC2"

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/a142b588-1b49-4eb8-9293-2cf44fe5b620)

Under Ec2 >>  Select By Auto Scaling Group" Metric

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/67983881-fedb-40ca-890a-33ef532738e7)


Selecting "CPUUtilization" metrics here; and Clcik on Select metric.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/a8e78b87-cb7d-4e5b-8812-8812779a0009)

Under "Specify metric and conditions",

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/c5681574-82f8-49ab-99d0-b421beeb7a5b)

By Default , the period is 5 Minutes. We are setting it for one minute.

Threshold type : Static : Use a value as a threshold

Whenever CPUUtilization is... : Define the alarm condition : We set as  Lower/Equal<= threshold 

than… : Define the threshold value [Must be a number] : 30 

Additional configuration : Datapoints to alarm : 3 out of 4

Missing data treatment : How to treat missing data when evaluating the alarm : Treat Missing Data as Missing. and Click on Next

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/dfef8935-b330-472b-bb93-cc70220bd4ab)

Under Configure actions, we need to set when the Notification that should trigger by SNS.
 
Alarm state trigger : Define the alarm state that will trigger this action : In Alarm 

Send a notification to the following SNS topic : Create a New Topic : The Email that need to trigger.

Create a new topic… : The topic name must be unique. : CloudWatch-Alarm-Load-Decrease

Email endpoints that will receive the notification… : The email ID to receive and click on Create Topic.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/827683e8-6fae-4d8c-989c-1a211a8b1c6f)

Confirm the email Subscription :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/76e2c112-db78-4089-a43d-727086cd9222)
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/36e0e3dc-0b47-4ed0-9269-011153c96d5c)

Add name and description :Provide name and description for the CloudWatch Alarm.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/3d5af740-d17b-4b81-ab02-eabe65cc45fb)

Click on Next >> Preview and create >> CloudWatch Alarm for Load Decrease.

Now both the alarms has been created.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/52411dd4-48c8-4a1e-9a2e-47aa0460e450)

Here, we can see that the "CloudWatch-Alarm-Load-Spike" is in "OK" status. Since the load of autoscaling group is NOT higher than 50 threshold value, the Alarm State is in OK.

The Alert "CloudWatch-Alarm-Load-Decrease-From CloudWatch" is in "In alarm" status. Since the load of autoscaling group is less higher than 30 threshold value, the Alarm State is "In alarm". We can see that a new SNS alert has been came to the notification email ID. 
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/20451185-431c-45e4-b7b6-db2357b36a93)

Now we are editing the Autoscaling group for setting up the scaling feature in "Create dynamic scaling policy".

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/cc579021-3fa4-4074-8961-12bec5ba1389)

Policy type : Simple Scaling
Scaling policy name : Give a name for this policy : Instance-Add-Policy
CloudWatch alarm : CloudWatch Alarm to Trigger this policy or [Choose an alarm that can scale capacity whenever:]  : CloudWatch-Alarm-Load-Spike
 And then wait : 300 seconds before allowing another scaling activity :
Take the action : Add 1 Instance. [ Make sure the number of Maximum Capacity of the Autoscaling group allow this increase] and click on create. Now a Dynamic scaling policy has been created.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/5ed388a9-68b1-48e1-8e2b-1a57a5934ca6)

Now whenever the CloudWatch Alarm "CloudWatch-Alarm-Load-Spike" becomes in "In Alarm State", this autoscaling policy will trigger an action to add 1 instance to Autoscaling group.

Now again we are adding another dynamic scaling policy to Auto Scaling group to trigger an action when the CloudWatch "CloudWatch-Alarm-Load-Decrease" alarm triggers.

Policy type : Simple Scaling
Scaling policy name : Give a name for this policy : Instance-Decrease-Policy
CloudWatch alarm : CloudWatch Alarm to Trigger this policy or [Choose an alarm that can scale capacity whenever:]  : CloudWatch-Alarm-Load-Decrease
And then wait : 300 seconds before allowing another scaling activity :
Take the action : Remove 1 Instance. [ Make sure the number of Minimum Capacity of the Autoscaling group allow this Decrease] and click on create. Now the second Dynamic scaling policy has been created for the Autoscaling Group.
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/9043d734-2d0c-4a88-afe2-1a73567d964d)


Now we can increase the autoscaling group instance load artificially with stress command and see, how the alerts works.

Increasing the load : Connect the Ec2 instance in the autoscaling group and run the command :

stress -c 1 --timeout 300

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/63b08f11-72a7-4ae5-8147-a771b3ce41f0)

The CPU Utilization : htop command output :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/442b96d0-8086-4d80-807b-089e6e0e5e2f)

The "CloudWatch-Alarm-Load-Decrease-From CloudWatch" Alter Status : OK :  As the autoscaling group Instance load is Not less than 30. [ Alarm not triggered]

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/86bbff2d-40af-48b9-90ae-4bafa8392016)

After 4 Datapoints checks [4 minutes] , "CloudWatch-Alarm-Load-Spike" Alert Status becomes "In Alert" Status. As the autoscaling group Instance load is MORE THAN 50.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/a1624182-e44e-4016-88b3-ac6bf98dc890)

 When the "CloudWatch-Alarm-Load-Spike" Alert Status becomes "In Alert", we can see that the Autoscaling Dynamic Policy " Instance-Add-Policy" is also triggered and a new instance got created.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/e05eef8e-0f7f-408e-a19b-a650e074a607)

Now after stopping the Stress tool, the server CPU usage will become reduced and the "CloudWatch-Alarm-Load-Decrease-From CloudWatch" will get triggered and the Alert Status will become "In Alert".

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/8883d515-a8bd-4ea1-9294-51ad9f4c7bce)

When the "CloudWatch-Alarm-Load-Decrease-From CloudWatch" Alert Status becomes "In Alert" , we can see that the Autoscaling Dynamic Policy " Instance-Remove-Policy" is also triggered and the instance got terminated.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/41540eac-8dbb-41e3-8aea-9a15f0c8242c)

We can verify the activities carried out through "Activity history" of Auto Scaling group "Dynamic-asg".

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/2f94a04a-b1fd-4b12-8e73-225ca4a97e6a)

This is a use case of CloudWatch Alarm Set up in Auto Scaling Group...!

