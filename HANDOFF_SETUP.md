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

## 8. AWS deployment (already done once)

The app runs on AWS in region **eu-north-1 (Stockholm)**. The full click-by-click guide is [deploy/AWS_CONSOLE_SETUP.md](deploy/AWS_CONSOLE_SETUP.md). The short version:

```
git push to main
  -> Python CI (.github/workflows/ci.yml): lint, tests, security scan, docker build
  -> Deploy to AWS ECS (.github/workflows/deploy.yml): starts only if CI passed
       -> signs in to AWS with OIDC (no stored keys)
       -> builds the image and pushes it to ECR (repo: edis)
       -> ECS Fargate runs it (cluster: edis-cluster, service: edis-service)
  Secrets (GROQ_API_KEY, HF_TOKEN) -> AWS Secrets Manager (edis/prod)
  Logs -> CloudWatch log group /ecs/edis
```

Things to know:

1. Keep `APP_ENV=development`, or the login pages stop working.
2. There is **one task and no disk volume**. Accounts, chats and uploaded files are erased whenever the task restarts or is redeployed. This is fine for a one-time class demo.
3. There is no load balancer. The app is reached at `http://<task-public-ip>:8080`, and the IP changes after every deploy.
4. `.env` is not in the image. The keys come from Secrets Manager. The task definition lives in `deploy/task-definition.json`.
5. The GitHub role trust policy needs the owner and repo **ID numbers** in its `sub` line (see Part B2 in the AWS guide). For this repo: owner ID `113240252`, repo ID `1477315855`, so the line is `repo:d-hackmt@113240252/mordern-route-batch-Enterprise-document-intelligent-system@1477315855:*`. Without the numbers the sign-in fails with "Not authorized".
6. Every IAM policy, the ECR repo, the secret and the log group must be in the **same region** as `AWS_REGION` in `deploy.yml`.
7. After the class, delete everything using Step 7 of the AWS guide.
