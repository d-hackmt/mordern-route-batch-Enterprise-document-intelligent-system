# Step 4. GitHub Actions (the deploy robot)

[Back to start](README.md) · Previous: [Step 3. Secrets, logs and network](03-step-3-secrets-logs-network.md) · Next: [Step 5. ECS Fargate](05-step-5-ecs-fargate.md)

## What is it?

**GitHub Actions** runs scripts for you on GitHub's computers when something happens, like a push.
The scripts are written in YAML files inside `.github/workflows/`.

We have two robots:

| File | Name | Job |
| --- | --- | --- |
| `ci.yml` | Python CI | Checks the code: lint, tests, security scans, Docker build. |
| `deploy.yml` | Deploy to AWS ECS | Packs the app, puts it on the shelf, tells ECS to use it. **This is the CD part.** |

**CI** = Continuous Integration: "is the code OK?"
**CD** = Continuous Deployment: "put the OK code live."

## Why do we need it?

Without it, every update means: build the image on your laptop, log in to AWS, push it, open ECS, click update. Slow, and easy to get wrong.

With it: **push to `main` → wait a few minutes → new version is live.**

## When does the deploy robot start?

```mermaid
flowchart TB
    Push["👩‍💻 git push to main"] --> CI["✅ Python CI runs"]
    CI --> R{"CI passed?"}
    R -- no --> Stop["⛔ Deploy does not run"]
    R -- yes --> D["🤖 Deploy to AWS ECS runs"]
    Manual["🖱️ Run workflow button<br/>in the Actions tab"] --> D
```

- It only deploys code that **passed CI**.
- It deploys **exactly the commit** that passed (not something pushed a second later).
- Only **one deploy at a time** (`concurrency: deploy-ecs`).

## What the deploy robot does, step by step

```mermaid
flowchart TB
    A["1️⃣ Check out the tested commit"] --> B["2️⃣ Sign in to AWS<br/>OIDC, role edis-github-deploy"]
    B --> C["3️⃣ Sign in to ECR"]
    C --> D["4️⃣ docker build<br/>tag: commit-id and latest"]
    D --> E["5️⃣ docker push to ECR edis"]
    E --> F{"6️⃣ Does edis-service<br/>exist in ECS?"}
    F -- no --> G["ℹ️ Stop here<br/>image is on the shelf only"]
    F -- yes --> H["7️⃣ Put the new image<br/>into task-definition.json"]
    H --> I["8️⃣ Register new recipe<br/>and update the service"]
    I --> J["9️⃣ Wait until the new<br/>task is healthy"]
```

### Why step 6 exists ("ECS service not found" is normal)

There is a chicken-and-egg problem:
- ECS needs an image on the shelf before you can create the service.
- The robot needs a service to update.

So on the **very first run**, the robot only puts the box on the shelf and stops nicely. Then you create the service in [Step 5](05-step-5-ecs-fargate.md). From then on, every push updates it.

```mermaid
sequenceDiagram
    participant You as 👩‍💻 You
    participant GA as 🤖 GitHub Actions
    participant ECR as 📦 ECR
    participant ECS as ⚙️ ECS
    Note over You,ECS: First run (Step 4.3)
    You->>GA: Run workflow
    GA->>ECR: push image
    GA->>ECS: service exists?
    ECS-->>GA: no
    GA-->>You: "ECS service not found" (normal)
    Note over You,ECS: Step 5: you create the service by hand
    Note over You,ECS: Every later push
    You->>GA: git push main (CI passes)
    GA->>ECR: push new image
    GA->>ECS: new recipe + update service
    ECS-->>GA: new task healthy ✅
```

## What we set in GitHub

**Settings → Secrets and variables → Actions → Variables**

| Variable | Value | Used for |
| --- | --- | --- |
| `AWS_ROLE_ARN` | the ARN of `edis-github-deploy` | which IAM card to borrow |
| `ECR_REPOSITORY` | `edis` | which shelf |
| `ECS_CLUSTER` | `edis-cluster` | which cluster |
| `ECS_SERVICE` | `edis-service` | which service |

These are **variables, not secrets**, because none of them is a password. Thanks to OIDC there is **no AWS password stored in GitHub at all**.

We also filled real values into `deploy/task-definition.json` (account ID and secret ARN) and pushed it.

## What happens if we skip it?

You deploy by hand every time, or the app on AWS stays old forever.

## Common mistakes

| Mistake | What you see |
| --- | --- |
| Trust policy `sub` line wrong | "Not authorized to perform sts:AssumeRoleWithWebIdentity" (see [Step 1](01-step-1-iam.md)) |
| `AWS_ROLE_ARN` saved as a Secret, not a Variable | Same error, the value is empty |
| Role policy wrong region/account | 403 Forbidden on push |
| ECR repo missing | "repository with name 'edis' does not exist" |
