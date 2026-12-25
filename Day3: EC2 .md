# Amazon EC2 (Elastic Compute Cloud)
Amazon EC2 (Elastic Compute Cloud) is an AWS service that provides scalable, on-demand virtual servers in the cloud. It allows users to run applications, adjust computing resources based on demand, and pay only for the resources they use.

# Key Features of Amazon EC2

1. **Scalability:** Easily increase or decrease computing resources based on demand.

2. **Flexible Instance Types:** Choose different CPU, memory, storage, and networking configurations.

3. **Pay-as-you-go Pricing:** Pay for the computing resources you use.

4. **Security:** Secure instances using Security Groups, IAM roles, and VPC.

5. **Auto Scaling:** Automatically add or remove instances based on demand.

6. **Load Balancing:** Distribute incoming traffic across multiple instances using Elastic Load Balancing (ELB).

7. **Storage Options:** Supports EBS volumes for persistent storage and instance store for temporary storage.

8. **Operating System Support:** Run Linux, Windows, and other supported operating systems.

9. **High Availability:** Deploy instances across multiple Availability Zones for improved reliability.

10. **Monitoring:** Monitor instance performance using Amazon CloudWatch.


# AWS EC2 Pricing

Amazon EC2 provides different pricing options based on workload requirements, flexibility, and duration.

## 1. On-Demand Instances

- Pay for compute capacity based on usage.
- No long-term commitment or upfront payment.
- Suitable for unpredictable workloads, testing, and short-term applications.
- Generally more expensive than other purchasing options.

## 2. Spot Instances

- Use unused EC2 capacity at significantly reduced prices.
- Spot prices are determined by AWS based on supply and demand.
- AWS can interrupt Spot Instances when capacity is required.
- Suitable for fault-tolerant workloads such as batch processing and CI/CD jobs.

## 3. Reserved Instances (RI)

- Provides discounted pricing in exchange for a long-term commitment.
- Available for **1-year or 3-year terms**.
- Three payment options:
  1. No Upfront
  2. Partial Upfront
  3. All Upfront
- Suitable for applications with predictable and consistent workloads.

**Note:** Reserved Instances provide a billing discount. They do not automatically launch or reserve a running EC2 instance.

## 4. Savings Plans

- Provides discounted compute pricing in exchange for a commitment to a consistent hourly spend.
- Available for 1-year or 3-year terms.
- More flexible than Reserved Instances in certain usage scenarios.

# Dedicated Instances in AWS EC2

- Dedicated Instances run on hardware dedicated to a single AWS customer.
- Provide hardware-level isolation from instances belonging to other AWS customers.
- Suitable for workloads requiring strict isolation due to corporate policies or regulatory requirements.
- AWS manages the underlying hardware.

## Key Points

- **Hardware:** Single-tenant hardware.
- **Isolation:** Isolated from other AWS customers at the hardware level.
- **Use Case:** Compliance, security, and regulatory requirements.
- **Pricing:** Additional charges apply compared to shared tenancy.

## EC2 Pricing Comparison

| Pricing Model | Commitment | Main Advantage |
|---|---|---|
| On-Demand | No commitment | Pay as you go |
| Spot | No commitment | Lowest-cost spare capacity |
| Reserved Instances | 1 or 3 years | Discounted pricing |
| Savings Plans | 1 or 3 years | Flexible compute discounts |

# Important EC2 Components

## 1. Amazon Machine Image (AMI)

- AMI is a template used to launch EC2 instances.
- Contains an operating system, software, and required configurations.
- AWS provides AMIs, and users can also create custom AMIs.
- Helps create multiple EC2 instances with the same configuration.

**Example:** Ubuntu AMI, Amazon Linux AMI, Windows Server AMI.

## 2. Elastic Block Store (EBS)

- EBS provides persistent, block-level storage for EC2 instances.
- Acts as a virtual hard disk for storing data.
- Data persists independently of the EC2 instance lifecycle.
- EBS volumes can be detached and attached to other compatible EC2 instances.
- Commonly used for operating systems, applications, and databases.

**Example:** Root volume, application data volume.

## 3. Security Groups

- Security Groups act as virtual firewalls for EC2 instances.
- Control inbound and outbound network traffic.
- Rules specify protocols, ports, and allowed source/destination IP addresses or security groups.
- Security Groups are **stateful**.
- Support allow rules only; there are no explicit deny rules.

**Common Ports:**
- SSH: 22
- HTTP: 80
- HTTPS: 443
- RDP: 3389

## 4. Key Pairs

- Key Pairs are used to securely authenticate connections to EC2 instances.
- Consist of a public key and a private key.
- AWS stores the public key on the instance.
- The user securely stores the private key (`.pem`).
- The private key is commonly used to connect to Linux instances through SSH.
- Never share your private key.




# Instance Types
Instance types are the hardware profiles of your virtual server. AWS offers different instance types optimized for specific workloads, grouped into families:

1. **T Family (e.g., t2.micro, t3.large):** Burstable general-purpose instances suitable for small websites, development environments, and small databases.

2. **M Family (e.g., m5.xlarge):** General-purpose instances offering a balanced combination of CPU, memory, and networking. Ideal for enterprise applications.

3. **C Family (e.g., c5.large):** Compute-optimized instances designed for CPU-intensive workloads such as batch processing, analytics, and scientific modeling.

4. **R Family (e.g., r5.large):** Memory-optimized instances suitable for memory-intensive applications such as large databases and in-memory caching.

5. **G Family (e.g., g4dn.xlarge):** GPU-based instances designed for machine learning, graphics processing, and video rendering.

### EC2 Instance Types Summary

| Family | Purpose | Example Use Case |
|--------|---------|------------------|
| T | General Purpose (Burstable) | Small websites, development |
| M | Balanced Compute & Memory | Enterprise applications |
| C | Compute Optimized | Batch processing, analytics |
| R | Memory Optimized | Databases, caching |
| G | GPU Optimized | AI/ML, graphics rendering |
