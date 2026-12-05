# Handoff: install and run EDIS (fastest way)

This file is for the next Claude (or developer) who needs to get the app running quickly.
Follow it exactly: the Python and uv versions matter.

## Versions used on this project

| Tool | Version | Notes |
| --- | --- | --- |
| Python | **3.12** (3.12.13 was used) | Do **not** use 3.11 or 3.13. The Dockerfile and CI use 3.12 too. |
| uv | **0.11.21** (what created the working venv) | Newer uv versions should also work. |
| OS | Windows 11 (PowerShell) | Commands for macOS/Linux are listed where they differ. |

## 1. Install uv

Pick one. To match the working setup, install version 0.11.21.

```powershell
# Windows, exact version (recommended)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/0.11.21/install.ps1 | iex"

# or: Windows via WinGet (installs the latest uv)
winget install --id=astral-sh.uv -e

# or: any OS via pip
python -m pip install uv==0.11.21
```

```sh
# macOS / Linux, exact version
curl -LsSf https://astral.sh/uv/0.11.21/install.sh | sh
```

Reopen the terminal, then check: `uv --version`

## 2. Create the environment and install requirements

Run from the project root (the folder that contains `requirements.txt`).

```powershell
uv python install 3.12
uv venv env --python 3.12
.\env\Scripts\Activate.ps1
uv pip install -r requirements.txt
```

macOS / Linux:

```sh
uv python install 3.12
uv venv env --python 3.12
source env/bin/activate
uv pip install -r requirements.txt
```

Notes:
- The environment folder is called `env` (any name works, but the README and `.dockerignore` expect `env`).
- **Do not use `--seed`** (the README mentions it). It only installs `pip` into the venv, and `uv pip install` does not need it.
- Always install with `uv pip install`, not plain `pip`, so installs stay fast and consistent with the Dockerfile and CI.
- Dev tools (pytest, flake8, bandit, pip-audit) are optional: `uv pip install -r requirements-dev.txt` (it already includes `requirements.txt`).

## 3. Configure `.env`

```powershell
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```

Open `.env` and fill in the keys for the providers you use. The default setup needs:

- `GROQ_API_KEY` (because `LLM_PROVIDER=groq`)
- `HF_TOKEN` (because `EMBEDDING_PROVIDER=huggingface`)

If you switch `LLM_PROVIDER` to `openai` or `google`, add `OPENAI_API_KEY` or `GOOGLE_API_KEY` instead. The app refuses to start if a required key is missing. Never commit `.env`.

Leave `APP_ENV` unset (it defaults to `development`). Setting `APP_ENV=production` forces `AUTH_MODE=jwt`, which disables the built-in sign-up and login pages.

## 4. Run the app

With the environment activated:

```powershell
python -m uvicorn app.main:app --host 127.0.0.1 --port 8080 --reload
```

Without activating, call the venv's Python directly:

```powershell
.\env\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8080 --reload
```

Open http://127.0.0.1:8080 and check http://127.0.0.1:8080/api/health. It should return `{"status":"ok","service":"document-portal-v2"}`.

Create an account on the sign-up page, then use the workspace. The first document chat can be slow, because the local reranker model downloads on first use.

## 5. Common problems

| Symptom | Cause and fix |
| --- | --- |
| `ModuleNotFoundError: No module named 'markdown'` (or any package) | You are using the global Python, not the venv. Activate `env` or call `.\env\Scripts\python.exe`. |
| `No module named 'email_validator'` | Requirements were not fully installed. Re-run `uv pip install -r requirements.txt`. |
| Startup error `GROQ_API_KEY required...` or `HF_TOKEN ... required` | Fill the key in `.env`. |
| Port 8080 already in use | Stop the other uvicorn, or use `--port 8090`. |
| Activation blocked in PowerShell | Use the direct `.\env\Scripts\python.exe` form, or run `Set-ExecutionPolicy -Scope Process Bypass`. |
| `--reload` restarts constantly | Data is written under `output/` inside the project. Drop `--reload`, or set `STORAGE_DIR` to a folder outside the project. |

## 6. Optional checks

```powershell
uv pip install -r requirements-dev.txt
$env:PYTHON_DOTENV_DISABLED = "1"
.\env\Scripts\python.exe -m pytest -q tests
.\env\Scripts\python.exe -m flake8 --select E9,F app data_downloading_script tests
```

## 7. Docker and CI

- The `Dockerfile` installs dependencies with uv (`uv pip install -r requirements.txt` on `python:3.12-slim-bookworm`).
- `.github/workflows/ci.yml` also uses uv (`astral-sh/setup-uv`) and runs lint, tests, security scans and a Docker build on every push.

## 8. AWS deployment (read this before touching AWS or the deploy files)

State as of **2026-12-05**. Region: **eu-north-1 (Stockholm)**, account `722751973687`. Everything is done by clicking in the AWS console (no CLI).

