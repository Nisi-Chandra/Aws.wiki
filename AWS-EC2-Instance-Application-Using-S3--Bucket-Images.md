# Introduction :

In the  Modern world, every hosting platforms demands for high performance with availability, scalability and durability with tightened security and easy  access means. In Aws, We can host a website in AWS EC2 Instance and store the images for the website in Amazon S3 Bucket. 

## AWS EC2 Instance

Amazon Elastic Compute Cloud (Amazon EC2) provides scalable computing capacity in the Amazon Web Services (AWS) Cloud. With an AWS EC2 Instance, we can host a domain with high performance. By using an Amazon EC2, eliminates our need to invest in hardware up front, so that we can develop and deploy applications faster. 

## S3 Bucket

S3 stands for “Simple Storage Service.” As the name suggests, S3 is a service provided by AWS for simplified storage. S3 provides web interfaces to store files. Our data files (image files, video files, text files, etc.) are stored as objects within buckets. Buckets serve as containers for objects.
 
Now In this article, we will see, how can we deploy a website files hosted on EC2 Instance uses Images stored in S3 Bucket.

Steps: 

* Step I : Hosting Website Using EC2
* Step II : URL Examination
* Step III : S3 Bucket creation
* Step 1V : Create An IAM User to access the S3 Bucket
* Step V : Create Access key and Secret Key for the IAM user "awscli1"
* Step VI : AWS Command Line Interface (AWS CLI) Access
* Step VII : Sync Data to S3 Bucket
* Step VIII : Setting UP Redirection rule in Apache configuration file to redirect the Image request.
* Step 1X: Assigning Bucket policy for public visibility of bucket.


## AWS EC2 Instance Application accessing S3 Bucket Images:

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/f57f44fd-9bbc-4dd7-85f8-54a5b32f510b)

We will see the detailed steps here:

# Step I : Hosting Website Using EC2

First of all, we are going to create an EC2 Instance "webserver".

Step 1. Create an EC2 Instance

Step 1.a : IN AWS console, Under Instances >> Create Instances:

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/8d56de8c-ce2d-4ea1-9f9f-217e32ab11ea)

Step 1.b : Creating the Instance named : Webserver 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/cdf35c87-a4bf-4f78-a33a-ba1648431e22)

Step 1.c : Application and OS image : Default Amazon Linux Image 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/7e04ddac-130c-425b-969f-2ebc0e219c44)

Step 1.d : Instance type : t2.micro

Step 1.e : Key Pair : We need to provide the key pair to Amazon EC2 when we create the instance, and then use that key pair to authenticate when you connect to the instance. Create a new key pair or use the existing key pair.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/e3c3bb82-44cc-4d34-8a8c-5658e2c8b94a)

Step 1.f : Storage : Default  8 Gb root volume

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/b84b1403-5930-464c-a7e7-697cfe7b0531)

Step 1.g : Provide a user data script to install httpd service in the instance and enable the httpd service. Then click on Launch Instance.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/1f44f6c9-cc8b-40bc-a2ee-0af9877e3a8c)

Step 1.h : Now the Instance has been launched. We can verify the instance Apache installation using public DNS name. We will get the Default page "It Works". We can also put a sample website contents in /var/www/html folder and access the public DNS name to display the website. 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/774c6cf5-e19d-4169-99d0-478ca9828da8)

Step 1.i : Website files uploaded to /var/www/html folder : 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/2a729e73-3e21-4107-af9b-b297a8420d0b)

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/e474f05d-2e5b-4c2b-bcb8-4f86adc76707)

# Step II : URL Examination

Here we can examine the images in detail and understand the URL structure : 

URL : http://ec2-13-127-68-229.ap-south-1.compute.amazonaws.com/images/breakfast/brett-jordan-8xt8-HIFqc8-unsplash.jpg 

By verifying eh URLS, we can see that the Images are loading from /images/ folder :  /images/breakfast/brett-jordan-8xt8-HIFqc8-unsplash.jpg 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/573379ad-8f2b-4407-8238-578edc460657)

Now we will create an S3 Bucket. 

# Step III :  S3 Bucket creation

A bucket is a container for objects stored in Amazon S3. You can store any number of objects in a bucket and can have up to 100 buckets in your account. 

