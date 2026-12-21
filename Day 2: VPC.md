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

## Amazon VPC Components

A VPC can span multiple **Availability Zones (AZs)** within an AWS Region.

### 1. VPC (Virtual Private Cloud)
- A **logically isolated virtual network** in AWS.
- Created within a specific AWS Region.
- Can span multiple Availability Zones.

### 2. Internet Gateway (IGW)
- Enables communication between resources in a VPC and the **internet**.
- Must be attached to the VPC.

### 3. Subnet
- A subnet is a logical division of a VPC's IP address range.
- A subnet belongs to **only one Availability Zone**.
- **Public Subnet:** Has a route to an Internet Gateway.
- **Private Subnet:** Does not have a direct route to an Internet Gateway. It can use a NAT Gateway for outbound internet access.
- AWS reserves **5 IP addresses** in every subnet (first 4 and last 1).

### 4. Route Table
- Contains rules (routes) that determine where network traffic is directed.
- Each route consists of a **Destination** (IP address range) and a **Target** (gateway or other network component).
- Every subnet is associated with a route table, either explicitly or through the main route table.
- Controls traffic routing within the VPC and to external networks.

### 5. Network Access Control List (NACL)
- Acts as a **firewall at the subnet level**.
- NACLs are **stateless**, meaning inbound and outbound traffic must be allowed separately.
- Has separate inbound and outbound rules.
- Supports both **ALLOW and DENY** rules.
- Rules are evaluated in ascending numerical order (e.g., 10, 20, 30).
