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
