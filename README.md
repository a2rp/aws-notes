# AWS Notes

A beginner-friendly learning path for understanding Amazon Web Services and building practical cloud systems. The course begins with cloud and account foundations, then moves through networking, compute, storage, databases, serverless applications, containers, security, monitoring, infrastructure automation, costs, and deployment.

The course contains **86 completed chapters**. Each chapter uses beginner-friendly explanations, practical examples, exercises with answers, and a solved coding challenge. The final chapters bring the concepts together in two capstone projects, a glossary, and a guided study plan.

## Who these notes are for

These notes are for learners who want a structured introduction to AWS concepts and services. Basic computer and command-line familiarity is useful. Programming experience helps with the application chapters, but the early cloud, account, networking, and security chapters can be studied first.

## What the course covers

- Cloud concepts, AWS accounts, identity, access, and billing.
- Virtual networks, IP ranges, subnets, routing, and DNS.
- Virtual machines, scaling, load balancing, and object or file storage.
- Relational and NoSQL databases, caching, and data protection.
- Serverless functions, APIs, queues, notifications, and workflows.
- Containers, content delivery, identity, encryption, and threat detection.
- Monitoring, tracing, infrastructure as code, CI/CD, cost control, and disaster recovery.
- Secure web application and serverless API capstones.

## How to use this repository

1. Follow the chapter order. Later topics build on account, networking, and security foundations.
2. Read concepts before creating cloud resources.
3. Use a dedicated learning account and verify which resources can incur charges before creating them.
4. Apply least-privilege access and never commit passwords, access keys, or private credentials.
5. Delete temporary resources after practice and confirm that related storage, snapshots, addresses, and logs are also handled.
6. Trace the examples, attempt each exercise before reading its answer, and modify the coding challenge to test your understanding.

AWS services, prices, and console screens can change. Treat examples as learning material, confirm current service behavior and pricing in your account, and review every change before applying it to a real workload. Some examples are local demonstrations and do not connect to AWS.

## Chapter format

Chapters explain key terms in plain language, walk through practical scenarios, and include answered exercises plus a solved coding challenge. Examples are for learning and may need adaptation for a real application. Do not place passwords, access keys, or other private credentials in code or logs.

## Course map

### Cloud and account foundations

- [Follow the AWS Learning Roadmap](chapters/001-follow-the-aws-learning-roadmap.md)
- [Understand Cloud Computing Foundations](chapters/002-understand-cloud-computing-foundations.md)
- [Explore AWS Global Infrastructure](chapters/003-explore-aws-global-infrastructure.md)
- [Learn the Shared Responsibility Model](chapters/004-learn-the-shared-responsibility-model.md)
- [Create and Secure an AWS Account](chapters/005-create-and-secure-an-aws-account.md)
- [Manage IAM Users, Groups, and Roles](chapters/006-manage-iam-users-groups-and-roles.md)
- [Write IAM Policies with Least Privilege](chapters/007-write-iam-policies-with-least-privilege.md)
- [Protect Credentials and Require MFA](chapters/008-protect-credentials-and-require-mfa.md)
- [Use the AWS Command Line Interface](chapters/009-use-the-aws-command-line-interface.md)
- [Use AWS SDKs and Service APIs](chapters/010-use-aws-sdks-and-service-apis.md)
- [Understand Billing, Free Tier, and Budgets](chapters/011-understand-billing-free-tier-and-budgets.md)
- [Organize Resources with Tags](chapters/012-organize-resources-with-tags.md)
- [Design Systems with the Well-Architected Framework](chapters/013-design-systems-with-the-well-architected-framework.md)

### Networking and DNS

