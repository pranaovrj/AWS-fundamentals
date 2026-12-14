
# Cloud Computing

## What is Cloud Computing?

Cloud computing delivers on-demand computing resources over the internet on a **pay-as-you-go model**. Instead of buying physical servers, you rent computing resources from a cloud provider.

## Why Cloud?

### 1. No Hardware Management
Eliminate the need to maintain physical servers and hardware.

### 2. Fast Provisioning
Deploy computing resources in minutes instead of weeks.

### 3. Global Availability
Reach users from anywhere in the world using globally distributed infrastructure.

### 4. Cost Flexibility
Scale resources according to demand and align costs with usage.

---

## Cloud Service Models: IaaS, PaaS and SaaS

Cloud computing services are generally classified into three main service models:

1. **IaaS** - Infrastructure as a Service
2. **PaaS** - Platform as a Service
3. **SaaS** - Software as a Service

Each model provides a different level of control and management to the user.

### 1. IaaS (Infrastructure as a Service)

**Definition:**

IaaS is a cloud computing service model that provides virtualized computing resources such as servers, storage, networking and virtual machines over the internet.

The cloud provider manages the physical infrastructure, while the user manages the operating system, applications and data.

**Examples:**
- AWS EC2
- Azure Virtual Machines
- Google Compute Engine

**Example in real life:**

Instead of purchasing a physical server, you rent a virtual machine from AWS EC2 and install Linux, Docker, Jenkins or any other software yourself.

### 2. PaaS (Platform as a Service)

**Definition:**

PaaS is a cloud computing service model that provides a ready-to-use platform for developing, testing, deploying and managing applications without worrying about managing the underlying infrastructure.

The cloud provider manages the servers, operating system, runtime and infrastructure, while the user focuses on application development and data.

**Examples:**
- AWS Elastic Beanstalk
- Google App Engine
- Azure App Service
- Heroku

**Example in real life:**

You develop a Python application and deploy it using AWS Elastic Beanstalk. AWS manages the servers, operating system and runtime environment, allowing you to focus on your application.

### 3. SaaS (Software as a Service)

**Definition:**

SaaS is a cloud computing service model that provides ready-to-use software applications over the internet, usually through a web browser or mobile application.

The cloud provider manages the entire infrastructure, platform and application. Users simply access and use the software.

**Examples:**
- Gmail
- Microsoft 365
- Salesforce
- Dropbox

**Example in real life:**

You use Gmail to send and receive emails through your browser without installing or managing email servers, operating systems or the application infrastructure.

---

## What is a Region?

A **Region** is a geographical location where a cloud provider has established its cloud infrastructure. A region contains multiple Availability Zones.

Regions are chosen based on factors such as:
- Low latency for users in nearby locations.
- Legal and regulatory compliance.
- Data residency requirements.

## What is an Availability Zone?

An **Availability Zone (AZ)** is an isolated location within a cloud region. It consists of one or more data centers with independent power, networking and connectivity infrastructure.

Using multiple Availability Zones helps prevent a single point of failure and improves application availability.

**Remember:**

`Region → Multiple Availability Zones → High Reliability`

## What is Elasticity?

**Elasticity** is the ability to automatically increase or decrease computing resources based on changes in demand.

- **More users:** Add computing resources automatically to handle increased traffic.
- **Fewer users:** Remove unnecessary resources automatically to reduce costs.

**Example:**

During a major sale event on Amazon, millions of users may visit the website. Cloud resources can scale up to handle the increased traffic and scale down when demand decreases.

## Load Balancer Concept

A **Load Balancer** distributes incoming network traffic across multiple servers.

It helps:
- Prevent a single server from becoming overloaded.
- Improve application availability.
- Distribute traffic efficiently.
- Support application scalability.

**Example:**

If an application runs on three servers, a load balancer can distribute incoming requests among those servers instead of sending all requests to just one server.
