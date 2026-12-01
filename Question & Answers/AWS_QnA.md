# DevOps Tools Q&A

Answers are hidden by default - click a question to reveal the answer.

---

# AWS


## Basic Level

<details>
<summary>1. What is IAM, and how do roles differ from policies?</summary>



? An IAM policy defines allowed actions on resources. A role is an identity with permissions that trusted users or services can assume temporarily. Prefer short-lived role sessions over long-lived access keys.

</details>

<details>
<summary>2. Difference between ALB and NLB and when to use which?</summary>



? An Application Load Balancer (ALB) routes HTTP/HTTPS traffic at Layer 7 using host or path rules. A Network Load Balancer (NLB) handles TCP/UDP at Layer 4 with very high throughput and static IPs. Choose based on protocol and routing needs.

</details>

<details>
<summary>3. What is VPC and difference between Public/Private subnet?</summary>



? A VPC is an isolated virtual network in AWS. Subnets divide its address space; route tables and gateways control traffic. A public subnet has a route to an Internet Gateway, while a private subnet does not.

</details>

<details>
<summary>4. What is NLB (Network Load Balancer), and when would you use it?</summary>

→ An ALB routes HTTP/HTTPS using host and path rules; an NLB handles TCP/UDP with high throughput and static IPs. Choose based on protocol and routing needs. Example: use ALB for /api paths and NLB for a TCP service.

</details>

<details>
<summary>5. What are the different types of load balancers in AWS?</summary>

→ An ALB routes HTTP/HTTPS using host and path rules; an NLB handles TCP/UDP with high throughput and static IPs. Choose based on protocol and routing needs. Example: use ALB for /api paths and NLB for a TCP service.

</details>

<details>
<summary>6. What is the difference between EKS and ECS?</summary>

→ EKS: Managed Kubernetes service. It is used to run and manage containerized applications using Kubernetes. ECS: AWS container orchestration service. It is simpler to manage and does not require Kubernetes. Real-world use cases: EKS: When we need Kubernetes features, portability, and complex microservices deployments. ECS: When we want a simpler way to deploy and manage containers on AWS.

</details>


## Intermediate Level

<details>
<summary>1. ✅ How do you manage key rotation across Azure Key Vault and AWS Secrets Manager?</summary>

→ Use IAM roles instead of stored keys, private subnets for workloads, security groups with narrow rules, and monitoring for health and cost. Example: EC2 accesses S3 through its instance role and an S3 endpoint.

</details>

<details>
<summary>2. How does a VPC actually isolate resources?</summary>

→ Explain how subnets, CIDRs, and route tables interact.

</details>

<details>
<summary>3. Your EC2 instance is unreachable — how do you diagnose?</summary>

→ Check instance and system status checks, security groups, routes, network ACLs, and OS firewall. Use Systems Manager Session Manager when the agent, IAM role, and network path are configured. Example: start a session without opening inbound SSH.

</details>

<details>
<summary>4. How do you reduce RDS cost without downtime?</summary>

→ Use Cost Explorer and utilization metrics to find idle or oversized resources. Right-size gradually, use reservations or savings plans for steady use, and apply S3 lifecycle rules. Example: move a non-production RDS instance to a smaller class after validating load.

</details>

<details>
<summary>5. How do you create 50 EC2 instances with different configurations (dynamic blocks)?</summary>

→ Share your screen and write a terraform code to create a VPC with all there components and create a RDS database into VPC.

</details>

<details>
<summary>6. How do you troubleshoot missing data points in Grafana dashboards?</summary>

→ Use Cost Explorer and utilization metrics to find idle or oversized resources. Right-size gradually, use reservations or savings plans for steady use, and apply S3 lifecycle rules. Example: move a non-production RDS instance to a smaller class after validating load.

</details>

<details>
<summary>7. 8️⃣ What AWS services are you proficient in?</summary>

