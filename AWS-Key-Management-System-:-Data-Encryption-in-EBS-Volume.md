# AWS Key Management System : 

1. What is AWS KMS
2. How to Create  KMS Key
3. How to enable encryption on a EBS volume using the CMK 
2. Encrypting an additional EBS volume at the time of volume creation

KMS is a key management service of AWS using to store Symmetric data encryption keys. We can use KMS encryption keys for encrypting the data present in the storage services provided by AWS like EBS, EFS, S3, RDS databases etc.

## AWS KMS keys

AWS KMS keys (KMS keys) are the primary resource in AWS KMS. You can use a KMS key to encrypt, decrypt, and re-encrypt data. It can also generate data keys that you can use outside of AWS KMS. Typically, you'll use symmetric encryption KMS keys - [ Symmetric encryption keys are used in symmetric encryption, where the same key is used for encryption and decryption, but you can also create and use asymmetric KMS keys for encryption.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/ff0a44fc-40cc-452f-8a25-c0ebeaf0bb48)

## KMS keys are of 2 types : 

* Customer Managed Keys (CMK) - The KMS keys that you create are customer managed keys. Customer managed keys are KMS keys in your AWS account that you create, own, and manage. You have full control over these KMS keys, including establishing and maintaining their key policies, IAM policies, and grants enabling and disabling them, rotating their cryptographic material adding tags creating aliases that refer to the KMS keys, and scheduling the KMS keys for deletion.

* AWS Managed Keys - Free : AWS managed keys are KMS keys in your account that are created, managed, and used on your behalf by an AWS service integrated with AWS KMS.

To encrypt and decrypt the data in the EBS volume, the KMS will verify below criterias : 

1. CMK must be active (enabled)
2. IAM user must have the user privilege's
 
Now we will see how to generate KMS : 

1 : How to create KMS customer managed keys(CMK) ?

Navigate the KMS console in AWS console >> Click on Customer managed keys >> Create key

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/96d91e8f-47c9-40b2-b085-9bcca2cdf45d)

Key Type : 

*  Symmetric : A single key used for encrypting and decrypting data or generating and verifying HMAC codes

Key usage : 

* Encrypt and decrypt : Use the key only to encrypt and decrypt data.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/d8df63fc-598b-4512-b214-6f0256a7e4ec)

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/1d45a498-3d13-4c4e-a883-b10457df8765)

Key material origin : KMS - recommended : AWS KMS creates and manages the key material for the KMS key.

Regionality : Single-Region key : Never allow this key to be replicated into other Regions

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/ba32aeb9-347a-4604-b16e-b681d262838f)

 Add labels >> Alias : You can change the alias at any time . Alias name : shopping/production ; Provide the Description and Tag and click on "Next"

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/2bcea1b5-1b68-41fa-a9b2-12e9c296f7b6)

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/e7df710e-3142-4dfc-a2bf-b0c244eee5e3)

Key administrators (19) : Choose the IAM users and roles who can administer this key through the KMS API. You may need to add additional permissions for the users or roles to administer this key from this console. 

By setting as an Administrator, they can assign users to access the key. Here we are not selecting any IAM user and roles who can administer the key. Here only the root user can administrator this key. Now Click.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/b2a85987-1ff7-48b6-9f0c-474079919269)

Define key usage permission >> Select the IAM user who can use the key for encrypting the resources

Review the configuration and click Finish:

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/eddb5543-e8d4-49e4-8575-5eaf66e1aeda)

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/ba967bcb-999c-486e-bb39-5f09df8bd1b9)
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/55bb89ff-c17f-4ee7-aabd-9a619854e502)

The newly created key "Shopping-production" has been created.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/f24acf68-e8f1-4c9d-a630-946da5528c86)

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/f590f3a3-db5d-45e6-87de-11d784225474)

### * NOTE : We can not encrypt the data directly using CMK or AWS Key.

# Enabling  encryption on a EBS volume using the CMK

Now we will see, how we can enable encryption on a EBS volume using the CMK .

Enable encryption for a root volume :

### The Encryption can be enabled only at the time of volume creation and EC2 instance creation.

Step 1  : Create an Instance : 
 
Navigate to the EC2 console >> Instances >> Launch instances

Instance name : webserver
AMI : Amazon Linux

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/3e2d5324-c9c3-41ea-8d96-2db79d1ccb8d)

Instance type : t2.micro

Key pair : provide the key pair

Security group : provide the Security group.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/f7ada390-b94a-4536-b2c1-1df0a7ec4987)

Click on Configure storage >> Click Advanced to enable encryption for the root volume

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/621459a7-40b7-4531-8908-f6beba2b63e5)

Click on the Expand arrow near to Volume 1(AMI root) (8 GiB, EBS, General purpose SSD(gp3)). 

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/05577e05-c068-4384-9617-0099a99fc659)

Encrypted Dropdown >> encrypted/not encrypted : Select encrypted

KMS key :  shopping-production from the dropdown.  

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/bc53bf7f-22e1-48a7-914d-645c7b94d13a)

