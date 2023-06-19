# AWS Auto Scaling

AWS Auto Scaling is a AWS helps to create Instances automatically. It monitors our applications and automatically crates instances if any of the application instance failure.
 
Launch Configuration/Launch Template : A file which contains the settings to create the Instances. 

A launch template is similar to a [launch configuration](https://docs.aws.amazon.com/autoscaling/ec2/userguide/launch-configurations.html), in that it specifies instance configuration information. It includes the ID of the Amazon Machine Image (AMI), the instance type, a key pair, security groups, and other parameters used to launch EC2 instances. However, defining a launch template instead of a launch configuration allows you to have multiple versions of a launch template. Launch Configuration/Launch Template is immutable. We can create new Launch Configuration/Launch Template to new versions.

Autoscaling Group : The collection of instances created using Launch Configuration/Launch Template. We need to provide the "Launch Configuration/Launch Template" we have created to create the instances by Auto Scaling group.  

An Auto Scaling group also lets you use Amazon EC2 Auto Scaling features such as health check replacements and scaling policies. Both maintaining the number of instances in an Auto Scaling group and automatic scaling are the core functionality of the Amazon EC2 Auto Scaling service.

We can not predict in which subnet the instances will launch exactly. Autoscaling group will terminate the stopped instance and create a new instance. So we should not keep the data inside the Instance.

capacity to maintain steady, predictable performance at the lowest possible cost. Using AWS Auto Scaling, it’s easy to setup application scaling for multiple resources across multiple services in minutes. 