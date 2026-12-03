# Step 7. Switch everything off (cleanup)

[Back to start](README.md) · Previous: [Step 6. Check the app](06-step-6-check-app-and-logs.md) · Next: [Glossary](08-glossary.md)

Full clicks: [../CLEANUP_DEPLOYMENT.md](../CLEANUP_DEPLOYMENT.md). Here is the *why*.

## Why do we clean up?

AWS keeps charging while things exist. The running Fargate task is the main cost. The shelf, the safe and the logs cost a little too.

## The big rule: deleting IAM does NOT delete the rest

IAM only holds **permissions**. The app, the image, the secret and the logs are separate things. If you only delete the roles, the app **keeps running and keeps costing money**, it just loses its permissions.

```mermaid
flowchart LR
    IAM["🔑 Delete IAM roles"] -.->|"does NOT delete"| ECS["⚙️ ECS task<br/>still running 💸"]
    IAM -.->|"does NOT delete"| ECR["📦 ECR images"]
    IAM -.->|"does NOT delete"| SM["🔒 Secret"]
```

## The order, and why

Stop the cost first. Delete things that **use** others before the things they use. IAM last, because ECS and GitHub need it until the end.

```mermaid
flowchart TB
    A["1️⃣ Service desired tasks = 0<br/>💸 cost stops"] --> B["2️⃣ Delete service, then cluster"]
    B --> C["3️⃣ Deregister + delete<br/>task definitions"]
    C --> D["4️⃣ Delete ECR repo edis<br/>and all images"]
    D --> E["5️⃣ Delete secret edis/prod<br/>gone after 7 days"]
    E --> F["6️⃣ Delete log group /ecs/edis"]
    F --> G["7️⃣ Delete security group edis-app-sg"]
    G --> H["8️⃣ Delete IAM roles<br/>and GitHub identity provider"]
    H --> I["9️⃣ GitHub: delete variables,<br/>disable the deploy workflow"]
```

## What happens if you skip a step?

| Skipped | Result |
| --- | --- |
| Step 1 (tasks to 0) | Fargate keeps billing every hour. |
| Steps 2-3 before 7 | Security group says "in use". Wait a few minutes after the task is gone. |
| Step 9 (GitHub) | Every push shows a red failed "Deploy to AWS ECS" run. |

## Check the next day

- Stockholm region: no `edis` items in ECS, ECR, Secrets Manager, CloudWatch, EC2 security groups, CloudFormation.
- Billing: the cost line stops growing.
- Keep the **budget alarm** from [Step 0](00-step-0-budget.md). It is free.