Now click on "Launch instance" and the Instance "webserver" will be created.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/9b2ba016-40d7-481d-b76c-ce4193539667)

## Encryption Operations :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/eb6cddb4-f4da-42ad-9053-2e3caadca45d)

Here we can see the underline operations of root volume encryption :  

When the encryption is enabled, the data inside EBS volume is encrypted. 

STEP 1 : The Node Hypervisor contacts KMS and request for a DATA KEY based on Master key shopping-production .

Data key is a symmetric key used to encrypt the data. Data key is generated based on the Master Key. We can not encrypt the data directly by the keys in KMS.

STEP 2 : KMS generates a DATA KEY based on Master key shopping-production
STEP 2.a : DATA KEY is again encrypted using Master key shopping-production [Encrypted version of DATA KEY] by KMS

STEP 3 : Hypervisor gets  DATA KEY and Encrypted version of DATA KEY

STEP 5 : Data is encrypted using DATA KEY and write into the EBS volume.[root volume encryption]

STEP 4 : EBS volume is labeled with a Metadata [ Encrypted version of DATA KEY]

## Case  1 : Instance is stopped and started : 

 When the Instance is stopped, it will get deleted from the node and the DATA KEY will also get deleted from the node hypervisor. When the Instance is started, a new Virtual machine is created [may be in some other node] and the DATA need to load, for that the same DATA KEY is required. As the key is also deleted, it can not load data directly. Now the hypervisor will contact KMS with the encrypted metadata [placed over the EBS volume] for DATA KEY. The KMS will check 2 criteria here. 

1. Whether the User is having privilege to access the requested Master Key. 
2. Whether the Key is active at present in KMS.
 
## Case  2  : MASTER key is Disabled/Deleted : 

If the MASTER key is Disabled/Deleted, the DATA KEY can not be re-generated from the Encrypted DATA key and hence the Instance can not be started, once it is stopped.

If the IAM user is not having privilege to USE the specified MASTER Key, then that user can not restart the instance, which is using the same Master key for encryption. We need to assign the user privilege for that particular IAM user for getting the access.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/72faf7cb-954d-4f75-aae1-1371da4014bc)

2. Encrypting an additional EBS volume at the time of volume creation

Now we will see how to enable encryption for an additional EBS volume.

Navigate to EC2 console >> Volumes >> Create volume

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/1788aa71-2086-42c4-a644-c61b5df02336)

Create the volume in same Region where the Instance has been created. Under encryption option, Select the KMS key "Shopping-production" from the dropdown menu.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/acc34639-8a47-4d1f-8198-866f400dd07a)

Enter the Name tag and create volume.

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/bc399ecc-48d5-4ec7-bd21-b4bbc89ed833)

Attach the volume to the Instance "Webserver"

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/a7761c55-4b01-42a0-9ee0-6e590fa07d36)

Now the volume is created with an Encryption Key [a new DATA KEY; The root volume is encrypted with a different DATA KEY, However the master key of both  the volumes are same.]. We can apply the encryption on an EBS volume during the volume creation time only.

Case 3 : Changing Paid Customer Managed KMS KEY to FREE KMS keys.

If we want to change the Paid Customer Managed KMS KEY to FREE KMS keys, we can follow below steps to achieve the same : 

Here we the additional volume [Encrypted -  /dev/sdf - vol-06876cd7f161d6cb9- ] is changing to FREE KMS keys

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/1da48bb7-8b66-4f7e-90d5-12df8ce63fe8)

1. Create snapshot of the encrypted volume :

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/c5479a01-aa5c-4ce3-9dfa-fad40316b216)

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/c060c8ed-5317-4245-97e6-3d897d948742)

The "webserver-additional-root-volume-snapshot" has been created .
 
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/809058e3-2fee-41ee-9edc-d723ec25555f)

Now we are creating a Volume from Snapshot. During this time we can change the Encryption key from Paid to Free AWS KEY.
 
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/d5835e45-5493-4a92-868e-1a0418161110)

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/c752297a-963a-4b9e-8d26-469f0e13cdaf)
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/0fae64a1-f991-4305-aa1a-781a41340ae7)
![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/033af2fb-e6c4-40e8-8498-b40f1c6e811d)

4. Managing Encrypted volume to Unencrypted volume

1. We can apply the encryption on an EBS volume during the volume creation time only; it is not possible to disable/remove the encryption further.
2. Once the encryption is enabled, we can not change the Master key.
3. On an Unencrypted volume, we can not apply encryption further.

during the creation of the EBS volume, . Every resource that is created from the encrypted volume like snapshot, volume from the snapshot etc., would be an encrypted one.

For eg, we created docroot-1g EBS volume with encryption. If we create a snapshot of docroot-1g, the snapshot also would be an encrypted one and any volume that is created from the snapshot is an encrypted volume. Encrypted data cannot be decrypted without the encryption keys.

But, it is possible to copy the plain text data from the encrypted volume to unencrypted volume by creating and attaching an unencrypted volume to the instance . Lets how to do this.