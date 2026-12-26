## Amazon S3 (Simple Storage Service)

- Amazon S3 is a **scalable object storage service** used to store and retrieve data from anywhere over the internet.
- It stores data as **objects inside buckets**.
- Provides virtually unlimited storage capacity with high **durability, availability, and security**.
- Offers multiple **storage classes** to optimize costs based on data access patterns.

## Amazon S3 Characteristics

- **Scalability:** Store virtually unlimited objects in S3.
- **Redundancy:** Data is stored redundantly across multiple devices and facilities.
- **Privacy:** Objects are private by default; public access is blocked by default.
- **Encryption:** Supports encryption in transit (HTTPS) and server-side encryption at rest.
- **Accessibility:** Access data over the internet using HTTP/HTTPS.
- **Unique Bucket Names:** Bucket names must be globally unique across AWS accounts within an AWS partition.

## Amazon S3 Benefits

- **Durability:** Provides 99.999999999% (11 nines) data durability.
- **Low Cost:** Multiple storage classes help optimize costs based on access patterns.
- **Scalability:** Automatically scales to handle growing storage requirements.
- **Availability:** Designed for 99.99% availability for S3 Standard objects.
- **Security:** Provides encryption, IAM policies, bucket policies, and access controls.
- **Flexibility:** Supports backups, archiving, static website hosting, data lakes, and disaster recovery.
- **Easy Data Transfer:** Simplifies uploading, downloading, and managing data.

## Amazon S3 Components

Amazon S3 has two main components:

1. **Bucket** 
2. **Object**

## Amazon S3 Bucket

- A **bucket** is the top-level container used to store objects in Amazon S3.
- It is a **logical container** for storing data.
- Buckets cannot be nested inside other buckets.
- Users can choose an AWS Region when creating a bucket. The bucket's Region cannot be changed later.
- **Bucket names must be globally unique** across AWS accounts within an AWS partition.
- Bucket names must contain **3–63 characters**, use lowercase letters, numbers, hyphens, and periods (subject to naming rules).
- Bucket names can start with a number.
- Access can be controlled using **IAM policies, bucket policies, and access settings**.
- A bucket can be deleted only when it is **empty**.

## Types of Amazon S3 Storage Classes

Amazon S3 provides different storage classes to optimize storage costs based on data access frequency and retrieval requirements.

1. **S3 Standard:** For frequently accessed data.
2. **S3 Intelligent-Tiering:** Automatically moves data between access tiers based on usage.
3. **S3 Standard-IA:** For infrequently accessed data that requires quick retrieval.
4. **S3 One Zone-IA:** For infrequently accessed, non-critical data stored in a single Availability Zone.
5. **S3 Glacier Instant Retrieval:** For rarely accessed data requiring millisecond retrieval.
6. **S3 Glacier Flexible Retrieval:** For archive data with retrieval times ranging from minutes to hours.
7. **S3 Glacier Deep Archive:** For long-term archival data with retrieval times typically within 12–48 hours.

## Amazon S3 Storage Classes

### 1. Amazon S3 Standard
- Default storage class for **frequently accessed data**.
- Provides high availability, durability, and low-latency access.
- Used for websites, cloud applications, mobile apps, and big data analytics.
- Generally has a higher storage cost than infrequent-access and archive classes.

### 2. Amazon S3 Standard-IA (Infrequent Access)
- Designed for **infrequently accessed data** that requires quick retrieval.
- Lower storage cost than S3 Standard but includes retrieval charges.
- Used for backups, long-term storage, and disaster recovery.

### 3. Amazon S3 Intelligent-Tiering
- Automatically moves data between access tiers based on usage patterns.
- Optimizes storage costs without affecting retrieval performance.
- Suitable when data access patterns are unpredictable.
- Automatically moves objects between frequent and infrequent access tiers.

### 4. Amazon S3 One Zone-IA
- Designed for **infrequently accessed, non-critical data**.
- Stores data in a single Availability Zone instead of multiple AZs.
- Offers lower storage costs than Standard-IA.
- Used for secondary backups and easily reproducible data.

### 5. Amazon S3 Glacier
- Designed for **long-term storage and archival** of rarely accessed data.
- Provides low-cost storage with different retrieval options:
  - **Glacier Instant Retrieval:** Millisecond retrieval.
  - **Glacier Flexible Retrieval:** Retrieval from minutes to hours.
- Suitable for archives and backup data.

### 6. Amazon S3 Glacier Deep Archive
- Lowest-cost S3 storage class.
- Designed for long-term archival and rarely accessed data.
- Suitable for regulatory compliance and data retention.
- Has a minimum storage duration of **180 days**.
- Typical retrieval time is within 12–48 hours.

## Amazon S3 Features

### 1. Versioning
- Protects objects from **accidental deletion and overwriting**.
- Enabled at the **bucket level**.
- Maintains multiple versions of an object.
- Each object version has a unique **Version ID**.
- Helps recover previous versions of objects.
- Disabled by default when creating a bucket.
- When versioning is suspended, new objects receive a `null` version ID.

### 2. Object Lifecycle Management
- Automatically manages objects throughout their lifecycle to **reduce storage costs**.
- Uses lifecycle rules to perform actions on objects.
- Can automatically:
  - Transition objects to cheaper storage classes.
  - Expire or delete objects after a specified period.
  - Remove expired object versions.

### 3. Presigned URL
- Provides temporary access to private S3 objects without requiring AWS credentials from the recipient.
- Generated by an authorized AWS user.
- Specifies an expiration time.
- Can be used for temporary object downloads or uploads.
- Access is limited by the permissions of the user who generates the URL.

### 4. Bucket Policy
- A JSON-based resource policy attached to an S3 bucket.
- Controls who can access the bucket and its objects.
- Supports **Allow and Deny** permissions.
- Can grant or restrict access to specific AWS users, accounts, or services.
- Used to manage access at the bucket level.

## Amazon S3 Use Cases

### 1. Static Website Hosting
- Hosts static websites containing HTML, CSS, JavaScript, and images.
- Supports website hosting using an S3 bucket.
- Can be integrated with Amazon CloudFront for content delivery.

### 2. Backup & Recovery
- Stores backups of important files and application data.
- **Versioning** helps recover accidentally deleted or overwritten objects.
- **Cross-Region Replication (CRR)** replicates objects across different AWS Regions.
- Supports disaster recovery.

### 3. Low-Cost Data Archiving
- Stores rarely accessed data at a lower cost using Glacier storage classes.
- Suitable for long-term data retention and compliance requirements.
- Helps reduce storage costs.

### 4. Security & Compliance
- Protects data using encryption and access control.
- Supports IAM policies, bucket policies, and ACLs.
- Provides security and compliance features to meet regulatory requirements.
