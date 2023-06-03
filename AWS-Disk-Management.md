Amazon Web Services (AWS) offers various storage options, including supported disk storage solutions. Here are some of the supported disk storage options provided by AWS:

Amazon Elastic Block Store (EBS): EBS is a scalable block storage service that provides persistent storage volumes for EC2 instances. It offers different volume types, including General Purpose SSD (gp2), Provisioned IOPS SSD (io1), and Throughput Optimized HDD (st1), among others.

Amazon FSx for Windows File Server: FSx is a fully managed Windows file system that is accessible over the Server Message Block (SMB) protocol. It provides shared file storage for Windows-based applications and supports features like Active Directory integration, data deduplication, and user quotas.

Amazon FSx for Lustre: FSx for Lustre is a high-performance file system optimized for compute-intensive workloads. It is ideal for scenarios that require fast access to shared data, such as HPC (High-Performance Computing), video processing, and machine learning applications.

AWS Storage Gateway: Storage Gateway is a hybrid storage service that enables on-premises applications to seamlessly integrate with AWS storage. It provides a virtual appliance that you can deploy on-premises, and it supports various storage protocols, including iSCSI (Internet Small Computer System Interface) for block storage, NFS (Network File System) for file storage, and SMB for file storage.

Amazon Elastic File System (EFS): EFS is a fully managed, scalable file storage service for EC2 instances. It provides a simple interface to create and configure file systems, and it supports the NFSv4 protocol. EFS can be shared across multiple EC2 instances, allowing concurrent access to files.

These are some of the supported disk storage options available in AWS. Each option has its own features and use cases, so you can choose the one that best fits your requirements.