→ Use IAM roles instead of stored keys, private subnets for workloads, security groups with narrow rules, and monitoring for health and cost. Example: EC2 accesses S3 through its instance role and an S3 endpoint.

</details>

<details>
<summary>8. 9️⃣ How would you access data in an S3 bucket from Account A when your application runs on an EC2 instance in Account B?</summary>

→ Create a role in the bucket account that trusts the application account, grant that role only the needed S3 actions, and let the EC2 instance assume it through its instance profile. Add a bucket policy for the role. Example: allow s3:GetObject on one bucket prefix.

</details>

<details>
<summary>9. 🔟 How do you provide access to an S3 bucket, and what permissions need to be set on the bucket side?</summary>

→ Block public access, enable encryption and versioning, and grant least-privilege access through IAM roles and bucket policies. Use TLS and audit access. Example: allow one application role s3:GetObject on its required prefix only.

</details>

<details>
<summary>10. 1️⃣2️⃣ For an EC2 instance in a private subnet, how can it download packages from the internet without using a NAT Gateway or Bastion Host? Are there alternative AWS services for this?</summary>

→ Use VPC endpoints for supported AWS services such as S3, Systems Manager, and package mirrors. For arbitrary internet sites, use a NAT Gateway or controlled proxy; endpoints do not provide general internet access. Example: an S3 gateway endpoint avoids NAT for S3 downloads.

</details>

<details>
<summary>11. 1️⃣4️⃣ If your application is hosted in S3 and users are globally distributed, how can you reduce latency?</summary>

→ Use CloudFront to cache static content at edge locations and keep the origin in a suitable region. Set cache headers and invalidate only when needed. Example: serve versioned images from S3 through CloudFront.

</details>

<details>
<summary>12. 1️⃣3️⃣ What is EC2? (Explain it to a 10-year-old)?</summary>

→ Use IAM roles instead of stored keys, private subnets for workloads, security groups with narrow rules, and monitoring for health and cost. Example: EC2 accesses S3 through its instance role and an S3 endpoint.

</details>

<details>
<summary>13. How to optimize cost for EC2, RDS and S3?</summary>

→ Use Cost Explorer and utilization metrics to find idle or oversized resources. Right-size gradually, use reservations or savings plans for steady use, and apply S3 lifecycle rules. Example: move a non-production RDS instance to a smaller class after validating load.

</details>

<details>
<summary>14. How do you secure S3 buckets?</summary>

→ Block public access, enable encryption and versioning, and grant least-privilege access through IAM roles and bucket policies. Use TLS and audit access. Example: allow one application role s3:GetObject on its required prefix only.

</details>

<details>
<summary>15. 4. “S3 replication silently failed for 2 days. Who caught it and why?”?</summary>

→ 5. “You had HA. Still had 9 minutes of outage. Walk me through what your team missed.”

</details>

<details>
<summary>16. How would you provision infra across 10 AWS regions simultaneously?</summary>

→ Use IAM roles instead of stored keys, private subnets for workloads, security groups with narrow rules, and monitoring for health and cost. Example: EC2 accesses S3 through its instance role and an S3 endpoint.

</details>

<details>
<summary>17. 1. You’ve got an app running in one AWS account that needs to access an S3 bucket in another account. How would you set that up securely?</summary>

→ Create a role in the bucket account that trusts the application account, grant that role only the needed S3 actions, and let the EC2 instance assume it through its instance profile. Add a bucket policy for the role. Example: allow s3:GetObject on one bucket prefix.

</details>

<details>
<summary>18. 4. You have an EC2 in a private subnet and can’t use a NAT Gateway. How else can it reach the internet for updates or downloads?</summary>

→ Use VPC endpoints for supported AWS services such as S3, Systems Manager, and package mirrors. For arbitrary internet sites, use a NAT Gateway or controlled proxy; endpoints do not provide general internet access. Example: an S3 gateway endpoint avoids NAT for S3 downloads.

</details>

<details>
<summary>19. 16. Say you want to serve users in different countries using AWS. How would you route traffic based on user location?</summary>

