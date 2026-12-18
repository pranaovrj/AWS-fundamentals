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

1. **IAM Users**
2. **IAM Groups**
3. **IAM Roles**
