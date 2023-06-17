# AWS Key Management System : 

KMS is a key management service of AWS using to store Symmetric data encryption keys. We can use KMS encryption keys for encrypting the data present in the storage services provided by AWS like EBS, EFS, S3, RDS databases etc.

## AWS KMS keys

AWS KMS keys (KMS keys) are the primary resource in AWS KMS. You can use a KMS key to encrypt, decrypt, and re-encrypt data. It can also generate data keys that you can use outside of AWS KMS. Typically, you'll use symmetric encryption KMS keys - [ Symmetric encryption keys are used in symmetric encryption, where the same key is used for encryption and decryption, but you can also create and use asymmetric KMS keys for encryption.

## KMS keys are of 2 types : 

* Customer Managed Keys (CMK) - Generated and Managed by customers. which is a paid service.  CMK can be managed by IAM users with the appropriate policies assigned to the IAM user.

* AWS Managed Keys - free

To encrypt and decrypt the data in the EBS volume, the KMS will verify below criterias : 

1. CMK must be active (enabled)
2. IAM user must have the user privilege's
 
Now we will see how to generate KMS : 

1 : How to create KMS customer managed keys(CMK) ?

Navigate the KMS console in AWS console >> Click on Customer managed keys >> Create key

![image](https://github.com/Nisi-Chandra/Aws/assets/134756912/96d91e8f-47c9-40b2-b085-9bcca2cdf45d)

* Select :
*  Symmetric : A single key used for encrypting and decrypting data or generating and verifying HMAC codes

* Key usage : Encrypt and decrypt : Use the key only to encrypt and decrypt data.