→ Use IAM roles instead of stored keys, private subnets for workloads, security groups with narrow rules, and monitoring for health and cost. Example: EC2 accesses S3 through its instance role and an S3 endpoint.

</details>

<details>
<summary>20. 5. What are different EC2 instance types and when to use them?</summary>

→ 6. Explain different S3 storage classes.

</details>

<details>
<summary>21. 7. How do you write an S3 bucket lifecycle policy?</summary>

→ For lifecycle, define age or version rules to transition or expire objects. For cross-region replication, enable versioning in both buckets, configure IAM permissions, and add a replication rule. Example: move logs to a colder tier after 90 days.

</details>



<details>
<summary>22. 9. What is a VPC (Virtual Private Cloud)?</summary>

→ A VPC is an isolated address space; subnets divide it across availability zones and route tables control paths. Keep application and database tiers private and allow only required traffic. Example: public ALB subnets forward to private app subnets.

</details>

<details>
<summary>23. 18. Can we attach an S3 bucket to an EC2 instance directly?</summary>

→ Use IAM roles instead of stored keys, private subnets for workloads, security groups with narrow rules, and monitoring for health and cost. Example: EC2 accesses S3 through its instance role and an S3 endpoint.

</details>

<details>
<summary>24. 2. I'm making an application instance, okay? I want to create my application inside delivery, and then what do I do? in aws?</summary>

→ Use IAM roles instead of stored keys, private subnets for workloads, security groups with narrow rules, and monitoring for health and cost. Example: EC2 accesses S3 through its instance role and an S3 endpoint.

</details>

<details>
<summary>25. We can use NLB to direct the external traffic as well then why do we need to use ALB?</summary>

→ An ALB routes HTTP/HTTPS using host and path rules; an NLB handles TCP/UDP with high throughput and static IPs. Choose based on protocol and routing needs. Example: use ALB for /api paths and NLB for a TCP service.

</details>

<details>
<summary>26. Say I have an EC2 and I have lost my pem key how will I connect to it? (I mentioned Session Manager then a follow up ) How to enable Session manager on an EC2? (Here I made the interviewer clear that I am not sure of this but I have read it and want to make a guess)?</summary>

→ Check instance and system status checks, security groups, routes, network ACLs, and OS firewall. Use Systems Manager Session Manager when the agent, IAM role, and network path are configured. Example: start a session without opening inbound SSH.

</details>

<details>
<summary>27. 1️⃣ What is the difference between ALB and NLB? Explain real-world use cases.?</summary>



? An Application Load Balancer (ALB) routes HTTP/HTTPS traffic at Layer 7 using host or path rules. A Network Load Balancer (NLB) handles TCP/UDP at Layer 4 with very high throughput and static IPs. Choose based on protocol and routing needs.

</details>

<details>
<summary>28. 2️⃣ How would you mitigate a DDoS attack using AWS WAF?</summary>

→ I would use AWS WAF to protect the application by blocking suspicious traffic. I would configure rate-limiting rules, block malicious IP addresses, and use managed rules to filter unwanted requests. I would also enable AWS Shield for additional DDoS protection and monitor traffic using CloudWatch.” Azure equivalent: Azure WAF with Azure DDoS Protection.

</details>

<details>
<summary>29. 1️⃣3️⃣ What are Custom Resource Definitions (CRDs), and when would you use them?</summary>

→ CRDs allow us to create our own custom resources in Kubernetes. We use them when built-in Kubernetes resources are not enough. For example, in AKS, we can use CRDs with tools like cert-manager to manage SSL certificates automatically.

</details>

<details>
<summary>30. 1️⃣5️⃣ How do you create Grafana dashboards and configure panels?</summary>

→ I connect Grafana to Prometheus as a data source. Then I create a dashboard, add panels, and write PromQL queries to display metrics like CPU, memory, and pod usage. I also configure thresholds and alerts to monitor application health.” Example: CPU usage – Gauge panel. Memory usage – Time series panel. Pod status – Stat panel. Application requests – Time series panel.

