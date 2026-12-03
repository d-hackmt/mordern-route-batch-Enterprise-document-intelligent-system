# Step 1. IAM (who is allowed to do what)

[Back to start](README.md) · Previous: [Step 0. Budget](00-step-0-budget.md) · Next: [Step 2. ECR](02-step-2-ecr.md)

## What is IAM?

**IAM** means *Identity and Access Management*.

Think of an office building:
- Every person gets an **ID card**.
- The card opens **only the doors** that person needs.
- The cleaner can open the store room, but not the safe.

IAM is the card system of AWS. It answers two questions:
1. **Who are you?** (identity)
2. **What are you allowed to do?** (permissions)

By default, nobody can do anything. You must give each permission on purpose.

## The words you need

| Word | Simple meaning |
| --- | --- |
| **User** | A person who logs in to AWS (you). |
| **Role** | An ID card that a *machine* can borrow for a short time. No password. |
| **Policy** | The list of doors the card opens. Written in JSON. |
| **Trust policy** | A rule on the role that says *who* may borrow the card. |
| **Identity provider (OIDC)** | A partner AWS trusts to say "this really is GitHub". |

## Why do we need IAM here?

Three different "people" touch AWS in this project. Each one needs its own card, with only the doors it needs.

```mermaid
flowchart TB
    subgraph Who["Who"]
        You["👩‍💻 You<br/>IAM user"]
        GH["🤖 GitHub Actions"]
        ECS["⚙️ ECS<br/>starting the app"]
    end
    subgraph Cards["ID card (role)"]
        Admin["🔑 Your user<br/>AdministratorAccess"]
        Deploy["🔑 edis-github-deploy"]
        Exec["🔑 edis-task-execution-role"]
    end
    subgraph Doors["Doors it opens"]
        All["Everything<br/>for setup by hand"]
        D1["Push image to ECR<br/>Update ECS service"]
        D2["Pull image from ECR<br/>Read secret edis/prod<br/>Write logs"]
    end
    You --> Admin --> All
    GH --> Deploy --> D1
    ECS --> Exec --> D2
```

## Part 1.1: your own user (not root)

When you create an AWS account, you get a **root** login. Root can do *everything*, including closing the account. If someone steals it, it is game over.

So we:
1. Turn on **MFA** (a code from your phone) for root.
2. Make a normal **IAM user** for daily work.
3. Put root away and never use it day to day.

```mermaid
flowchart LR
    Root["👑 Root login<br/>can do everything"] -- "add MFA, then put away" --> Safe["🗄️ Locked drawer"]
    Root -- "creates" --> User["👩‍💻 IAM user<br/>daily work"]
    User --> Work["All the steps below"]
```

**If you skip this:** you work as root every day. One leaked password = someone owns your whole account and your bank card.

## Part 1.2: the ECS role (`edis-task-execution-role`)

When ECS starts your app, *before* your code runs, ECS itself must:
- download the image from ECR,
- read your API keys from Secrets Manager,
- send logs to CloudWatch.

ECS borrows this role to do that.

We gave it two things:
- **AmazonECSTaskExecutionRolePolicy** (ready-made by AWS): pull images and write logs.
- **edis-read-secret** (we wrote it): read *only* the `edis/prod` secret, *only* in `eu-north-1`.

```mermaid
sequenceDiagram
    participant ECS as ⚙️ ECS
    participant IAM as 🔑 IAM
    participant ECR as 📦 ECR
    participant SM as 🔒 Secrets Manager
    participant CW as 📒 CloudWatch
    ECS->>IAM: I want to use edis-task-execution-role
    IAM-->>ECS: OK, here is a short-lived pass
    ECS->>ECR: Give me the edis image
    ECR-->>ECS: Here it is
    ECS->>SM: Give me GROQ_API_KEY and HF_TOKEN
    SM-->>ECS: Here they are
    ECS->>CW: Start writing logs to /ecs/edis
```

**If you skip this:** the app never starts. ECS shows `ResourceInitializationError` or `AccessDeniedException ... secretsmanager:GetSecretValue`.

## Part 1.3: the GitHub role (`edis-github-deploy`)

GitHub Actions needs to put the new image on the shelf and tell ECS to use it. How does AWS know the request really comes from **our** repo?

**The old way:** make an AWS access key and paste it into GitHub. If it leaks, anyone can use it, forever.

**Our way (OIDC):** no stored key at all.
1. GitHub gives each run a signed note: "I am repo X, branch main".
2. AWS checks the signature with GitHub (the **identity provider**).
3. AWS checks the **trust policy**: is this the repo we allow?
4. If yes, AWS gives a pass that **expires in about an hour**.

```mermaid
sequenceDiagram
    participant Run as 🤖 GitHub Actions run
    participant GHO as 🐙 GitHub OIDC
    participant STS as 🔑 AWS STS / IAM
    participant ECR as 📦 ECR
    Run->>GHO: Give me a signed note
    GHO-->>Run: Note: repo d-hackmt/..., branch main
    Run->>STS: Here is my note. Let me use edis-github-deploy
    STS->>STS: Signature OK? Repo matches trust policy?
    STS-->>Run: Yes. Pass valid for about 1 hour
    Run->>ECR: Push the image (with the pass)
```

### Part B2: the trust policy fix

The AWS wizard writes the repo name like `repo:owner/repo:...`.
This GitHub account sends it **with ID numbers**: `repo:owner@113240252/repo@1477315855:...`.
The names do not match, so AWS says **"Not authorized to perform sts:AssumeRoleWithWebIdentity"**.

We fixed it by writing the exact form GitHub sends, ending with `:*`, under `StringLike` (because `*` only works there).

```mermaid
flowchart LR
    Note["Note from GitHub<br/>repo:owner@ID/repo@ID:ref:main"] --> Cmp{"Matches the<br/>trust policy?"}
    Cmp -- "old rule<br/>repo:owner/repo" --> No["❌ Not authorized"]
    Cmp -- "fixed rule<br/>repo:owner@ID/repo@ID:*" --> Yes["✅ Pass given"]
```

### Part C: what the GitHub role may do

| Allowed | Why |
| --- | --- |
| `ecr:GetAuthorizationToken` | Log in to the shelf |
| `ecr:...Upload...`, `ecr:PutImage` | Put the box on the `edis` shelf only |
| `ecs:RegisterTaskDefinition`, `ecs:UpdateService`, `ecs:Describe...` | Tell ECS "use the new box" |
| `iam:PassRole` (only `edis-task-execution-role`, only to ECS) | Hand the ECS card to ECS when it registers the new recipe |

It **cannot** delete things, read secrets, or touch anything else. This is called **least privilege**: give only what is needed.

**If you skip Part C:** sign-in works, but the push fails with **403 Forbidden**.

## Summary

```mermaid
flowchart LR
    IAM["🔑 IAM"] --> U["👩‍💻 Your user<br/>no root"]
    IAM --> R1["🔑 edis-task-execution-role<br/>for ECS"]
    IAM --> R2["🔑 edis-github-deploy<br/>for GitHub, via OIDC"]
```

- IAM is global. It has no region.
- Roles have no password. They give short passes.
- Give each role only the doors it needs.
