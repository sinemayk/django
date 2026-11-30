# Django Blog on AWS with Event-Driven S3 Indexing and CloudFront Failover

A cloud-backed **Django blog** application running inside an isolated VPC on AWS, paired with relational storage, asynchronous S3 upload tracking via EventBridge and Lambda, and Route 53 DNS failover fronted by Amazon CloudFront.

## Architecture Overview

* **Web & Compute Tier:** Django application running behind an **Application Load Balancer (ALB)** with **Auto Scaling** inside an **isolated VPC**.
* **Relational Database:** **Amazon RDS (MySQL)** storing application and blog data, with schema changes tracked via **Django migrations** and dependencies pinned in `requirements.txt`.
* **Event-Driven File Indexing:** File uploads to **Amazon S3** emit `Object Created` events to **Amazon EventBridge**, triggering an **AWS Lambda** function that writes file metadata (`FileName`) into an **Amazon DynamoDB** table.
* **DNS Failover & CDN:** **Amazon Route 53** failover routing and health checks pair a primary ALB path with a secondary fallback target served through **Amazon CloudFront** and an **Amazon S3** static website endpoint (`index.html` and fallback assets).

## Key Implementation & Troubleshooting Notes

* **Migrations & Dependencies:** Generate migrations after model changes, update `requirements.txt`, and commit both to Git so environments stay in sync.
* **EC2 User Data:** Startup scripts run on initial instance launch (`cloud-init`); log output to a dedicated file, avoid interactive prompts, and verify service startup order and network/NAT readiness.
* **Browser Cache & HTTPS / HSTS:** Use private/incognito windows and check DNS/cache behavior when testing failover transitions between HTTP, HTTPS, and primary/secondary targets.
* **CloudFront + S3 Website Endpoint:** When using an S3 static website endpoint as a custom origin behind CloudFront with an SSL/TLS certificate, set the origin protocol policy to **HTTP only** to match the S3 website endpoint and avoid `504 Gateway Timeout` errors.

## Cost & Capacity Management

* Scaling the **Auto Scaling Group** (`Desired`, `Minimum`, `Maximum` capacity) to `0` terminates running EC2 instances without deleting RDS, S3, DynamoDB, Route 53, or CloudFront resources; scaling back up launches fresh instances from the launch template.
* Remember that RDS, NAT Gateway, ALB, Route 53, and CloudFront may still incur charges while active depending on instance sizes and traffic.