### 8.1 What exists and which guide to use

| File | What it is |
| --- | --- |
| `deploy/AWS_CONSOLE_SETUP_v2.md` | **The guide to show students.** Same steps as the original, but every AWS name ends in `-v2` (so nothing says "already exists"), plus a "Before you push" checklist. |
| `deploy/AWS_CONSOLE_SETUP.md` | The original guide (names without a suffix). Keep as the reference. |
| `deploy/CLEANUP_DEPLOYMENT.md` | Deletes everything. **Deleting IAM does not delete other resources**; delete each by hand, IAM last. Add the `-v2` suffix to names when cleaning up the v2 set. |
| `deploy/task-definition.json` | ECS task definition rendered by the CD workflow. **Currently holds the `-v1` values** (role `edis-task-execution-role-v1`, image `edis-v1`, secret `edis/prod-v1-...`). For a v2 run change role, image, both secret ARNs and the log group to `-v2`. The log-group line (`awslogs-group`) was still `/ecs/edis` at last check: it must match an existing log group. Family and container name stay `edis`. |
| `.github/workflows/ci.yml` / `deploy.yml` | CI (lint, tests, security, docker build) then CD (OIDC login, build, push to ECR, deploy to ECS). CD runs only after CI succeeds (`workflow_run`) or by hand. |
| `videos/01 app demos/`, `videos/02 deployment demos/` | Demo videos: app features; then LLMOps explainer, live AWS walkthrough, and AWS cleanup. |

```
git push to main
  -> Python CI (ci.yml): lint, tests, security scan, docker build
  -> Deploy to AWS ECS (deploy.yml): only if CI passed
       -> OIDC sign-in to AWS (no stored keys), build image, push to ECR
       -> ECS Fargate runs it (one task, public IP, no load balancer)
  Secrets (GROQ_API_KEY, HF_TOKEN) -> Secrets Manager;  logs -> CloudWatch
```

Deployment history, so you are not surprised: the first (unsuffixed) set was deployed, demoed and **fully deleted** (the old secret `edis/prod` stays reserved for 7 days after deletion, which is why the `-v1`/`-v2` names exist). The user then deployed the `-v1` set by hand and it ran healthy (app reached at `http://<task-public-ip>:8080`, the IP changes on every redeploy). The workflow "Deploy to AWS ECS" was **disabled in GitHub** during cleanup; re-enable it (Actions tab) before expecting CD to run.

### 8.2 Things that went wrong once (all are in the guide's troubleshooting table)

1. **"Not authorized to perform sts:AssumeRoleWithWebIdentity"**: the role trust policy `sub` must include the owner and repo **ID numbers**: `repo:d-hackmt@113240252/mordern-route-batch-Enterprise-document-intelligent-system@1477315855:*` (look them up beforehand at `https://api.github.com/repos/OWNER/REPO`; the guide explains how). The AWS wizard writes the name without numbers, which does not match.
2. **403 on the ECR push / secret access denied**: IAM policy ARNs had the wrong region. Region must be `eu-north-1` everywhere.
3. **"unable to pull secrets or registry auth ... ecr:GetAuthorizationToken"**: the execution role was missing the AWS managed policy `AmazonECSTaskExecutionRolePolicy`. The role needs **two** policies: that one and the inline secret-read policy.
4. **Secret `valueFrom` must start with `arn:`**, otherwise ECS reports a Systems Manager error.
5. **Service form**: turn **Availability Zone rebalancing OFF**, or Max running tasks must be above 100.
6. **Log group must exist** and match `awslogs-group` in the task definition, or the task will not start.
7. **`/docs` returned 500 on AWS** because the Dockerfile did not copy `README.md` (the page renders it). Fixed: `COPY README.md ./README.md`.
8. **PC clock**: the user's PC drifted about 5.7 minutes ahead of AWS and many AWS pages failed with "Signature not yet current" (IAM, CloudWatch). Sync the clock first (Windows: Settings > Time & language > Date & time > Sync now). A check script is simple: compare the `Date` header of `https://sts.eu-north-1.amazonaws.com` with local UTC; it must be within a few seconds.

### 8.3 App facts that matter for the deployment

1. Keep `APP_ENV=development`, or the login pages stop working.
2. One task, **no disk volume**: accounts, chats and uploads are erased on every restart or redeploy. Fine for a class demo.
3. No load balancer, plain `http` on port 8080.
4. `.env` is not in the image; keys come from Secrets Manager (`GROQ_API_KEY`, `HF_TOKEN`).
5. Everyone shares the one Groq key, so many students at once can hit its rate limit.
6. Cost is a few dollars at most (Fargate is not in the free allowance). A $5 budget alert was recommended in Step 0 of the guide. Always run the cleanup guide after the class.
