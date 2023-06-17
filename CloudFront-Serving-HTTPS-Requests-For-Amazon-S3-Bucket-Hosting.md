In this tutorial I’ll show you how to host a static website with HTTPS on AWS with a custom domain. All this is possible using AWS free tier..!!

We’ll be using a combination of the following AWS services:

* S3
* ACM : Amazon Certificate manager 
* CloudFront
* Route53

Let’s get into it!

## S3

S3 (Simple storage service) is an Object storage service of AWS in which files of any type like video, image, audio, pdfs, docs can be stored but those files cannot edited or modified. Using S3 bucket website hosting feature, we can make a website live by uploading static assets(html, css, js files) of a website to a S3 bucket. However, S3 does not support SSL installation or importing of existing SSL via ACM (AWS Certificate Manager).

## ACM : Amazon Certificate manager 

AWS Certificate Manager (ACM) is a service that lets you easily provision, manage, and deploy public and private Secure Sockets Layer/Transport Layer Security (SSL/TLS) certificates for use with AWS services and your internal connected resources. ACM removes the time-consuming manual process of purchasing, uploading, and renewing SSL/TLS certificates. With AWS Certificate Manager, you can quickly request a certificate, deploy it on AWS resources such as Elastic Load Balancers, Amazon CloudFront distributions, and APIs on API Gateway, and let ACM handle certificate renewals. It also enables you to create private certificates for your internal resources and manage the certificate lifecycle centrally. Public and private SSL/TLS certificates provisioned through ACM and used exclusively with ACM-integrated services, such as Elastic Load Balancing, Amazon CloudFront, and Amazon API Gateway, are free.   

## CloudFront :

CloudFront is a Content Delivery Network service of AWS. It retrieves data from Amazon S3 bucket and distributes it to multiple datacenter locations. It delivers the data through a network of data centers called edge locations. The nearest edge location is routed when the user requests for data, resulting in lowest latency, low network traffic, fast access to data, etc

## Route53

Amazon Route 53 is a highly available and scalable [Domain Name System (DNS) web service. Route 53 connects user requests to internet applications running on AWS or on-premises and performs global server load balancing by routing each request to the AWS region closest to the requester's location.

Let's see how we can implement and achieve HTTPS Static website Hosting here with a sample domain of "static.nisichandra.in"

Steps :

Step 1 : Create a S3 bucket website hosting
Step 2 : Making the website public
Step 3 : Enabling website hosting on the bucket
Step 4 : Route53 pointing of "static.nisichandra.in" to S3 website hosting endpoint
Step 5 : Requesting certificate via ACM
Step 6 : Load the SSL certificate on to the website using CloudFront distribution
Step 7 : Route53 pointing to CloudFront distribution

We will look into the steps in detail : 

# Step 1 : Create a S3 bucket website hosting :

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

List of S3 buckets created:

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/a03def19-c398-43ca-b10c-1dc10f0e79d1)

Click on the bucket static.nisichanrda.in to upload files using Upload option.

You may upload the file using any paid version of FileZilla or simply drag and drop the files from your local machine to the S3 console.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/1e0a9689-ade3-43bd-a7b7-485c3edec7fb)

Files uploaded using drag and drop :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/29b4c356-9402-4a44-8f13-b1a49a79bc4a)

Destination
 : s3://static.nisichandra.in

Expand Properties >> Choose the storage class under which the bucket and its objects to be stored and you will be billed depending on the storage class

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/e32a1094-ddb0-461b-809a-1826e2c9280a)

Now click on "Upload"

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/78c936c2-41f4-4b81-a9eb-4182687f4646)

We can see that the files are being uploaded.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/fad47bc4-810e-409a-9548-f9cde8600154)

Once it is completed, the upload status will show as "Upload succeeded"

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/6c975f62-a681-4bf8-ab2b-fcae65b53c48)

# Step 2 : Making the website public.

 We have disabled "Block all public access" during the bucket creation time. We need to give all the public users privilege to access the files. This privilege will be given via a bucket policy.

Amazon S3 >> Buckets >> static.nisichandra.in >> Edit bucket policy and save.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/11a89d0e-0e5b-4c2e-961b-afe8ce111428)

Step 3 : Enabling website hosting on the bucket.

Click on the bucket >> Properties Tab  

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/c42553e6-97be-4871-9fe5-fd10a10d886a)

Click on the bucket >> Properties Tab >> Static website hosting (Edit)

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/5a3ed0ca-e276-4c57-98ea-1a1535ba737e)

Static website hosting : Enable

Hosting type : Host a static website

Index document : index.html

Click on Save changes : 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/3187a763-7dce-4da6-8536-acf5b7d9b8ce)

Once hosting is enabled, we can see the bucket website endpoint.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/539c5a18-1006-4a03-abd8-ac7edfb075f3)

By accessing the S3 bucket endpoint oi our browser, we can confirm that the website hosting is working fine. 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/65e6c905-a314-48ab-9e92-0d210d3d1690)

Step 4 : Pointing "static.nisichandra.in" to S3 website hosting endpoint using Route53.

Navigate to the Route 53 console in AWS.