Step 1.a : Creating a bucket through S3 console >> Create bucket

Here we are creating a bucket named "my-project-bucket".

Bucket name : my-project-bucket
AWS Region : ap-south-1
Object Ownership : Disabled

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/0024295c-1883-4678-8072-d9bd871c7330)

Step 1.b : Block Public Access settings for this bucket : Disable

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/f1e3b9c5-f2e9-4674-a161-706f4bdc6ce5)

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/0ff41b6e-6835-4dcf-8e13-f0d51a4ab774)

Step 1.c  : Provide the Tags:

Name : my-project-bucket

Step 1.d : Click on "Create  Bucket"
 
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/98de0b09-caf3-426b-be13-b6c080dbfb68)
 
Now the bucket "my-project-bucket" has been created.

# Step 1V : Create An IAM User 

Now we need to create an [Identity and Access Management (IAM) IAM User to provide the access the S3 Bucket to access the images.

From EC2 console, we can create an IAM User .The IAM user represents the human user or workload who uses the IAM user to interact with AWS. A user in AWS consists of a name and credentials.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/5c504839-b60f-4c7b-b753-099ed755561e)

Step 1 : Click on Users to create the IAM user :

Step 1.a : Provide the IAM user name "awscli" and proceed to "Next": 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/53067ec2-f337-482b-95b3-a1171511a15c)

Step 1.b : Select Attach policies directly: Attach a managed policy directly to a user. As a best practice, we recommend attaching policies to a group instead. Then, add the user to the appropriate group.

Step 1.c : Now select "AmazonS3FullAccess" permission tot he IAM User "awscli". Then Click on Next.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/9c41bdf8-7ea3-4051-8b43-a8e574c14d0c)

Step 1.d : Review and create the user.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/438074d6-9fbe-40db-8de7-39edeb21d506)

Now the IAM user has been created.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/fcb1ca27-ebb0-4e35-babc-30070824e472)

# Step V : Create Access key and Secret Key for the IAM user "awscli1"

In order to create the Access Key and Secret Key, click on the IAM user "awscli1" in the Users option.

Step 1 : Under Security Credentials >> Access keys >> Click on Create Access keys .

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/e84a6c5d-0233-4f8e-8140-2bffa808998c)

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/35634d6d-16bb-4172-94c0-c

Step 2 : Under Access key best practices & alternatives >> Select "Other"  and click on "Next".

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/d8e160c7-1989-4768-b982-90e8a734eec5)

Step 3 : Description tag value - optional : We can give a tag name for the IAM User access key.

Describe the purpose of this access key and where it will be used. A good description will help you rotate this access key confidently later.

Step 4 :Now the access key and Secret key will be displayed.

Access key best practices : 

Never store your access key in plain text, in a code repository, or in code.
Disable or delete access key when no longer needed.
Enable least-privilege permissions.
Rotate access keys regularly.
 
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/5dee8dea-cec5-4657-8187-617c78d24fad)

Step 5 : Copy the access key and Secret Key safely and click on Done. If you lose or forget your secret access key, you cannot retrieve it. Instead, we need to create a new access key and make the old key inactive. You may download and save the Access and Secret key safely. If you didn't download the key, it will be remind you with below message : 

" You haven't viewed or downloaded your secret key. If you continue, you cannot retrieve it in the future, and you must create a new access key."

Step 6 : Click on continue, if you have already saved the details.

Now the Access key and Secret key has been generated and safely stored.

# Step VI :  AWS Command Line Interface (AWS CLI)  Access 

Next, we need to copy the images under /var/www/html/images/ folder to our S3 bucket "projectimages.nisichandra.in"

(https://s3.console.aws.amazon.com/s3/buckets/projectimages.nisichandra.in?region=ap-south-1)n".

For that we need to Access S3 Bucket through AWS Command Line Interface using the IAM User "Awscli1".
 
## AWS Command Line Interface (AWS CLI)

The AWS Command Line Interface (AWS CLI) is a unified tool to manage your AWS services. With just one tool to download and configure, you can control multiple AWS services from the command line and automate them through scripts.

In AWS Ec2 Instances, AWS CLI should be pre-configured. We can use "aws configure" command to configure the user "Awscli1" using Access key and Secret Key.

Command :aws configure
AWS Access Key ID [None]: XXXXXXXXXXXXX
AWS Secret Access Key [None]: XXXXXXXXXXXXXXXXXXXXXX
Default region name [None]: ap-south-1
Default output format [None]: json

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/cdfab502-8c1b-4e9c-9a06-806cde073b63)