</details>

<details>
<summary>31. How does EKS work internally?</summary>

→ EKS is a managed Kubernetes service provided by AWS. AWS manages the control plane, including the API server and etcd. We manage the worker nodes where our application pods run. When we deploy an application, Kubernetes schedules pods on available worker nodes, and the kubelet ensures containers are running.

</details>

<details>
<summary>32. How would you expose an application running in EKS to the internet?</summary>

→ I would use an AWS Application Load Balancer (ALB) with the AWS Load Balancer Controller. I would create an Ingress resource to route external traffic to the Kubernetes services. The ALB receives internet traffic and forwards it to the application pods through the Kubernetes service. Steps: Deploy the application in EKS. Create a Kubernetes Service. Install AWS Load Balancer Controller. Create an Ingress resource.

</details>

<details>
<summary>33. How do you manage IAM permissions securely?</summary>

→ I follow the least-privilege principle. I create IAM roles and policies with only the permissions required. I avoid using root account credentials, enable MFA, and regularly review access. For applications running in EKS, I use IAM Roles for Service Accounts (IRSA) instead of storing AWS credentials. Interview tip: Least privilege, IAM roles, MFA, and regular access reviews are key to securing AWS permissions.

</details>

<details>
<summary>34. How would you troubleshoot an application that cannot connect to an AWS service?</summary>

→ First, I would check IAM permissions to make sure the application has access to the AWS service. Then I would check security groups, network connectivity, route tables, and VPC endpoints. I would also check application logs to identify the exact error. Commands: kubectl logs &lt;pod-name&gt; kubectl describe pod &lt;pod-name&gt; nslookup &lt;aws-service-endpoint&gt; curl -v https://&lt;aws-service-endpoint&gt;

</details>

<details>
<summary>35. How would you reduce AWS infrastructure costs without compromising availability?</summary>

→ I would analyze AWS usage using Cost Explorer and identify underutilized resources. I would right-size EC2 instances, use Auto Scaling, purchase Savings Plans for predictable workloads, and use S3 lifecycle policies to reduce storage costs. I would also remove unused resources while maintaining multi-AZ availability. Interview tip: Optimize resource usage, automate scaling, and remove waste without reducing high availability. B. Kubernetes and EKS Explain Kubernetes architecture. Cluster which contains a master node(control plane) and a worker node. Master node contains the controls like scheduler, control_manager, etcd, api server

</details>

<details>
<summary>36. 2. How do you avoid static IAM keys in CI/CD pipelines and EKS using OIDC and IRSA?</summary>

→ Use a role in the target account with a trust policy for the source identity, and grant only required actions. Prefer short-lived role sessions or OIDC over long-lived keys. Example: an EC2 instance role assumes a read-only role in the data account.

</details>

<details>
<summary>37. 9. Someone made a manual change in the AWS console and caused state drift—how do you detect and fix it safely?</summary>

→ Use IAM roles instead of stored keys, private subnets for workloads, security groups with narrow rules, and monitoring for health and cost. Example: EC2 accesses S3 through its instance role and an S3 endpoint.

</details>

<details>
<summary>38. 20. How do you manage connectivity between databases, EC2, EKS and ECS?</summary>

→ Check instance and system status checks, security groups, routes, network ACLs, and OS firewall. Use Systems Manager Session Manager when the agent, IAM role, and network path are configured. Example: start a session without opening inbound SSH.

</details>

<details>
<summary>39. 23. How do you authenticate to EKS and securely manage secrets?</summary>

→ Use IAM roles instead of stored keys, private subnets for workloads, security groups with narrow rules, and monitoring for health and cost. Example: EC2 accesses S3 through its instance role and an S3 endpoint.

</details>

<details>
<summary>40. 24. How do you create AWS Lambda functions and deploy artifacts?</summary>

