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

## 8. Before deploying to AWS

CI passing does not cover these. They apply to an ECS Fargate deployment:

1. Keep `APP_ENV=development` (see step 3), or the login pages stop working.
2. Accounts, chats, reports and the vector index live on local disk (`/app/output`). Use an EFS volume mounted there and run **exactly one task**.
3. Behind a load balancer, start uvicorn with `--forwarded-allow-ips="*"` (or set `FORWARDED_ALLOW_IPS`). Otherwise cookies miss the `Secure` flag and all users share one rate-limit bucket.
4. `.env` is not inside the image. Provide `GROQ_API_KEY`, `HF_TOKEN` and the other keys through Secrets Manager or task environment variables.
5. Set the load balancer health check to `/api/health` on port 8080.
