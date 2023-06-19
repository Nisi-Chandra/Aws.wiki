In this article, we are going to discuss about an Important monitoring service of AWS, that is AWS CloudWatch.

# Introduction : 

## What is Amazon CloudWatch

Amazon CloudWatch is an AWS monitoring and management service which is designed for the purpose of monitoring and maintaining the services and resources which are used in AWS like Load balancers, EC2 Instances etc.

CloudWatch provides up to one-minute visibility of metrics and logs data, 15 months of data retention (metrics), and the ability to perform calculations on metrics. This allows us to perform historical analysis for cost optimization and derive real-time insights into optimizing applications and infrastructure resources.

## CloudWatch Metrics Collection :

When we start an EC2 instance, the Amazon CloudWatch service connect to the corresponding hypervisor and collect all the parameter details like Disk I/O operations, CPU utilizations. Network utilizations etc. will record and hence we can see that Amazon CloudWatch service is working based on PULL model. CloudWatch service is collecting the data from Hypervisor and storing. The average utilization of the past one minute is recorded as the next data point. Amazon CloudWatch by default shows 5 minutes average statistics in Free version. We can see the one minute average statistics in CloudWatch Paid version.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/19aaa7f4-daa8-427c-9492-cb366717cec7)

Suppose we have time and CPU utilization Graph as shown in the pic :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/28876ec1-089e-4005-9560-00495fda27aa)

Here, we have 10 Datapoints.

Threshold value to breach we have set as :  50

Datapoints to alarm : 3 out of 4 : Means, we can set CloudWatch to consider 4 Datapoints at a time and in that, if any 3 Datapoints reaches the threshold value, alarm will trigger. 

In another way, the Datapoints to alarm Define the number of datapoints [ here 3] within the evaluation period [here 4] that must be breaching to cause the alarm to go to In ALARM state.

Consecutive Data points will be considered for evaluation. For better understanding, we can consider this evaluation period as a sliding Window frame [Window 1, Window 2, Window 3 as shown in graph]. 

Window 1 : Datapoint  : 20,40,30,50  : No Alarm will trigger. Since threshold value 50, and is reached only 1 time in a window.

Window 2 : Datapoint  : 40,30,50,60 : No Alarm will trigger. Since threshold value is 50, and is reached only 2 time in a window.

Window 3 : Datapoint  : 30,50,60,55 : Alarm will trigger. Since threshold value 50 is reached 3 times in a window frame.  

Window 4 : Datapoint  : 50,60,55,50 : Alarm will NOT trigger. Once the Alarm is triggered, it will continue in Alarm state, until a state change occur. 

CloudWatch will send the notification, only after breaching the mentioned number of threshold value in a specified timeframe. For example, We can set the alarm to fire, when, from out of 5 datapoints window, 3 reaches the threshold value. There would be a total of 60 Datapoints available.  

Amazon CloudWatch provides a real time monitoring statistics. CloudWatch gives us actionable insights that help to optimize application performance, manage resource utilization, and understand system-wide operational health.

## AWS CloudWatch Architecture : 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/850bc2f5-7f12-4353-900e-241ee44afe21)

# AWS CloudWatch Integration With Auto Scaling Group
 
Configuring CloudWatch monitoring for Auto Scaling instances :

Here We are Configuring the CloudWatch Alarm settings for an Auto Scaling Group.

In order to create Autoscaling group, we can create a Launch Template.

## Step I. Creating Launch Template:

Step 1 : Aws console > Under Instances Section > Launch Templates >> Click on Create "Launch Templates".

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/3812b1ca-1b04-4c15-9575-b061dd08b730)

Step 2 : Provide Launch template name and description :

 Launch template name : Dynamic-LT

 Template version description : Dynamic-LT-version-1

Step 3 : Auto Scaling guidance : Select this if you intend to use this template with EC2 Auto Scaling

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/e21b4a98-4bad-41d1-8efe-971c0e73593b)

Step 4 : Application and OS Images Amazon Machine Image (AMI) : Amazon Linux 2023 : ami-057752b3f1d6c4d6c

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/3b8415e1-1f71-45de-a701-245a7de67262)

Step 5 : Instance type : t2.micro

