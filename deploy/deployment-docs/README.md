# How EDIS goes live on AWS: the simple guide

These notes explain **the deployment (CD)** of EDIS in very simple words.
They do not repeat every click. The clicks are in [../AWS_CONSOLE_SETUP.md](../AWS_CONSOLE_SETUP.md).
Here you learn **what** each piece is, **why** we need it, and **what goes wrong** without it.

Read the files in order. Each one is one step of the setup guide.

| # | File | One-line idea |
| --- | --- | --- |
| 0 | [00-step-0-budget.md](00-step-0-budget.md) | A money alarm, so AWS never surprises you with a bill |
| 1 | [01-step-1-iam.md](01-step-1-iam.md) | Who is allowed to do what (permissions) |
| 2 | [02-step-2-ecr.md](02-step-2-ecr.md) | The shelf where your packed app (Docker image) is kept |
| 3 | [03-step-3-secrets-logs-network.md](03-step-3-secrets-logs-network.md) | A safe for keys, a diary for logs, and a door for visitors |
| 4 | [04-step-4-github-actions.md](04-step-4-github-actions.md) | The robot that packs the app and puts it on the shelf |
| 5 | [05-step-5-ecs-fargate.md](05-step-5-ecs-fargate.md) | The worker that takes the app off the shelf and runs it |
| 6 | [06-step-6-check-app-and-logs.md](06-step-6-check-app-and-logs.md) | Open the app and read its diary |
| 7 | [07-step-7-cleanup.md](07-step-7-cleanup.md) | Switch everything off after the class |
| - | [08-glossary.md](08-glossary.md) | Every hard word, explained in one line |

---

## The whole story in one picture

You write code. You push it to GitHub. A few minutes later, the new version is live on AWS. Nobody clicks anything.

```mermaid
flowchart LR
    Dev["👩‍💻 You<br/>git push"] --> GH["🐙 GitHub<br/>stores the code"]
    GH --> CI["✅ CI<br/>tests pass?"]
    CI -- yes --> CD["🤖 Deploy robot<br/>GitHub Actions"]
    CI -- no --> Stop["⛔ Stop<br/>nothing is deployed"]
    CD -- "packs app" --> ECR["📦 ECR<br/>the shelf"]
    CD -- "says: use new box" --> ECS["⚙️ ECS Fargate<br/>runs the app"]
    ECR -- "box is pulled" --> ECS
    ECS --> User["🌍 Users<br/>http://IP:8080"]
```

## Who talks to whom

Each arrow needs **permission**. That is why IAM (Step 1) comes first.

```mermaid
flowchart TB
    subgraph GitHub
        A["GitHub Actions<br/>deploy.yml"]
    end
    subgraph AWS["AWS, region eu-north-1 Stockholm"]
        IAM["🔑 IAM<br/>permissions"]
        ECR["📦 ECR<br/>repo: edis"]
        SM["🔒 Secrets Manager<br/>edis/prod"]
        ECS["⚙️ ECS Fargate<br/>edis-cluster / edis-service"]
        CW["📒 CloudWatch Logs<br/>/ecs/edis"]
        SG["🚪 Security group<br/>edis-app-sg, port 8080"]
    end
    A -- "1. signs in (OIDC)" --> IAM
    A -- "2. pushes image" --> ECR
    A -- "3. update service" --> ECS
    ECS -- "4. pulls image" --> ECR
    ECS -- "5. reads keys" --> SM
    ECS -- "6. writes logs" --> CW
    SG -- "7. lets visitors in" --> ECS
```

## The order we built things, and why that order

You cannot use a thing before it exists. So we build from the bottom up.

```mermaid
flowchart LR
    S0["0 💰 Budget"] --> S1["1 🔑 IAM"] --> S2["2 📦 ECR"] --> S3["3 🔒 Secrets<br/>📒 Logs<br/>🚪 Door"] --> S4["4 🤖 GitHub<br/>first push"] --> S5["5 ⚙️ ECS"] --> S6["6 👀 Check"] --> S7["7 🧹 Delete"]
```

- **Permissions first**, because every other step needs them.
- **Shelf before robot**, because the robot needs somewhere to put the box.
- **Box on the shelf before ECS**, because ECS needs a box to run.
- **Delete last**, after the class.

## Names we used (same in every file)

| Thing | Name |
| --- | --- |
| Region | `eu-north-1` (Stockholm) |
| ECR repository | `edis` |
| Secret | `edis/prod` |
| Log group | `/ecs/edis` |
| Security group | `edis-app-sg` |
| ECS role (task execution role) | `edis-task-execution-role` |
| GitHub role | `edis-github-deploy` |
| ECS cluster | `edis-cluster` |
| ECS service | `edis-service` |
