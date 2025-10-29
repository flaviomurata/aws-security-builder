# AWS Academy Lab Project - Cloud Security Builder

This repository contains a Proof of Concept for the "Securing and Monitoring Resources with AWS" lab project from AWS Academy. The project's goal is to design and implement a secure, monitored, and compliant cloud environment using a variety of AWS security services.

This project secures a sample company's resources in the AWS Cloud, focusing on data protection, network security, encryption, and continuous monitoring.

## Solution requirements

The solution must meet the following requirements:

-   **Restrict access:** The solution must enforce the principle of least privilege for users and services.
-   **Encrypt data:** All sensitive data must be encrypted at rest and in transit.
-   **Monitor and log user activity:** All user and API activity must be logged and available for auditing.
-   **Generate alerts:** The solution must generate notifications for security incidents and change management.
-   **Enforce compliance:** Resources must be continuously assessed for compliance with security standards.
-   **Secure the network:** The network must be protected against unauthorized access and common attacks.
-   **Optimize cost:** The solution should be designed to meet security goals cost-effectively.

---

## Phase 1: Securing data in Amazon S3

This phase focused on securing personally identifiable information (PII) stored in **Amazon S3**. A new S3 bucket was created and secured using a resource-based **bucket policy** to restrict access to specific IAM users. To protect against accidental deletion and maintain an audit trail, **S3 Versioning** and **Server Access Logging** were enabled. **S3 Inventory** was configured for periodic reporting on all objects. Finally, the server access logs were queried and analyzed using **Amazon Athena** to investigate access patterns.

<img width="1552" height="530" alt="image" src="https://github.com/user-attachments/assets/e077ec60-221a-4959-a34b-6ed694b1029e" />
<img width="1787" height="806" alt="Screenshot 2025-10-15 at 21 16 36" src="https://github.com/user-attachments/assets/7743e430-4959-4c9f-9445-321ce44c07b8" />

---

## Phase 2: Securing VPCs

This phase involved implementing multi-layered network security within an **Amazon VPC**. For a baseline VPC (`LabVPC`), **VPC Flow Logs** were configured to publish network traffic data to **Amazon CloudWatch Logs**. Access was then secured by correctly configuring **route tables**, **security groups** (at the instance level), and **network ACLs** (at the subnet level).

<img width="658" height="411" alt="image" src="https://github.com/user-attachments/assets/b669d77b-0eea-46cd-a09a-5c5406df1855" />
<img width="507" height="404" alt="image" src="https://github.com/user-attachments/assets/b518395b-5a92-4730-85ba-ed2a00a7462e" />

A second VPC (`NetworkFirewallVPC`) was secured using **AWS Network Firewall**. This involved creating a dedicated firewall subnet, configuring firewall endpoints, and implementing advanced routing. A stateful firewall policy was created to inspect traffic and explicitly pass or drop packets based on protocol and port (e.g., allowing HTTP/SSH but dropping other traffic).

---

## Phase 3: Securing AWS Resources with AWS KMS

The goal of this phase was to implement robust encryption using **AWS Key Management Service (AWS KMS)**. A new **customer managed key (CMK)** was created with a specific **KMS key policy** to define key administrators and users.

This key was then used to enforce encryption across multiple services:
* **Amazon S3:** Configured the bucket to use SSE-KMS with the new CMK.
* **Amazon EBS:** Launched a new **EC2 instance** with its root EBS volume encrypted using the CMK.
* **Envelope Encryption:** Used the AWS CLI on an EC2 instance to perform client-side encryption on a local file.
* **AWS Secrets Manager:** Created a new secret (e.g., for database credentials) and encrypted it using the CMK.

<img width="1042" height="594" alt="image" src="https://github.com/user-attachments/assets/ed13f51c-fc89-4e57-9b91-b134d195ca3d" />

---

## Phase 4: Monitoring and Logging

The final phase focused on creating a comprehensive monitoring and incident response solution.
1.  An **AWS CloudTrail** trail was created to log all S3 data events (e.g., `PutObject`, `GetObject`), with logs delivered to an S3 bucket and queried using **Amazon Athena**. <img width="800" height="243" alt="image" src="https://github.com/user-attachments/assets/9bedb587-67b0-4804-9bbe-454cf6a38bcd" />

2.  The **CloudWatch agent** was installed on an **EC2 instance** to stream system authentication logs (`/var/log/secure`) to **CloudWatch Logs** for centralized monitoring. <img width="763" height="293" alt="image" src="https://github.com/user-attachments/assets/fb3abe5b-67a7-40cb-93e3-315b5697e950" />

3.  A **CloudWatch metric filter** was created to scan these logs for "Invalid user" attempts. This metric was used to create a **CloudWatch alarm** that triggers an **Amazon SNS** notification via email when the threshold of failed logins is breached. <img width="968" height="513" alt="image" src="https://github.com/user-attachments/assets/008b39cf-9263-4068-88cc-4a9f19d80d5c" />

4.  **AWS Config** was set up to continuously monitor resource compliance. A managed rule (`s3-bucket-logging-enabled`) was deployed to identify S3 buckets that were non-compliant. An **AWS Systems Manager Automation** runbook was configured as a remediation action to automatically enable logging on any non-compliant buckets. <img width="831" height="423" alt="image" src="https://github.com/user-attachments/assets/15e82eda-8889-445c-8636-44bc26fc2528" />