Step 6 : Key Pair : Your key pair

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/21db1947-b83a-4f2d-a6dd-d332f66851ba)

Step 7 : Network Settings >> Security Group : Your Security Group.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/dd2049ae-db40-4db3-8e5c-357b8d8d2f74)
 
Step 8 : Storage : Default : 8 GB Root volume
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/ebb6931a-2b6a-4b56-a7e1-10b641c88d7d)

Step 9 : Resource tags  
Name : Dynamic-Instance-1

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/bdda64f9-25fc-419d-afaf-66f098d51586)

Step 10 : Under Advanced settings : 

Step 10.a :Detailed CloudWatch monitoring : Enables you to monitor, collect, and analyze metrics about your instances through Amazon CloudWatch. Additional charges apply if enabled. Enable 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/4d3cc2af-ef6f-415f-9e3b-9ec981466d82)

Step 11 : Provide the User data [if any] and Click on Launch Template.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/20232d77-3375-4869-9f8f-67f067d6cab0)

Now the Launch Template has been created successfully.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/6ce9ea9d-c692-4d52-9d9c-2a6c8cb83882)

Click on "View Launch Templates", we can see the created "Launch Template"

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/0a7a9f7d-3aaa-42a9-9260-b441b0decd7a)

## Step II : Create Auto Scaling Group Using Launch Template

Now we are going to create Auto Scaling Group:

Step 1 : From AWS console > Auto Scaling >> Auto Scaling Groups >> Click on  "Create Auto Scaling Group"

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/6e9abc9e-1d63-432f-b54c-6d94104763ad)

Step 2 : Provide the Auto Scaling group name : Dynamic-asg and Load the Launch Template "Dynamic-LT" we have created .

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/29dfe346-b3c2-43c3-af7c-a7cecb291ca0)

Step 3 : Under Network settings >> Select the VPC and Subnets where the Instance to be launched : ap-south-1a and ap-south-1b

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/a61535bf-94c7-4256-9ea0-c69ae9492274)

Step 4 : Instance type requirements : You can keep the same instance attributes or instance type from your launch template, or you can choose to override the launch template by specifying different instance attributes or manually adding instance types.

Here, we are keeping the same as  launch template and click on Next.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/d77d37e2-106a-4bcc-8541-527a75ae465d)

Step 5 : Load Balancing : No Load Balancer.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/e7376dcd-0444-49d3-b10b-5a0971cb5988)

Step 6 : Health Check : 120 Seconds 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/9b2919f0-1208-4699-8a34-e62b86d2721e)

Step 7 : Under Additional settings >> ### Enable group metrics collection within CloudWatch : Enable

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/017b5f5a-a9dc-44a5-8c4d-c0e0c68b217c)

Step 8 :Configure group size and scaling policies :

Desired capacity : Represents the initial capacity of the Auto Scaling group at the time of creation.

Maximum capacity : This is the maximum number of instances that your autoscaling group can have

Minimum capacity : This is the minimum number of instances that your autoscaling group required.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/95e84c49-489b-44b3-b3a9-48f11472d432)

Step 9 : Scaling Policies : None 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/005b2686-6844-44d0-bff5-b964c4fb67b0)

Instance scale-in protection: If protect from scale in is enabled, newly launched instances will be protected from scale in by default.
We have not enabled this feature. Click on Next 
 
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/99fb203b-71c4-4697-9efa-e379f3d7a876)

Step 10 : Add notifications : Send notifications to SNS topics whenever Amazon EC2 Auto Scaling launches or terminates the EC2 instances in your Auto Scaling group Click on Add Notification :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/3e4e8be1-b371-4951-9236-765b5460037c)

Step 10.a : Click on Create a Topic :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/f2695491-4752-4c8c-aa1e-bf0ca1647cc9)

Step 10.b : Provide SNS Topic and Recipient Eaail ID : 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/392c3ebb-b904-4afa-84f3-2923835ca4e1)

Step 10.c : Add tags : Prove a Name Tag as Dynamic Instance and click on Next.
 
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/d8caefc7-bbb5-44a4-96f1-22b16aeec0fd)

Step 10.d : Review and click on "Create Auto Scaling group" Now the Auto Scaling group has been created.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/bc00f32e-b827-412d-859e-f1445610c938)

