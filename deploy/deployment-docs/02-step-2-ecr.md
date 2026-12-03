# Step 2. ECR (the shelf for your app)

[Back to start](README.md) · Previous: [Step 1. IAM](01-step-1-iam.md) · Next: [Step 3. Secrets, logs and network](03-step-3-secrets-logs-network.md)

## First: what is a Docker image?

Your app needs Python 3.12, many libraries and your code. Setting that up by hand on every server is slow and breaks easily.

**Docker** packs all of it into one sealed box called an **image**.
- The box runs the same way on your laptop, on GitHub, and on AWS.
- When the box is running, we call it a **container**.

```mermaid
flowchart LR
    Code["📄 Your code"] --> DF["📝 Dockerfile<br/>the packing list"]
    Py["🐍 Python 3.12"] --> DF
    Libs["📚 Libraries<br/>requirements.txt"] --> DF
    DF -- "docker build" --> Img["📦 Image<br/>one sealed box"]
    Img -- "docker run" --> Cont["▶️ Container<br/>the box, running"]
```

## What is ECR?

**ECR** means *Elastic Container Registry*.

It is a **private shelf** in AWS where you keep your boxes (images).
- GitHub **puts** boxes on the shelf.
- ECS **takes** boxes from the shelf to run them.

Our shelf is called **`edis`**. It is **private**: only people and roles with IAM permission can use it.

## Why do we need it?

ECS cannot reach into GitHub or your laptop to get the app. It needs a place inside AWS to pick it up from. ECR is that place.

ECR also keeps **old versions**, so you can see what was deployed and go back if needed.

## How we use it

Every deploy puts the same box on the shelf with **two labels (tags)**:

| Tag | Meaning |
| --- | --- |
| the commit ID (for example `e6e97aa...`) | "This exact version of the code." Never changes. |
| `latest` | "The newest one." Moves to each new box. |

```mermaid
flowchart LR
    GH["🤖 GitHub Actions"] -- "docker push<br/>tags: commit-id + latest" --> Shelf
    subgraph Shelf["📦 ECR repository: edis"]
        V1["box e6e97aa<br/>latest"]
        V2["box ec52307"]
        V3["box d46123d"]
    end
    Shelf -- "pull" --> ECS["⚙️ ECS Fargate"]
```

The full address of a box looks like this:

```
<ACCOUNT_ID>.dkr.ecr.eu-north-1.amazonaws.com/edis:latest
 └ your account   └ shelf type  └ region      └ shelf └ tag
```

## What happens if we skip it?

- GitHub has nowhere to put the box. The push fails with **"The repository with name 'edis' does not exist"**.
- ECS has nothing to run.

## Common mistakes

| Mistake | What you see |
| --- | --- |
| Shelf made in another region (not `eu-north-1`) | "repository does not exist" |
| GitHub role policy points to the wrong region or account | 403 Forbidden on push |
| Shelf is public | Anyone can download your app. Keep it **private**. |

## Remember

- Image = the sealed box. ECR = the shelf. ECS = the worker who runs the box.
- Deleting the shelf deletes all the boxes in it. We do that in [Step 7](07-step-7-cleanup.md).