- [Build a Virtual Private Cloud](chapters/014-build-a-virtual-private-cloud.md)
- [Understand IP Addresses and CIDR Ranges](chapters/015-understand-ip-addresses-and-cidr-ranges.md)
- [Create Public and Private Subnets](chapters/016-create-public-and-private-subnets.md)
- [Configure Route Tables](chapters/017-configure-route-tables.md)
- [Connect Networks with Internet and NAT Gateways](chapters/018-connect-networks-with-internet-and-nat-gateways.md)
- [Control Traffic with Security Groups and Network ACLs](chapters/019-control-traffic-with-security-groups-and-network-acls.md)
- [Use VPC Endpoints, Peering, and Transit Gateway](chapters/020-use-vpc-endpoints-peering-and-transit-gateway.md)
- [Resolve Names with Route 53 and DNS](chapters/021-resolve-names-with-route-53-and-dns.md)

### Compute and EC2

- [Understand EC2 Instances and Compute Choices](chapters/022-understand-ec2-instances-and-compute-choices.md)
- [Launch and Configure an EC2 Instance](chapters/023-launch-and-configure-an-ec2-instance.md)
- [Create and Use Amazon Machine Images](chapters/024-create-and-use-amazon-machine-images.md)
- [Connect to Instances with SSH and Systems Manager](chapters/025-connect-to-instances-with-ssh-and-systems-manager.md)
- [Attach and Manage EBS Volumes](chapters/026-attach-and-manage-ebs-volumes.md)
- [Create Snapshots and Back Up EC2 Data](chapters/027-create-snapshots-and-back-up-ec2-data.md)
- [Configure EC2 Networking and Placement](chapters/028-configure-ec2-networking-and-placement.md)
- [Scale EC2 with Auto Scaling Groups](chapters/029-scale-ec2-with-auto-scaling-groups.md)
- [Balance Traffic with Elastic Load Balancing](chapters/030-balance-traffic-with-elastic-load-balancing.md)
- [Deploy a Web App on EC2](chapters/031-deploy-a-web-app-on-ec2.md)

### Object and file storage

- [Store Objects with Amazon S3](chapters/032-store-objects-with-amazon-s3.md)
- [Secure S3 Buckets and Access Policies](chapters/033-secure-s3-buckets-and-access-policies.md)
- [Encrypt S3 Data and Manage Keys](chapters/034-encrypt-s3-data-and-manage-keys.md)
- [Use S3 Versioning and Lifecycle Rules](chapters/035-use-s3-versioning-and-lifecycle-rules.md)
- [Replicate and Protect S3 Data](chapters/036-replicate-and-protect-s3-data.md)
- [Use Shared File Storage with EFS and FSx](chapters/037-use-shared-file-storage-with-efs-and-fsx.md)
- [Choose the Right AWS Storage Service](chapters/038-choose-the-right-aws-storage-service.md)

### Databases and caching

- [Create and Connect to an RDS Database](chapters/039-create-and-connect-to-an-rds-database.md)
- [Operate RDS with Backups and Maintenance](chapters/040-operate-rds-with-backups-and-maintenance.md)
- [Explore Amazon Aurora](chapters/041-explore-amazon-aurora.md)
- [Model Data with DynamoDB](chapters/042-model-data-with-dynamodb.md)
- [Use DynamoDB Indexes and Capacity Settings](chapters/043-use-dynamodb-indexes-and-capacity-settings.md)
- [Cache Data with ElastiCache](chapters/044-cache-data-with-elasticache.md)
- [Choose the Right AWS Database](chapters/045-choose-the-right-aws-database.md)

### Serverless and application integration

- [Build Functions with AWS Lambda](chapters/046-build-functions-with-aws-lambda.md)
- [Create HTTP APIs with API Gateway](chapters/047-create-http-apis-with-api-gateway.md)
- [Route Events with EventBridge](chapters/048-route-events-with-eventbridge.md)
- [Queue Work with Amazon SQS](chapters/049-queue-work-with-amazon-sqs.md)
- [Send Notifications with Amazon SNS](chapters/050-send-notifications-with-amazon-sns.md)
- [Coordinate Workflows with Step Functions](chapters/051-coordinate-workflows-with-step-functions.md)
- [Build a Serverless Application](chapters/052-build-a-serverless-application.md)

### Containers

