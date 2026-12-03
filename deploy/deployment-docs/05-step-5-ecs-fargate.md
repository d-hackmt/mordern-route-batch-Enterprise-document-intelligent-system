# Step 5. ECS Fargate (the worker that runs your app)

[Back to start](README.md) · Previous: [Step 4. GitHub Actions](04-step-4-github-actions.md) · Next: [Step 6. Check the app](06-step-6-check-app-and-logs.md)

## What is ECS? What is Fargate?

**ECS** means *Elastic Container Service*. It takes boxes (images) and **runs** them, and keeps them running.

**Fargate** is the "no server to manage" mode of ECS.
You do not rent a machine, install updates or patch it. You only say: "run this box with 1 CPU and 2 GB memory". AWS finds a place for it.

Think of a restaurant:
- **Image** = the recipe card, already written.
- **Task definition** = the order: which recipe, how big a plate, which spices (keys).
- **Task** = one plate being cooked and served right now.
- **Service** = the manager who makes sure there is always 1 plate on the table. If it falls, he orders a new one.
- **Cluster** = the kitchen where all this happens.

```mermaid
flowchart TB
    subgraph Cluster["🏠 Cluster: edis-cluster"]
        subgraph Service["👔 Service: edis-service<br/>desired tasks = 1"]
            Task["▶️ Task<br/>running container 'edis'<br/>1 vCPU, 2 GB"]
        end
    end
    TD["📋 Task definition: edis<br/>the recipe"] --> Service
    ECR["📦 ECR edis:latest"] --> Task
    SM["🔒 edis/prod"] --> Task
    Task --> CW["📒 /ecs/edis"]
    SG["🚪 edis-app-sg"] --> Task
```

## 5.1 The cluster (`edis-cluster`)

Just a named group. It holds services and tasks. With Fargate it costs nothing by itself.

**If you skip it:** there is nowhere to create the service.

## 5.2 The task definition (`edis`): the recipe

This is the file `deploy/task-definition.json`. It tells ECS:

| Part | Our value | Plain meaning |
| --- | --- | --- |
| `family` | `edis` | The recipe name. Each change makes a new **revision** (edis:1, edis:2, ...). |
| `requiresCompatibilities` | `FARGATE` | Run on Fargate. |
| `cpu` / `memory` | `1024` / `2048` | 1 vCPU, 2 GB RAM. |
| `executionRoleArn` | `edis-task-execution-role` | The ID card ECS uses to pull the image and read secrets. |
| `image` | `...ecr.../edis:latest` | Which box. The robot swaps this for the exact commit tag. |
| `portMappings` | `8080` | The app listens here. |
| `environment` | `LLM_PROVIDER=groq`, ... | Normal settings, not secret. |
| `secrets` | `GROQ_API_KEY`, `HF_TOKEN` from `edis/prod` | Keys, pulled from the safe at start. |
| `healthCheck` | calls `/api/health` every 30 s | "Is the app still alive?" If it fails 3 times, ECS replaces it. |
| `logConfiguration` | `awslogs` → `/ecs/edis` | Where the diary goes. |

**If you skip it:** the service has no recipe and cannot start anything.

## 5.3 The service (`edis-service`)

The service keeps **1 task** running, forever. If the task crashes or fails its health check, the service starts a new one.

Settings we chose and why:

| Setting | Value | Why |
| --- | --- | --- |
| Launch type | FARGATE | No servers to manage. |
| Desired tasks | 1 | One copy is enough for a class. |
| Minimum running tasks | 0 % | When deploying, it is OK to stop the old one first. Saves money. |
| Maximum running tasks | 100 % | Never run more than 1 at a time. |
| AZ rebalancing | **OFF** | With it on, AWS forces max above 100 % and shows a red error. |
| Public IP | **ON** | Without a load balancer, this is the only way to reach the app. |
| Security group | `edis-app-sg` | Opens port 8080. |
| Load balancer | none | Keeps it simple and cheap. |

### What happens when the robot deploys a new version

Because min = 0 % and max = 100 %, the old task stops **before** the new one starts. There is a short break (a minute or two), and the **public IP changes**.

```mermaid
sequenceDiagram
    participant GA as 🤖 GitHub Actions
    participant S as 👔 edis-service
    participant Old as ▶️ Old task (IP A)
    participant New as ▶️ New task (IP B)
    GA->>S: Use recipe edis:N+1
    S->>Old: Stop
    Old-->>S: Stopped
    S->>New: Start (pull image, read secrets)
    New->>New: Health check /api/health
    New-->>S: Healthy ✅
    S-->>GA: Service is stable
    Note over New: The app is now at a NEW public IP
```

### What happens when a task starts

```mermaid
flowchart LR
    A["Fargate finds space"] --> B["Gives it a network card<br/>+ public IP"]
    B --> C["Pulls image<br/>from ECR"]
    C --> D["Reads keys<br/>from edis/prod"]
    D --> E["Starts uvicorn<br/>on port 8080"]
    E --> F["Health check<br/>/api/health"]
    F -- ok --> G["✅ RUNNING"]
    F -- "fails 3 times" --> H["🔁 Replace task"]
```

## Things to know

- **No disk is attached.** Accounts, chats and uploaded files live inside the container. When the task is replaced, they are **gone**. Fine for a demo.
- **No HTTPS.** The link is `http://<ip>:8080`.
- **Fargate is the part that costs money** while it runs. Set desired tasks to 0 when you are done.

## Common mistakes

| Mistake | What you see |
| --- | --- |
| AZ rebalancing left on | "max running tasks value must be greater than 100" |
| Public IP off | Task runs but has no address you can open |
| Wrong security group | Page never loads |
| Secret ARN wrong in task definition | Task stops at start: `ResourceInitializationError` |