Step 10.e : Now Under Instances, a new instance "Dynamic-Instance" has been launched as per Autoscaling Group.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/9aa3242c-924a-47ca-aa77-efdf7d72faaf)

## Step III. Configuring Load Increase Alert From CloudWatch.

Now we can configure the Alert from CloudWatch that, if the server load (CPU utilization] is increasing, an automatic Scale Out has to take place. Normally these setups will be done for High end Shopping websites, which is having high traffic.

Step 1 : Now, from AWS console Navigate to Services >> CloudWatch.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/4a83a66a-7fce-4dbe-add7-632841a681cd)

Step 2 : From CloudWatch >> Alarm Section >> Create Alarm

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/b593dd79-2f12-4891-81e8-158136eb0617)

Step 3 : Specify metric and conditions : Click on "Select Metric"
 
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/e646d723-3afc-4978-8ac0-4bc186840f6e)

Step 3.a : Select "EC2"

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/a142b588-1b49-4eb8-9293-2cf44fe5b620)

Step 3.b : Under Ec2 >>  Select By Auto Scaling Group" Metric

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/67983881-fedb-40ca-890a-33ef532738e7)

Here, CloudWatch has collected nearly 51 Metrics related to our Auto Scaling Group Dynamic-asg. 

Step 3.c : We are selecting "CPUUtilization" metrics here. and Click on Select metric.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/a8e78b87-cb7d-4e5b-8812-8812779a0009)

Step 4 : Now we have to set up alert from "Specify metric and conditions" Section.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/c5681574-82f8-49ab-99d0-b421beeb7a5b)

Step 4.a: By Default, the period is 5 Minutes. We have to set it for 1 minute.

Step 4.b : Under Conditions Tab, Threshold type : Static : Use a value as a threshold

Step 4.c : Whenever CPUUtilization is... : Define the alarm condition : We set as Greater/Equal >= threshold

Step 4.d : than… : Define the threshold value [Must be a number] : 50 

Step 5 : Additional configuration : 

Step 5.a : Datapoints to alarm : Define the number of datapoints within the evaluation period that must be breaching to cause the alarm to go to ALARM state : We are setting 3 out of 4

Step 5.b : Missing data treatment : How to treat missing data when evaluating the alarm : Treat Missing Data as Missing and Click on Next

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/4cd99694-835d-4469-b2f2-62aec49d0549)

Step 6 : Under Configure actions, we need to set when the Notification that should trigger by CloudWatch.

Step 6.a : Alarm state trigger : Define the alarm state that will trigger this action : In Alarm : The metric or expression is outside of the defined threshold.

Step 6.b : Send a notification to the following SNS topic : Create a New Topic : The Email that need to trigger.

Step 6.b.a : Create a new topic… : The topic name must be unique. : CloudWatch-Alarm-Load-Spike

Step 6.b.b : Email endpoints that will receive the notification… : Add a comma-separated list of email addresses. Each address will be added as a subscription to the topic above. : Provide the email IDs, where the notification has to receive.

Step 6.b.bc : Click on "Create Topic"

Here Alarm is created by CloudWatch and Notification is generated by SNS.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/2a699261-55f2-447d-a88e-ce06e644dfc2)

Step 6.c : Once we create the Topic, we will get a Subscription Email to the provided email ID. We need to confirm the subscription to receive further SNS Alert Emails.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/88fd2661-52c3-436d-a639-f7c7067a6005)

Step 6.d : Subscription Confirmed.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/3e930208-04e0-4b85-90a7-0f44e80e110b)

Step 6.e : Now proceed to Next :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/6201290e-67c4-406a-897d-1357dfe2495a)

Step 7 : Add name and description : Provide name and description for the CloudWatch Alarm.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/74b93d68-9d2b-44c5-8bb5-597d73e7a0e1)

Step 8 : Next, Preview and create CloudWatch  Alarm by clicking "Create Alarm"

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/a9202813-d32a-4b66-ae46-a4f00b55e0a0)

Step 9 : Now the Alarm has been created and is in "Insufficient Data" Status. That Means, it is collecting the Metrics.

## Step IV : Configuring Load Decrease Alert From CloudWatch