Click on Hosted zone nisichandra.in.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/5f800cbd-6d64-444e-a298-6127c9d3455d)

Click on Create Record.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/052af7c9-40f1-4cab-9466-c1652e635a52)

Record name : static

Alias : Enable 

Route traffic to : Alias to S3 website endpoint

Choose Region : ap-south-1 (Region of the S3 bucket)

S3 endpoint : Click on S3 bucket website endpoint http://static.nisichandra.in.s3-website.ap-south-1.amazonaws.com

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/5aba77fc-c0b7-4062-8d79-7035658248e0)

Now the website static.nisochandra.in is working with http and not with https.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/64f60f13-5444-45d0-b0d0-7971ba6d1611)

In order to make the website work with https, we will need to import SSL certificate on to the bucket,  which is not possible by default in Amazon S3 bucket website hosting. Hence, we will choose an indirect method to make the website work with HTTPS.

Step 5 : Requesting certificate via ACM

Navigate to us-east N.Virginia region in the AWS management console by clicking on the region name at the top right corner of the console.

Note : CloudFront distribution will work only with the SSL provided by N.Virginia region. Requesting the certificate from any other region won't make the certificate available for importing in the CloudFront distribution.

Navigate to AWS Certificate Manager in the AWS management console.

Click on Request to request for a SSL certificate.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/eaba7c4f-4146-4e22-959a-89252bdfcc20)

Certificate type : Request a public certificate >> Next

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/f4a37754-cefa-42a7-9c59-bddcc8313ab6)

Fully qualified domain name : static.nisichandra.in.

Validation method : DNS validation.

Click Request.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/261d0c00-2943-4f55-8947-aae3a04c6caf)

A certificate request is created with pending status - Click on View certificate.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/5d34a68c-b6ee-4725-84e4-675d23758a06)

After clicking on "View certificate", we can see the Certificate Request status as Pending validation. The certificate would be provided only after the DNS validation succeeded.

Click on create records in Route 53.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/41ea7144-288a-4ed4-b5cd-d388c798b9eb)

Click on create records.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/0720d747-3e45-4eb0-8469-88496edd86d7)

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/1e3610a9-6627-41d1-8fd6-7b17dc723587)

Refresh the certificate page to see the status of the certificate as Issued. The certificate is now ready to use.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/e729b28e-912e-4618-9df0-0ffdfb007379)

Step 6 : Load the SSL certificate on to the website using CloudFront distribution

Navigate to CloudFront in the AWS management console and click on "Create Distribution" 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/6ecde943-aa96-4cb6-b33d-80ab028912c7)

Origin domain : Place the cursor on the box Choose origin domain >> You will get the list of S3 buckets >> Choose static.nisichandra.in bucket

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/5361e819-ba7c-4885-a98d-8ef4d21fe8a5)

Provide the Name for this Origin:

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/1f1c7d34-d01a-46d9-b7de-da57b49b5eec)

Default cache behavior : 

Select the View protocol policy as Redirect HTTP to HTTPS.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/6e4e657b-a766-4f41-8a06-1ae45fc7e875)

Set as default :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/b2236246-98cd-4a1f-be9e-3777c69aec81)

Web Application Firewall : Do Not Enable Security Protections

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/e1d1c56c-62ed-4dc3-9d5e-87d34a3e9dc1)

Alternate domain name : static.nisichandra.in

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/32fc7fc9-2fa7-4693-9c37-90403dac0b22)

Custom SSL certificate : Import the certificate that we issued using AWS ACM

Choose ACM certificates >>  static.nisichandra.in and then Click on "Create distribution"

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/4c1bff9d-adc1-4135-8dfd-0e0529e0f764)

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/cac0fbdf-daab-46cb-90b8-7e694ffe4a1b)

The deployment of the CloudFront distribution would take few minutes.

The "last modified filed" will be in "deploying" Status Initially : 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/161e54a8-30d2-4bb3-b474-344571e3f6dc)

Now the "last modified filed" started showing the data properly : 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/28fbf645-63fe-47ed-bfe4-11cfcb853fb3)

Step 7 : Route53 pointing to CloudFront distribution

Now we are pointing the website to CloudFront distribution via Route53.

We have created an alias setup to point to the S3 bucket website endpoint before. Now wWe will remove that record and point the domain to CloudFront distribution.

Navigate to the Route 53 console in AWS

Click on Hosted zone "nisichandra.in"

Delete the existing A record which pointed to S3 bucket endpoint

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/a025cde7-7c4b-4de3-b974-3399512aa526)

Click on Create Record option in "nisichandra.in" zone to point to CloudFront distribution via alias setup.

Record name : static

Enable Alias

Route traffic to : Alias to CloudFront distribution

Choose distribution : static.nisichandra.in

Click create records :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/4bcf0bba-a901-4ffb-9240-7bf4c3c98d91)

You can see that the website with https://static.nisichandra.in/ is now loading with https

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/b65a1a10-fd48-4ddd-813d-55a18870e4cb)

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/483c40be-f2be-4d3b-861a-b61a1c2f22b6)

Thank you..!
Hope this article helped you..!
