# Glossary: every hard word in one line

[Back to start](README.md)

| Word | Simple meaning |
| --- | --- |
| **AWS** | Amazon's cloud. You rent computers and services by the hour. |
| **Region** | Which city's data center. We used `eu-north-1` (Stockholm). Most things must be in the same region to see each other. |
| **Console** | The AWS website where you click to set things up. |
| **ARN** | The full address of anything in AWS. Starts with `arn:aws:`. |
| **Account ID** | Your 12-digit AWS account number. |
| **IAM** | Who you are and what you may do in AWS. |
| **Root user** | The first, all-powerful login. Lock it with MFA and do not use it daily. |
| **MFA** | A second code from your phone when logging in. |
| **IAM user** | A login for a person. |
| **Role** | An ID card that a service or robot borrows for a short time. No password. |
| **Policy** | A JSON list of what a role or user may do. |
| **Trust policy** | Who is allowed to borrow a role. |
| **Least privilege** | Give only the permissions that are really needed. |
| **OIDC** | A way for GitHub to prove "this run is really from repo X" without a stored password. |
| **STS** | The AWS service that hands out short-lived passes for roles. |
| **Docker** | A tool that packs an app and everything it needs into one box. |
| **Dockerfile** | The packing list for that box. |
| **Image** | The packed box. Does not run by itself. |
| **Container** | An image that is running. |
| **Tag** | A label on an image, like `latest` or a commit ID. |
| **ECR** | AWS's private shelf for images. |
| **ECS** | AWS's service that runs containers and keeps them running. |
| **Fargate** | ECS mode where AWS manages the machines for you. |
| **Cluster** | A named group that holds ECS services and tasks. |
| **Task definition** | The recipe: which image, how much CPU/memory, which keys, which port. |
| **Revision** | A numbered version of the task definition (`edis:1`, `edis:2`, ...). |
| **Task** | One running copy of the recipe. |
| **Service** | Keeps the wanted number of tasks running and replaces broken ones. |
| **Health check** | A small test (`/api/health`) that says if the app is alive. |
| **Secrets Manager** | AWS's safe for API keys and passwords. |
| **CloudWatch Logs** | Where the app's printed lines are stored so you can read them. |
| **Log group / stream** | A diary / one page set in that diary. |
| **Security group** | A firewall: which ports are open to whom. |
| **Port 8080** | The "door number" the app listens on. |
| **Public IP** | The internet address of the running task. Changes on each deploy. |
| **VPC / subnet** | Your private network in AWS and its smaller parts. We used the default ones. |
| **Load balancer** | A front door that spreads traffic and gives a fixed address and HTTPS. We did not use one. |
| **CI** | Continuous Integration: test every push automatically. |
| **CD** | Continuous Deployment: put every passing push live automatically. |
| **GitHub Actions** | GitHub's robot that runs CI and CD scripts. |
| **Workflow** | One robot script (`ci.yml`, `deploy.yml`). |
| **Budget** | An AWS alarm that emails you when costs get high. |