We can view the Default IAM user details  under .aws/config and .aws/credentials files.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/ddb5a6eb-e9b7-45fb-9866-5e511b8c467a)

Now  we can see how we can copy the contents from to /var/www/html/images/  to our S3 bucket "projectimages.nisichandra.in".

Command  :  aws s3 ls 

The aws s3 ls command displays all the Buckets available in the account.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/a5d049d5-8d4e-45a4-ba8e-bb29cb93c879)

Command  : aws s3 ls s3://projectimages.nisichandra.in : Will list the files in s3://projectimages.nisichandra.in

Presently there is no content in s3://projectimages.nisichandra.in bucket.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/ccecd5b7-ba6c-4dfc-b641-d826472606e9)

The files under /var/www/html/images are listed below : 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/20cbe74d-d52e-46c9-93ea-065aeed1619f)

# Step VII :  Sync Data to S3 Bucket.

Now we can sync the data from /var/www/html/images to s3://projectimages.nisichandra.in bucket

Command : aws s3 sync /var/www/html/images/  s3://projectimages.nisichandra.in

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/eec9d1a1-ba8f-4a82-aea0-569692949bab)

Now the images are synced to  s3://projectimages.nisichandra.in bucket
 
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/0cbb543b-2e51-42d0-834d-65209f2a3f18)

# Step VIII : Setting UP Redirection rule in Apache configuration file to redirect the Image request.

Next, we have to set the redirection rule in Apache configuration file to redirect the request.

Original Request URL : http://ec2-13-127-68-229.ap-south-1.compute.amazonaws.com/images/breakfast/brett-jordan-8xt8-HIFqc8-unsplash.jpg

By analyzing the original URL, we can write a rewrite rule to rewrite the URL requests for images example : http://ec2-13-127-68-229.ap-south-1.compute.amazonaws.com/images/breakfast/brett-jordan-8xt8-HIFqc8-unsplash.jpg to S3 bucket URL : 

Rewrite rule :

RewriteEngine On
RewriteRule ^/images/(.*)$  https://s3.ap-south-1.amazonaws.com/projectimages.nisichandra.in/$1 [L]
 

Now the URL http://ec2-13-127-68-229.ap-south-1.compute.amazonaws.com/ will load, but the images are not displayed. Here the images are not displayed as the bucket is not set with publicly accessible policies.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/572eb9ea-fdba-4cbd-b77f-a4b8f210e671)

In order to provide the public access to the Bucket, we need to assign Bucket Policy to the Bucket "projectimages.nisichandra.in"

# Step 1X: Assigning Bucket policy for public visibility of bucket.

Now we will see the Bucket policy for making "projectimages.nisichandra.in" publicly accessible.

Step 1 : In order to assign Bucket policy, Click on the Bucket name "projectimages.nisichandra.in" 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/b61c6c0e-0b6c-4836-b642-cf6d6d777be1)

Step 2 : Now click on Permission Tab and Click on "Bucket policy" and Edit Option.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/522bc70a-e38a-45c9-97b3-6251696a42c2)

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/36f24a86-4f95-43c8-823a-533a933130be)

Bucket Policy:

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/c934b358-3bd3-4df9-a46d-130daf27c6f4)

Step 3 :Apply the Public Bucket access rule to the bucket "projectimages.nisichandra.in" 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/f0b36ff7-6e39-4ba7-839f-82df1ea3c322)

Now the images are started displaying and while we analyze the Image URL, we can see that the images are loading from S3 bucket "projectimages.nisichandra.in".

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/ccc20edf-e84e-4e1f-a6e2-b7e17e180c8b)

Image URL : https://s3.ap-south-1.amazonaws.com/projectimages.nisichandra.in/dinner/keriliwi-c3mFafsFz2w-unsplash.jpg

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/32130a79-e63e-4125-bacf-af52e81866ad)

With this design, we see that the application requests are handled by the EC2 instances and image requests are handled by S3 buckets which improve the   overall speed and performance of the application .

Thank you..!
Hope this helps you..!