Now we are creating a Load decrease Alarm using the same steps we used before.

Step 1 : From CloudWatch >> Alarm Section >> Create Alarm

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/b593dd79-2f12-4891-81e8-158136eb0617)

Step 2 : Specify metric and conditions : Click on "Select Metric"
 
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/e646d723-3afc-4978-8ac0-4bc186840f6e)

Step 2.a : Select "EC2"

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/a142b588-1b49-4eb8-9293-2cf44fe5b620)

Step 2.b :Under Ec2 >>  Select By Auto Scaling Group" Metric

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/67983881-fedb-40ca-890a-33ef532738e7)

Step 2.c :electing "CPUUtilization" metrics here; and Click on Select metric.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/a8e78b87-cb7d-4e5b-8812-8812779a0009)

Step 3 : Under "Specify metric and conditions",

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/c5681574-82f8-49ab-99d0-b421beeb7a5b)

Step 3.a : By Default , the period is 5 Minutes. We are setting it for one minute.

Step 3.b : Threshold type : Static : Use a value as a threshold

Step 3.c : Whenever CPUUtilization is... : Define the alarm condition : We set as  Lower/Equal<= threshold 

Step 3.d : than… : Define the threshold value [Must be a number] : 30 

Step 4 : Additional configuration : Datapoints to alarm : 3 out of 4

Step 4.a : Missing data treatment : How to treat missing data when evaluating the alarm : Treat Missing Data as Missing. and Click on Next

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/dfef8935-b330-472b-bb93-cc70220bd4ab)

Step 5 : Under Configure actions, we need to set when the Notification that should trigger by SNS.
 
Step 5.a :  Alarm state trigger : Define the alarm state that will trigger this action : In Alarm 

Step 5.b :Send a notification to the following SNS topic : Create a New Topic : The Email that need to trigger.

Step 5.b.a : Create a new topic… : The topic name must be unique. : CloudWatch-Alarm-Load-Decrease

Step 5.b.b : Email endpoints that will receive the notification… : The email ID to receive and click on Create Topic.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/827683e8-6fae-4d8c-989c-1a211a8b1c6f)

Step 5.b.c: Confirm the email Subscription :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/76e2c112-db78-4089-a43d-727086cd9222)
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/36e0e3dc-0b47-4ed0-9269-011153c96d5c)

Step 6 : Add name and description :Provide name and description for the CloudWatch Alarm.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/3d5af740-d17b-4b81-ab02-eabe65cc45fb)

Step 7 : Click on Next >> Preview and create >> CloudWatch Alarm for Load Decrease.

Now both the alarms has been created.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/52411dd4-48c8-4a1e-9a2e-47aa0460e450)

Here, we can see that the "CloudWatch-Alarm-Load-Spike" is in "OK" status. Since the load of autoscaling group is NOT higher than 50 threshold value.

The Alert "CloudWatch-Alarm-Load-Decrease-From CloudWatch" is in "In alarm" status. Since the load of autoscaling group is less higher than 30 threshold value. We can see that a new SNS alert has been came to the notification email ID corresponding to "CloudWatch-Alarm-Load-Decrease-From CloudWatch" "In alarm" status. 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/20451185-431c-45e4-b7b6-db2357b36a93)

## Step V : Creating Dynamic Scaling Policy in Auto Scaling group : Instance-Add-Policy

Now we are editing the Autoscaling group for setting up the scaling feature in "Create dynamic scaling policy".

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/cc579021-3fa4-4074-8961-12bec5ba1389)

Step 1 : Policy type : Simple Scaling

Step 2 : Scaling policy name : Give a name for this policy : Instance-Add-Policy

Step 3 : CloudWatch alarm : CloudWatch Alarm to Trigger this policy or [Choose an alarm that can scale capacity whenever:]  : CloudWatch-Alarm-Load-Spike
 
Step 4 : And then wait : 300 seconds before allowing another scaling activity.

Step 5 : Take the action : Add 1 Instance. [ Make sure the number of Maximum Capacity of the Autoscaling group allow this increase] and click on create. Now a Dynamic scaling policy has been created.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/5ed388a9-68b1-48e1-8e2b-1a57a5934ca6)

