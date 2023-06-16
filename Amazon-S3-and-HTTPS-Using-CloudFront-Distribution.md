In this tutorial I’ll show you how to host a static website with HTTPS on AWS with a custom domain. All this is possible using AWS free tier..!!

We’ll be using a combination of the following AWS services:

* S3
* Certificate manager
* CloudFront
* Route53

Let’s get into it!

## CloudFront :

CloudFront is a Content Delivery Network service of AWS. It retrieves data from Amazon S3 bucket and distributes it to multiple datacenter locations. It delivers the data through a network of data centers called edge locations. The nearest edge location is routed when the user requests for data, resulting in lowest latency, low network traffic, fast access to data, etc

## S3

S3 (Simple storage service) is an Object storage service of AWS in which files of any type like video, image, audio, pdfs, docs can be stored but those files cannot edited or modified. Using S3 bucket website hosting feature, we can make a website live by uploading static assets(html, css, js files) of a website to a S3 bucket. However, S3 does not support SSL installation or importing of existing SSL via ACM (AWS Certificate Manager).

Let's see how we can implement and achieve HTTPS Static website Hosting here with a sample domain of "static.nisichandra.in"

Step 1 : Create a S3 bucket website hosting
Step 2 : Making the website public
Step 4 : Enabling website hosting on the bucket
Step 5 : Route53 pointing of "static.nisichandra.in" to S3 website hosting endpoint
Step 6 : Requesting certificate via ACM
Step 7 : Load the SSL certificate on to the website using CloudFront distribution
Step 8 : Route53 pointing to CloudFront distribution


We will look into this in detail : 

Step 1 : Create a S3 bucket website hosting :

Creating a bucket through S3 console >> Create bucket

Bucket name : static.nisichandra.in

## Note : Here the bucket name should be same as the website name.

AWS Region : ap-south-1

Set ACL : disabled

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/e42026fa-fc7d-4b89-bb79-2192ea2cfb14)

Disable :  Block all public access and provide confirmation :  I acknowledge that the current settings might result in this bucket and the objects within becoming public:

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/0048f401-8435-4244-adaa-470ee07e3ca9)

Bucket version - Disable

Tags - Key : Name, Value : static.nisichandra.in

Encryption key type - default (Amazon S3 managed keys)

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/8ff350a3-016d-4c13-a43b-983b22b12dbf)

Click on "Create bucket" :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/7f1cf0c3-7cb3-4dfd-8730-b818db4e3a09)

Step 2 : Making the website public
Step 4 : Enabling website hosting on the bucket
Step 5 : Route53 pointing of "static.nisichandra.in" to S3 website hosting endpoint
Step 6 : Requesting certificate via ACM
Step 7 : Load the SSL certificate on to the website using CloudFront distribution
Step 8 : Route53 pointing to CloudFront distribution