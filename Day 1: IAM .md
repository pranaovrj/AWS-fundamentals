# AWS Identity and Access Management (IAM)

## What is IAM?
AWS Identity and Access Management (IAM) is a web service that helps securely manage access to AWS resources.
It controls **who can access AWS resources and what actions they are allowed to perform** through authentication and authorization.

## Benefits of AWS IAM

1. **Shared Account Access:** Allows multiple users to securely access a single AWS account without sharing root account credentials.

2. **Granular Permissions:** Provides fine-grained control over which actions users can perform on specific AWS resources.

3. **Multi-Factor Authentication (MFA):** Adds an extra layer of security by requiring additional verification during authentication.

4. **Identity Federation:** Allows users to access AWS using existing corporate credentials or external identity providers.

5. **CloudTrail Integration:** Integrates with AWS CloudTrail to track user activities and API calls for auditing and monitoring.

6. **Security and Compliance:** Helps maintain a secure AWS environment by controlling access and supporting auditing and compliance requirements.
   ## Quick points:
      - Securely manages access to AWS resources.
      - Allows multiple users to access one AWS account.
      - Provides granular permissions using IAM policies.
      - Supports MFA for additional security.
      - Supports identity federation.
      - Integrates with CloudTrail for auditing and tracking user activities.

  ### How IAM Works

**AWS Identity and Access Management (IAM)** works based on the following three parameters:

- **Identification:** Identifies the user, application, or resource requesting access.
- **Authentication:** Verifies the identity of the user or application requesting access to AWS resources.
- **Authorization:** Determines which AWS resources users can access and what actions they are allowed to perform.

## What are IAM Identities?

**IAM identities** are the entities that AWS uses to identify and authenticate users or applications that need access to AWS resources.

There are **3 main types of IAM identities:**

1. **IAM Users**
2. **IAM Groups**
3. **IAM Roles**

### 1. IAM User

- Represents an individual person or application that needs access to AWS resources.
- Each IAM user has unique login credentials (username and password) and can have access keys for programmatic access.
- IAM users belong to an AWS account and are not separate AWS accounts.
- By default, a newly created IAM user has no permissions.
- IAM users are global entities, not restricted to a specific AWS Region.

  ### 2. IAM Groups

- An IAM group is a collection of IAM users used to manage permissions collectively.
- IAM policies can be attached to groups, and all members inherit those permissions.
- A user can belong to multiple groups.
- Groups cannot contain other groups.
- IAM groups do not have security credentials and cannot directly access AWS resources.

### 3. IAM Role

- An IAM role is an identity that provides temporary security credentials to users, applications, or AWS services.
- IAM roles do not have permanent credentials like IAM users.
- IAM users or federated users can assume roles to obtain temporary permissions for specific tasks.
- **AWS Service Role:** Allows an AWS service to access other AWS resources on your behalf.
- **EC2 Instance Role:** Allows applications running on EC2 instances to securely access other AWS services without storing access keys.
- **Service-Linked Role:** A predefined IAM role directly linked to an AWS service, containing the permissions required by that service.
- **Instance Profile:** A container used to pass an IAM role to an EC2 instance.

## IAM Users vs IAM Roles – Best Practices

- **IAM Roles are preferred:** They provide temporary security credentials instead of long-term credentials.
- **AWS Services:** Use IAM roles for EC2, Lambda, ECS and other AWS services.
- **CI/CD Pipelines:** Use IAM roles with OIDC for secure authentication.
- **Cross-Account Access:** Use IAM roles to securely access resources across AWS accounts.
- **Human Access:** Prefer IAM Identity Center or identity federation.
- **IAM Users:** Use only when applications or tools cannot support roles or federation.
- **Security Best Practice:** Follow the Principle of Least Privilege and avoid long-term access keys whenever possible.

  **Why are IAM Roles preferred over IAM Users?**

IAM Roles provide temporary, automatically rotating credentials, whereas IAM Users typically use long-term credentials such as passwords and access keys. Therefore, IAM Roles reduce the risk of credential exposure and improve security.

## IAM Policies

An **IAM Policy** is a JSON document that defines permissions, specifying what actions are allowed or denied on AWS resources.

### Types of IAM Policies

1. **AWS Managed Policies:**
   - Predefined policies created and maintained by AWS.
   - Can be attached to multiple IAM users, groups, and roles.

2. **Customer-Managed Policies:**
   - Custom policies created and managed by AWS customers.
   - Allow administrators to define permissions based on specific requirements.
   - Can be reused across multiple IAM users, groups, and roles.

### Interview Tip

**What is an IAM Policy?**

An IAM Policy is a JSON document that defines what actions an identity can perform on which AWS resources.

## Types of IAM Policies

### 1. Managed Policies

- **AWS Managed Policies:** Predefined policies created and maintained by AWS. They can be attached to multiple users, groups, and roles.
- **Customer-Managed Policies:** Custom policies created and managed by customers to meet specific permission requirements. They are reusable across users, groups, and roles.

### 2. Inline Policies

- Policies directly embedded into a single IAM user, group, or role.
- They have a one-to-one relationship and cannot be reused independently.

### 3. Resource-Based Policies

- Policies attached directly to AWS resources, such as S3 buckets, Lambda functions, and SNS topics.
- Define which principals can access the resource and what actions they can perform.

### 4. Permission Boundaries

- Set the maximum permissions an IAM user or role can receive.
- They do not grant permissions; they only limit the permissions that can be granted.

### 5. Service Control Policies (SCPs)

- Policies used in AWS Organizations to define the maximum available permissions for member accounts.
- Help enforce security and governance across multiple AWS accounts.
- SCPs do not grant permissions; IAM policies must also allow the requested actions.

## Elements of IAM Policies

- **Version:** Specifies the version of the IAM policy language.
- **Statement:** Contains one or more permission statements.
- **Effect:** Specifies whether the permission is `Allow` or `Deny`.
- **Action:** Defines the AWS actions that are allowed or denied.
- **Resource:** Specifies the AWS resources to which the permissions apply.
- **Principal:** Specifies who is allowed or denied access to a resource (mainly used in resource-based policies).
  
## Example : Allow an IAM user or role to read objects from a specific S3 bucket.
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::my-company-bucket/*"
    }
  ]
}