- [Understand Containers and Amazon ECR](chapters/053-understand-containers-and-amazon-ecr.md)
- [Run Containers with Amazon ECS](chapters/054-run-containers-with-amazon-ecs.md)
- [Explore Kubernetes with Amazon EKS](chapters/055-explore-kubernetes-with-amazon-eks.md)
- [Deploy Apps with App Runner and Elastic Beanstalk](chapters/056-deploy-apps-with-app-runner-and-elastic-beanstalk.md)
- [Containerize and Deploy an AWS App](chapters/057-containerize-and-deploy-an-aws-app.md)

### Content delivery and certificates

- [Deliver Content with CloudFront](chapters/058-deliver-content-with-cloudfront.md)
- [Configure Route 53 Routing and Health Checks](chapters/059-configure-route-53-routing-and-health-checks.md)
- [Manage TLS Certificates with ACM](chapters/060-manage-tls-certificates-with-acm.md)

### Identity and security

- [Use IAM Roles for Applications and Workloads](chapters/061-use-iam-roles-for-applications-and-workloads.md)
- [Store Secrets with Secrets Manager and Parameter Store](chapters/062-store-secrets-with-secrets-manager-and-parameter-store.md)
- [Encrypt Data with AWS Key Management Service](chapters/063-encrypt-data-with-aws-key-management-service.md)
- [Track Account Activity with CloudTrail](chapters/064-track-account-activity-with-cloudtrail.md)
- [Audit Resource Changes with AWS Config](chapters/065-audit-resource-changes-with-aws-config.md)
- [Detect Threats with GuardDuty and Security Hub](chapters/066-detect-threats-with-guardduty-and-security-hub.md)
- [Protect Web Apps with WAF and Shield](chapters/067-protect-web-apps-with-waf-and-shield.md)
- [Plan Secure Architectures and Incident Response](chapters/068-plan-secure-architectures-and-incident-response.md)

### Monitoring and operations

- [Measure Systems with CloudWatch Metrics](chapters/069-measure-systems-with-cloudwatch-metrics.md)
- [Collect and Search CloudWatch Logs](chapters/070-collect-and-search-cloudwatch-logs.md)
- [Create CloudWatch Alarms and Dashboards](chapters/071-create-cloudwatch-alarms-and-dashboards.md)
- [Trace Requests with AWS X-Ray](chapters/072-trace-requests-with-aws-x-ray.md)
- [Operate Apps with Health Checks and Runbooks](chapters/073-operate-apps-with-health-checks-and-runbooks.md)

### Infrastructure automation and delivery

- [Provision Infrastructure with CloudFormation](chapters/074-provision-infrastructure-with-cloudformation.md)
- [Build Infrastructure with AWS CDK](chapters/075-build-infrastructure-with-aws-cdk.md)
- [Automate Builds with CodeBuild and CodePipeline](chapters/076-automate-builds-with-codebuild-and-codepipeline.md)
- [Plan CI-CD Releases and Deployment Strategies](chapters/077-plan-ci-cd-releases-and-deployment-strategies.md)

### Costs, reliability, and migration

- [Track AWS Costs and Set Budgets](chapters/078-track-aws-costs-and-set-budgets.md)
- [Optimize AWS Resource Costs](chapters/079-optimize-aws-resource-costs.md)
- [Design for High Availability and Scaling](chapters/080-design-for-high-availability-and-scaling.md)
- [Plan Backups and Disaster Recovery](chapters/081-plan-backups-and-disaster-recovery.md)
- [Migrate Workloads to AWS](chapters/082-migrate-workloads-to-aws.md)

### Capstones and review

- [Capstone: Build a Secure Web Application](chapters/083-capstone-build-a-secure-web-application.md)
- [Capstone: Build a Serverless API](chapters/084-capstone-build-a-serverless-api.md)
- [Use the AWS Learning Glossary](chapters/085-use-the-aws-learning-glossary.md)
- [Follow the AWS Syllabus and Study Plan](chapters/086-follow-the-aws-syllabus-and-study-plan.md)

## License

These notes are distributed under the MIT License. See [LICENSE](LICENSE) for the license terms.
