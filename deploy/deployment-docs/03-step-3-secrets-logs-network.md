# Step 3. Secrets, logs and network

[Back to start](README.md) · Previous: [Step 2. ECR](02-step-2-ecr.md) · Next: [Step 4. GitHub Actions](04-step-4-github-actions.md)

This step builds three small things the app needs **before** it can start:

```mermaid
flowchart LR
    App["⚙️ EDIS app<br/>on ECS"]
    SM["🔒 Secrets Manager<br/>the safe"] -- "API keys" --> App
    App -- "logs" --> CW["📒 CloudWatch Logs<br/>the diary"]
    Users["🌍 Visitors"] -- "port 8080" --> SG["🚪 Security group<br/>the door"] --> App
```

---

## 3.1 Secrets Manager (the safe)

### What is it?

A **safe** in AWS for passwords and API keys.
We keep two keys in one secret called **`edis/prod`**:

| Key | Used for |
| --- | --- |
| `GROQ_API_KEY` | Talking to the LLM (chat, analysis, compare) |
| `HF_TOKEN` | Making embeddings (turning text into numbers for search) |

### Why not put the keys in the code or the image?

- Code is on GitHub. Anyone who sees the repo sees the keys.
- The image sits on the shelf. Anyone who can pull it can open it.
- `.env` is on your laptop only. It is **not** in the image (see `.dockerignore`).

So the keys live in the safe, and ECS hands them to the app **only when it starts**.

```mermaid
sequenceDiagram
    participant ECS as ⚙️ ECS
    participant SM as 🔒 Secrets Manager
    participant App as 🐍 EDIS container
    ECS->>SM: Read edis/prod (using edis-task-execution-role)
    SM-->>ECS: GROQ_API_KEY, HF_TOKEN
    ECS->>App: Start, with keys as environment variables
    App->>App: Reads os.environ["GROQ_API_KEY"]
```

The task definition says *where* the key is, not the key itself:

```json
{ "name": "GROQ_API_KEY",
  "valueFrom": "arn:aws:secretsmanager:eu-north-1:<ACCOUNT_ID>:secret:edis/prod-XXXXXX:GROQ_API_KEY::" }
```

### What happens if we skip it?

The app starts with no keys. EDIS refuses to start: `GROQ_API_KEY required`. The task keeps stopping.

### Common mistakes

| Mistake | What you see |
| --- | --- |
| `valueFrom` does not start with `arn:` | "Systems Manager parameter name ... is invalid" |
| ECS role cannot read the secret | `AccessDeniedException ... secretsmanager:GetSecretValue` |
| Secret is in another region | Same access error |

---

## 3.2 CloudWatch Logs (the diary)

### What is it?

On your laptop, you see the app's messages in the terminal.
On AWS there is no terminal. **CloudWatch Logs** is where those messages go, like a diary you can read later.

We made one **log group** (one diary) called **`/ecs/edis`**, kept for **1 week**.
Each run of the app writes its own **log stream** (one page set) inside it.

```mermaid
flowchart LR
    App["🐍 EDIS container<br/>prints a line"] -- "awslogs driver" --> G
    subgraph G["📒 Log group /ecs/edis"]
        S1["stream: ecs/edis/task-1"]
        S2["stream: ecs/edis/task-2"]
    end
    G --> You["👩‍💻 You read it<br/>in the console"]
```

### Why do we need it?

When something breaks on AWS, the log is the **only** way to know why. For example: wrong API key, model error, crash at start.

### What happens if we skip it?

ECS is told to write to `/ecs/edis`. If that group does not exist, the task can fail to start. And even if it starts, you are blind when something breaks.

---

## 3.3 Security group (the door)

### What is it?

A **security group** is a firewall: a list of doors that are open.
By default **all doors are closed** for incoming visitors.

We made **`edis-app-sg`** with one open door:

| Type | Port | From |
| --- | --- | --- |
| Custom TCP | **8080** | Anywhere (0.0.0.0/0) |

Port **8080** is where uvicorn listens inside the container.

```mermaid
flowchart LR
    V["🌍 Visitor<br/>http://IP:8080"] --> SG{"🚪 edis-app-sg<br/>port 8080 open?"}
    SG -- "8080: yes" --> App["⚙️ EDIS app"]
    Bad["🕵️ Visitor on port 22, 5432, ..."] --> SG
    SG -- "other ports: no" --> X["⛔ Blocked"]
```

### What happens if we skip it?

The app runs fine, but nobody can open it. The browser just spins and times out.

### Good to know

- "Anywhere" is fine for a short class demo. For a real product you would put a **load balancer** with **HTTPS** in front, and only open the door to the load balancer.
- The door lets traffic **in**. Traffic **out** (the app calling Groq and Hugging Face) is allowed by default.