Now whenever the CloudWatch Alarm "CloudWatch-Alarm-Load-Spike" becomes in "In Alarm State", this autoscaling policy will trigger an action to add 1 instance to Autoscaling group.

## Step VI : Creating another Dynamic Scaling Policy in Auto Scaling group :  Instance-Remove-Policy
 
Now again we are adding another dynamic scaling policy to Auto Scaling group to trigger an action when the CloudWatch "CloudWatch-Alarm-Load-Decrease" alarm triggers.

Step 1 : Policy type : Simple Scaling

Step 2 : Scaling policy name : Give a name for this policy : Instance-Decrease-Policy

Step 3 : CloudWatch alarm : CloudWatch Alarm to Trigger this policy or [Choose an alarm that can scale capacity whenever:]  : CloudWatch-Alarm-Load-Decrease

Step 4  : And then wait : 300 seconds before allowing another scaling activity 

Step 5 : Take the action : Remove 1 Instance. [ Make sure the number of Minimum Capacity of the Autoscaling group allow this Decrease] and click on create. Now the second Dynamic scaling policy has been created for the Autoscaling Group.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/9043d734-2d0c-4a88-afe2-1a73567d964d)

## Step VII : Case 1 :  Increasing Load of Autoscaling Group Instance

Now we can increase the autoscaling group instance load artificially with stress command and see, how the alerts works.

Step1 :  Increasing the load : Connect with the Ec2 instance in the autoscaling group and run the command :

stress -c 1 --timeout 300

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/63b08f11-72a7-4ae5-8147-a771b3ce41f0)

The CPU Utilization : htop command output :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/442b96d0-8086-4d80-807b-089e6e0e5e2f)

The "CloudWatch-Alarm-Load-Decrease-From CloudWatch" Alert Status : OK :  As the autoscaling group Instance load is Not less than 30. [ Alarm not triggered]

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/86bbff2d-40af-48b9-90ae-4bafa8392016)

After 4 Datapoints checks [4 minutes] , "CloudWatch-Alarm-Load-Spike" Alert Status becomes "In Alert" Status. As the autoscaling group Instance load is MORE THAN 50.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/a1624182-e44e-4016-88b3-ac6bf98dc890)

When the "CloudWatch-Alarm-Load-Spike" Alert Status becomes "In Alert", we can see that the Autoscaling Dynamic Policy " Instance-Add-Policy" is also triggered and a new instance is launched. 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/e05eef8e-0f7f-408e-a19b-a650e074a607)

We will get Email Alert generated by the "CloudWatch-Alarm-Load-Spike" and by the autoscaling group in response to " Instance-Add-Policy".

Alert from CloudWatch-Alarm-Load-Spike: 
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/8d8551c2-4db5-4e40-8d96-62396f8c130f)

Alert by Autoscaling group in response to "Instance-Add-Policy" : 
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/1be047cf-e039-452b-9a81-776429eea456)

## Step VIII : Case 2 : Decreasing Load of Autoscaling Group Instance

Now after stopping the Stress tool, the server CPU usage will become reduced and the "CloudWatch-Alarm-Load-Decrease-From CloudWatch" will get triggered and the Alert Status will become "In Alert".

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/8883d515-a8bd-4ea1-9294-51ad9f4c7bce)

Alert from CloudWatch-Alarm-Load-Decrease-From CloudWatch :
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/7885b779-8940-40f3-81e2-7f2607c42abf)

When the "CloudWatch-Alarm-Load-Decrease-From CloudWatch" Alert Status becomes "In Alert" , we can see that the Autoscaling Dynamic Policy " Instance-Remove-Policy" is also triggered and the instance got removed from autoscaling group.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/41540eac-8dbb-41e3-8aea-9a15f0c8242c)

Alert by Autoscaling group in response to "Instance-Remove-Policy" : 
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/b8ffd5eb-35a4-4ed2-b8e6-f14d7bd5478d)

We can verify the activities carried out through "Activity history" of Auto Scaling group "Dynamic-asg".

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/2f94a04a-b1fd-4b12-8e73-225ca4a97e6a)

 In this article, we have discussed AWS CloudWatch Alert Integration steps With Auto Scaling Group..! 

Hope it helped you..!

Thank you..!