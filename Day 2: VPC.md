## Amazon VPC (Virtual Private Cloud)

**Definition:**

Amazon VPC is a service that allows you to create and manage an isolated virtual network within AWS to launch and manage AWS resources securely.

**Key Points:**
- Provides a logically isolated virtual network in AWS.
- Allows you to define IP address ranges, subnets, route tables, and network gateways.
- Supports deploying resources such as EC2 and RDS.
- Provides control over network traffic and security.

**Example:**

Create a VPC with public and private subnets to host an EC2 web server and an RDS database securely.

### Why Use Amazon VPC?

- **Quick Deployment:** Create a virtual network environment within minutes.
- **Cost-Effective:** Avoid the expense of maintaining physical data center infrastructure.
- **Pay-as-you-go:** Pay only for the AWS resources you use.
- **Secure and Scalable:** Provides a secure, scalable, and reliable network environment.
- **Multiple VPCs:** Create separate VPCs for testing, production, and different customer environments.

  ### IP Addressing in Amazon VPC

- **CIDR Block:** Specify an IPv4 address range when creating a VPC (e.g., `10.0.0.0/16`).
- **IP Range:** VPC IPv4 CIDR block size can range from `/16` (65,536 addresses) to `/28` (16 addresses).
- **Private IP Addresses:** Use private IP ranges defined in **RFC 1918**.
- **No Overlapping IPs:** VPC CIDR blocks should not overlap with connected networks to avoid IP conflicts.
