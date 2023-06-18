# Amazon CloudWatch

Amazon CloudWatch is an AWS monitoring and management service which is designed for the purpose of monitoring and maintaining the services and resources which are used in AWS like Load balancers, EC2 Instances etc.

When we start an EC2 instance, the Amazon CloudWatch service connect to the corresponding hypervisor and collect all the parameter details like Disk I/O operations, CPU utilizations. Network utilizations etc. will record. 

Amazon CloudWatch service is working based on PULL model. CloudWatch service is collecting the data from Hypervisor and storing. The average utilization of the past one minute is recorded as the next data point.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/19aaa7f4-daa8-427c-9492-cb366717cec7)

Amazon CloudWatch will not store Memory related details. 

CloudWatch provides up to one-minute visibility of metrics and logs data, 15 months of data retention (metrics), and the ability to perform calculations on metrics. This allows us to perform historical analysis for cost optimization and derive real-time insights into optimizing applications and infrastructure resources.  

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

Now, from AWS console Navigate to Services >> CloudWatch.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/4a83a66a-7fce-4dbe-add7-632841a681cd)

From CloudWatch >> Alarm Section >> Click On in alarm

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/ef965c0c-82a2-464d-a10b-db625b0913ec)

