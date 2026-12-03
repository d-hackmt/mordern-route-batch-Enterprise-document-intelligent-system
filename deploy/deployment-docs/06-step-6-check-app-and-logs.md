# Step 6. Open the app and read its logs

[Back to start](README.md) · Previous: [Step 5. ECS Fargate](05-step-5-ecs-fargate.md) · Next: [Step 7. Cleanup](07-step-7-cleanup.md)

## What do we do here?

We check that everything from Steps 1 to 5 works together:
1. Find the **public IP** of the running task.
2. Call the **health check**.
3. Use the app for real.
4. Read the **logs**.

## How a visitor reaches the app

```mermaid
flowchart LR
    B["🌍 Browser<br/>http://IP:8080"] --> I["☁️ Internet"]
    I --> SG["🚪 edis-app-sg<br/>port 8080"]
    SG --> T["▶️ ECS task<br/>public IP"]
    T --> U["🐍 uvicorn<br/>FastAPI app"]
    U --> G["🧠 Groq LLM"]
    U --> H["🔢 Hugging Face<br/>embeddings"]
    U --> L["📒 CloudWatch<br/>/ecs/edis"]
```

## Step by step

```mermaid
flowchart TB
    A["ECS → edis-cluster → edis-service<br/>→ Tasks → click the task"] --> B["Copy the Public IP"]
    B --> C["Open http://IP:8080/api/health"]
    C --> D{"Shows status ok?"}
    D -- yes --> E["Open http://IP:8080<br/>sign up, upload, ask"]
    D -- no --> F["Read the logs<br/>CloudWatch → /ecs/edis"]
    E --> G{"Chat works?"}
    G -- yes --> Done["🎉 Live"]
    G -- no --> F
```

**Health check answer you want:**

```json
{"status": "ok", "service": "document-portal-v2"}
```

## Why look at logs?

The app on AWS has no screen. The **logs are the only way** to see what it is doing and why something failed.

Two places to read them:
- **CloudWatch → Log groups → `/ecs/edis`** → newest log stream.
- **ECS → task → Logs tab** (same lines, quicker to reach).

## What the logs can tell you

| You see in the log | Meaning |
| --- | --- |
| `app_started` ... "ready to accept requests" | The app started fine. |
| `GROQ_API_KEY required` | The secret is missing or empty. |
| `Invalid API Key` / `AuthenticationError` | The key in `edis/prod` is wrong or expired. |
| `402` from Hugging Face | Embedding credits are used up. |
| Nothing at all | The task never started. Look at the task's **Stopped reason** instead. |

## Good to know

- **The IP changes after every deploy.** Always copy the new one.
- **The first answer is slow.** A small AI model downloads the first time.
- **If CloudWatch shows "Signature not yet current"**, your computer clock is wrong. Sync it in Windows settings.
- From now on, **every push to `main` that passes CI goes live by itself.**