→ Package the handler and dependencies, assign a least-privilege execution role, configure triggers and environment, then deploy a version and alias. Example: an S3 object-created event invokes a function to process the file.

</details>


## Advanced Level

<details>
<summary>1. ✅ What’s your strategy to migrate workloads from AKS to EKS without downtime?</summary>

→ Use IAM roles instead of stored keys, private subnets for workloads, security groups with narrow rules, and monitoring for health and cost. Example: EC2 accesses S3 through its instance role and an S3 endpoint.

</details>

<details>
<summary>2. S3 cross-region replication setup steps?</summary>

→ For lifecycle, define age or version rules to transition or expire objects. For cross-region replication, enable versioning in both buckets, configure IAM permissions, and add a replication rule. Example: move logs to a colder tier after 90 days.

</details>

<details>
<summary>3. How do you secure your VPC workloads at scale?</summary>

→ Terraform — Infra as Code Questions

</details>

<details>
<summary>4. 2. There is an EC2 instance in a public subnet; how will you migrate it to a private subnet?</summary>

→ A VPC is an isolated address space; subnets divide it across availability zones and route tables control paths. Keep application and database tiers private and allow only required traffic. Example: public ALB subnets forward to private app subnets.

</details>

<details>
<summary>5. 2. How would you build a highly available and scalable architecture on AWS?</summary>

→ Use IAM roles instead of stored keys, private subnets for workloads, security groups with narrow rules, and monitoring for health and cost. Example: EC2 accesses S3 through its instance role and an S3 endpoint.

</details>

<details>
<summary>6. 7. How can you migrate a web server hosted on an EC2 instance to another AWS region?</summary>

→ Use IAM roles instead of stored keys, private subnets for workloads, security groups with narrow rules, and monitoring for health and cost. Example: EC2 accesses S3 through its instance role and an S3 endpoint.

</details>

<details>
<summary>7. 1. How do you implement cross-account access in Amazon Web Services using IAM roles?</summary>

→ Use a role in the target account with a trust policy for the source identity, and grant only required actions. Prefer short-lived role sessions or OIDC over long-lived keys. Example: an EC2 instance role assumes a read-only role in the data account.

</details>

<details>
<summary>8. 4. When designing a VPC architecture, should a Load Balancer be placed in a public subnet or private subnet? Why?</summary>

→ An ALB routes HTTP/HTTPS using host and path rules; an NLB handles TCP/UDP with high throughput and static IPs. Choose based on protocol and routing needs. Example: use ALB for /api paths and NLB for a TCP service.

</details>

<details>
<summary>9. How would you implement cross-account access using IAM roles and OIDC?</summary>

→ I would configure OIDC trust between GitHub Actions and AWS. I would create an IAM role in the target AWS account and allow the trusted GitHub repository to assume that role. This allows the pipeline to access AWS resources without storing long-term access keys. I would restrict permissions using IAM policies.” Steps: Configure GitHub Actions as an OIDC identity provider in AWS. Create an IAM role in the target AWS account. Configure the trust policy to allow only the required GitHub repository and branch. Attach the required IAM permissions.

</details>

<details>
<summary>10. 1. How do you design a multi-AZ AWS VPC with isolated subnets and cross-account connectivity?</summary>

→ Use a role in the target account with a trust policy for the source identity, and grant only required actions. Prefer short-lived role sessions or OIDC over long-lived keys. Example: an EC2 instance role assumes a read-only role in the data account.

</details>

<details>
<summary>11. 3. What have you done in production to reduce AWS costs without hurting reliability or latency?</summary>

→ 4. Walk through your exact debugging steps when a pod hits CrashLoopBackOff or ImagePullBackOff.

</details>

<details>
<summary>12. 6. How do you handle zero-downtime EKS cluster and worker node upgrades?</summary>

→ 7. Trace a request from DNS through ALB/Ingress, Kubernetes Service, and CNI to the target pod.

</details>

