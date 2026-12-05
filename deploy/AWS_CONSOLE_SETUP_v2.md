# Put EDIS on AWS: simple step-by-step (v2 names)

> **This is a copy of [AWS_CONSOLE_SETUP.md](AWS_CONSOLE_SETUP.md) with every AWS name ending in `-v2`.**
> Use it when you deploy a second time. The names are different from the first deployment, so AWS never says "already exists".
> A deleted secret keeps its name reserved for 7 days. With `-v2` names you do not have to wait.
> Next time you need a fresh set, copy this file again and use `-v3`.

### Names that changed (type them exactly)

| Thing | Old name | **Name to use now** |
| --- | --- | --- |
| ECR repository | `edis` | `edis-v2` |
| Secret | `edis/prod` | `edis/prod-v2` |
| Log group | `/ecs/edis` | `/ecs/edis-v2` |
| Security group | `edis-app-sg` | `edis-app-sg-v2` |
| ECS execution role | `edis-task-execution-role` | `edis-task-execution-role-v2` |
| GitHub role | `edis-github-deploy` | `edis-github-deploy-v2` |
| ECS cluster | `edis-cluster` | `edis-cluster-v2` |
| ECS service | `edis-service` | `edis-service-v2` |
| Inline policies | `edis-read-secret`, `edis-deploy-policy` | `edis-read-secret-v2`, `edis-deploy-policy-v2` |

**These names do NOT change** (the workflow expects them): the container name `edis` and the task definition family `edis` inside `deploy/task-definition.json`.

### Also change these lines in `deploy/task-definition.json` (Step 4.1)

| Line | Change to |
| --- | --- |
| `"executionRoleArn"` | `arn:aws:iam::<ACCOUNT_ID>:role/edis-task-execution-role-v2` |
| `"image"` | `<ACCOUNT_ID>.dkr.ecr.eu-north-1.amazonaws.com/edis-v2:latest` |
| both `"valueFrom"` | your **new** secret ARN (starts with `arn:aws:secretsmanager:eu-north-1:`, name `edis/prod-v2-XXXXXX`) |
| `"awslogs-group"` | `/ecs/edis-v2` |

And in GitHub variables: `ECR_REPOSITORY` = `edis-v2`, `ECS_CLUSTER` = `edis-cluster-v2`, `ECS_SERVICE` = `edis-service-v2`, `AWS_ROLE_ARN` = the new role ARN. If you disabled the workflow, enable it again: Actions -> Deploy to AWS ECS -> **Enable workflow**.

**Cleanup later:** [CLEANUP_DEPLOYMENT.md](CLEANUP_DEPLOYMENT.md) lists the old names. When you follow it for this copy, add `-v2` to each name (for example the cluster is `edis-cluster-v2`).

**Before you start:** sync your PC clock (Settings -> Time & language -> Date & time -> **Sync now**). If it is more than 5 minutes off, many AWS pages fail with "Signature not yet current".

---

Follow the steps in order. Do not skip any. Everything is done by clicking in the AWS website (console).

**Always use region: Europe (Stockholm) `eu-north-1`.**
Look at the top right of the AWS page. If it shows another region, change it before you do anything.

## The plan in one picture

```
Step 1  IAM      -> permissions
Step 2  ECR      -> a shelf to keep your app (Docker image)
Step 3  Secrets  -> your API keys, kept safe
Step 4  GitHub   -> GitHub puts the app on the shelf
Step 5  ECS      -> AWS runs the app (Fargate)
Step 6  Check    -> open the app, watch the logs
Step 7  Delete   -> remove everything after the class
```

## Names to use (type them exactly)

| Thing | Name |
| --- | --- |
| ECR repository | `edis-v2` |
| Secret | `edis/prod-v2` |
| Log group | `/ecs/edis-v2` |
| Security group | `edis-app-sg-v2` |
| Execution role | `edis-task-execution-role-v2` |
| GitHub role | `edis-github-deploy-v2` |
| ECS cluster | `edis-cluster-v2` |
| ECS service | `edis-service-v2` |

**Write these down as you go.** You will need them later:
- Your 12-digit **Account ID** (click your name at the top right of AWS; it is shown there). In this guide it is written `<ACCOUNT_ID>`.
- The **secret ARN** (from Step 3).
- The **GitHub role ARN** (from Step 1.3).

---

## Step 0. Stop surprise bills (5 minutes)

1. Search **Budgets** in the AWS search bar and open **Billing and Cost Management -> Budgets**.
2. Click **Create budget**.
3. Choose **Monthly cost budget**. Set the amount to **5** (dollars). Put in your email. Click **Create**.

Now AWS will email you if costs go up.

---

## Step 1. IAM (permissions)

### 1.1 Make your own user (do not use the root login every day)

1. Click your name at the top right -> **Security credentials** -> **Assign MFA device**. Follow the screen (use an authenticator app).
2. Search **IAM** -> **Users** -> **Create user**.
3. Type a user name (any name). Tick **Provide user access to the AWS Management Console**. Choose **I want to create an IAM user**. Click **Next**.
4. Choose **Attach policies directly**. Search and tick **AdministratorAccess**. Click **Next** -> **Create user**.
5. Sign out. Sign in again with this new user. **Use this user for all steps below.**

### 1.2 Make the ECS role

This role lets AWS download your app, read your secret and write logs.

1. IAM -> **Roles** -> **Create role**.
2. Choose **AWS service**. Under "Use case" pick **Elastic Container Service**, then choose **Elastic Container Service Task**. Click **Next**.
3. Search and tick **AmazonECSTaskExecutionRolePolicy** (**do not skip this**: without it ECS cannot pull the image or write logs). Click **Next**.
4. Role name: `edis-task-execution-role-v2`. Click **Create role**.
5. Open the role you just made. Click **Add permissions** -> **Create inline policy**.
6. Click the **JSON** tab. Delete what is there. Paste this (change `<ACCOUNT_ID>` to your number):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:eu-north-1:<ACCOUNT_ID>:secret:edis/prod-v2-*"
    }
  ]
}
```

7. Click **Next**. Name: `edis-read-secret-v2`. Click **Create policy**.

### 1.3 Make the GitHub role

This lets GitHub put your app on AWS. No password or key is needed.

> **Do this first (10 seconds):** get your GitHub **owner ID** and **repo ID** now, before you create the role. Open `https://api.github.com/repos/OWNER/REPO_NAME` in your browser, copy the top `"id"` (repo ID) and the `"id"` inside `"owner"` (owner ID), and write them down. You need them in Part B2. Details are in the section "How to find your own two numbers" below.

**This project's values (already looked up, use these):**

| What | Value |
| --- | --- |
| GitHub owner | `d-hackmt` |
| Owner ID | `113240252` |
| Repository | `mordern-route-batch-Enterprise-document-intelligent-system` |
| Repo ID | `1477315855` |
| Full `sub` line | `repo:d-hackmt@113240252/mordern-route-batch-Enterprise-document-intelligent-system@1477315855:*` |

If you use a different GitHub account or repo, look up your own numbers with the link above.

**Part A: add GitHub as a trusted sign-in**
1. IAM -> **Identity providers** -> **Add provider**.
2. Provider type: **OpenID Connect**.
3. Provider URL: `https://token.actions.githubusercontent.com` . Click **Get thumbprint**.
4. Audience: `sts.amazonaws.com` . Click **Add provider**.

**Part B: make the role**
1. IAM -> **Roles** -> **Create role**.
2. Choose **Web identity**.
3. Identity provider: `token.actions.githubusercontent.com`. Audience: `sts.amazonaws.com`.
4. GitHub organization: `d-hackmt`
5. GitHub repository: `mordern-route-batch-Enterprise-document-intelligent-system`
6. GitHub branch: `main`
7. Click **Next**. Do not tick any policy. Click **Next**.
8. Role name: `edis-github-deploy-v2`. Click **Create role**.

**Part B2: set the trust policy with your two ID numbers (do not skip)**

The wizard writes the repo name without ID numbers, but GitHub sends it with them, so AWS would refuse the sign-in. Use the two numbers you wrote down. Do this once:

1. Open the role `edis-github-deploy-v2` -> **Trust relationships** tab -> **Edit trust policy**.
2. Find the line that starts with `"token.actions.githubusercontent.com:sub"`.
3. Replace that whole line with this (keep the comma rules as they were):

```json
"token.actions.githubusercontent.com:sub": "repo:d-hackmt@113240252/mordern-route-batch-Enterprise-document-intelligent-system@1477315855:*"
```

4. If the line sits under `"StringEquals"`, leave it there but make sure the value ends with `:*` **and** move the line under `"StringLike"` (a `*` only works in `StringLike`). The final policy looks like this:

```json
"Condition": {
  "StringEquals": {
    "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
  },
  "StringLike": {
    "token.actions.githubusercontent.com:sub": "repo:d-hackmt@113240252/mordern-route-batch-Enterprise-document-intelligent-system@1477315855:*"
  }
}
```

5. Click **Update policy**.

**How to find your own two numbers (owner ID and repo ID)**

The `sub` line always looks like this. Replace the 3 parts in capital letters with your own:

```
repo:OWNER@OWNER_ID/REPO_NAME@REPO_ID:*
```

- `OWNER` = your GitHub username or organization name (the first part of your repo URL).
- `REPO_NAME` = the repository name (the second part of the URL).
- `OWNER_ID` and `REPO_ID` = two numbers. GitHub gives each user and each repo a number. Find them like this:

**Method 1: in the browser (easiest, for a public repo). Do this before you create the role.**
1. Open `https://api.github.com/repos/OWNER/REPO_NAME` (type your own names). Example: `https://api.github.com/repos/d-hackmt/mordern-route-batch-Enterprise-document-intelligent-system`
2. You see a page of text. Near the top find the line `"id": 1477315855,` . That is the **REPO_ID**.
3. A few lines below, inside `"owner": { ... }`, find `"id": 113240252,` . That is the **OWNER_ID**.
4. Do not mix them up: the first `"id"` (at the very top, outside `owner`) is the repo, the one inside `owner` is the owner.

**Method 2: if the repo is private** (the page above shows "Not Found"). Install the GitHub CLI (`gh`), run `gh auth login`, then:
```
gh api repos/OWNER/REPO_NAME --jq "{repo_id: .id, owner_id: .owner.id}"
```

**Why is this needed?** The AWS wizard writes the old form `repo:OWNER/REPO_NAME:...` without the numbers. GitHub now sends the form with the numbers, so the two do not match and AWS says "Not authorized to perform sts:AssumeRoleWithWebIdentity". If you see that error, this is almost always the reason.

For this project the numbers are `113240252` (owner `d-hackmt`) and `1477315855` (repo).

**Part C: give it permissions**
1. Open the role `edis-github-deploy-v2`. Click **Add permissions** -> **Create inline policy** -> **JSON** tab.
2. Delete what is there. Paste this (change `<ACCOUNT_ID>` in **two** places):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ecr:GetAuthorizationToken",
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "ecr:BatchCheckLayerAvailability",
        "ecr:BatchGetImage",
        "ecr:GetDownloadUrlForLayer",
        "ecr:InitiateLayerUpload",
        "ecr:UploadLayerPart",
        "ecr:CompleteLayerUpload",
        "ecr:PutImage"
      ],
      "Resource": "arn:aws:ecr:eu-north-1:<ACCOUNT_ID>:repository/edis-v2"
    },
    {
      "Effect": "Allow",
      "Action": [
        "ecs:DescribeServices",
        "ecs:DescribeTaskDefinition",
        "ecs:RegisterTaskDefinition",
        "ecs:UpdateService",
        "ecs:DescribeTasks",
        "ecs:ListTasks"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": "arn:aws:iam::<ACCOUNT_ID>:role/edis-task-execution-role-v2",
      "Condition": { "StringEquals": { "iam:PassedToService": "ecs-tasks.amazonaws.com" } }
    }
  ]
}
```

3. Click **Next**. Name: `edis-deploy-policy-v2`. Click **Create policy**.
4. At the top of the role page, **copy the ARN** (it starts with `arn:aws:iam::`). Save it. This is your **GitHub role ARN**.

---

## Step 2. ECR (the shelf for your app)

1. Search **ECR** -> **Repositories** -> **Create repository**.
2. Visibility: **Private**. Name: `edis-v2`.
3. Click **Create**.

---

## Step 3. Secrets, logs and network

### 3.1 Save your API keys

1. Check the region (top right) says **Stockholm eu-north-1**. Search **Secrets Manager** -> **Store a new secret**.
2. Secret type: **Other type of secret**.
3. Add two rows (click **Add row** for the second):

| Key | Value |
| --- | --- |
| `GROQ_API_KEY` | paste your Groq key |
| `HF_TOKEN` | paste your Hugging Face token |

4. Click **Next**. Secret name: `edis/prod-v2`. Click **Next**, then **Next**, then **Store**.
5. Click the secret `edis/prod-v2` in the list. **Copy the Secret ARN.** It looks like
   `arn:aws:secretsmanager:eu-north-1:123456789012:secret:edis/prod-v2-AbC123`. Save it. This is your **secret ARN**.

### 3.2 Make the log folder

1. Search **CloudWatch** -> **Logs** -> **Log groups** -> **Create log group**.
2. Name: `/ecs/edis-v2` . Retention: **1 week**. Click **Create**.

### 3.3 Open the door (port 8080)

1. Search **EC2** -> left menu **Security Groups** -> **Create security group**.
2. Name: `edis-app-sg-v2`. Description: `EDIS app`. VPC: leave the default one.
3. Under **Inbound rules** click **Add rule**:
   - Type: **Custom TCP**
   - Port range: **8080**
   - Source: **Anywhere-IPv4**
4. Click **Create security group**.

---

## Step 4. Put your app on the shelf (GitHub)

### Before you push: check this list (v2 names)

Do not push until every line is ticked. Most deployment errors come from one of these.

**1. The file `deploy/task-definition.json` has the v2 names**
- [ ] `"executionRoleArn"` ends with `role/edis-task-execution-role-v2`
- [ ] `"image"` is `<ACCOUNT_ID>.dkr.ecr.eu-north-1.amazonaws.com/edis-v2:latest`
- [ ] **Both** `"valueFrom"` lines are your real secret ARN: starts with `arn:aws:secretsmanager:eu-north-1:`, name is `edis/prod-v2-XXXXXX`, then `:GROQ_API_KEY::` or `:HF_TOKEN::`
- [ ] `"awslogs-group"` is `/ecs/edis-v2` and `"awslogs-region"` is `eu-north-1`
- [ ] `"family"` and the container `"name"` are still `edis` (do not change these)

**2. These exist in AWS (region Stockholm `eu-north-1`)**
- [ ] ECR repository `edis-v2`
- [ ] Secret `edis/prod-v2` with exactly two keys: `GROQ_API_KEY` and `HF_TOKEN`
- [ ] CloudWatch log group `/ecs/edis-v2` (if it is missing, the task cannot start)
- [ ] Security group `edis-app-sg-v2` with inbound **TCP 8080** from Anywhere-IPv4
- [ ] Role `edis-task-execution-role-v2` has **2 policies**: `AmazonECSTaskExecutionRolePolicy` and `edis-read-secret-v2`
- [ ] Role `edis-github-deploy-v2` has the policy `edis-deploy-policy-v2` and a trust policy whose `sub` line has your owner ID and repo ID
- [ ] GitHub identity provider `token.actions.githubusercontent.com` exists in IAM

**3. GitHub and your computer**
- [ ] 4 GitHub variables are set: `AWS_ROLE_ARN`, `ECR_REPOSITORY` = `edis-v2`, `ECS_CLUSTER` = `edis-cluster-v2`, `ECS_SERVICE` = `edis-service-v2`
- [ ] The workflow "Deploy to AWS ECS" is **enabled** (Actions tab)
- [ ] Your PC clock is synced (Settings -> Time & language -> Date & time -> Sync now)

### 4.1 Fill in your numbers in the project

1. Open the file `deploy/task-definition.json` in the project.
2. Replace `<ACCOUNT_ID>` with your 12-digit number (it appears 3 times).
3. Replace `<SECRET_ARN>` with your secret ARN (it appears 2 times). **Copy the whole ARN. It must start with `arn:aws:secretsmanager:eu-north-1:`.** If the word `arn:` is missing at the start, ECS shows a Systems Manager error when you create the task definition. Remove the `<` and `>` brackets too.
4. Save. Then commit and push to GitHub (include `deploy/` and `.github/workflows/deploy.yml`).

### 4.2 Tell GitHub your settings

1. Open your repo on GitHub -> **Settings** -> **Secrets and variables** -> **Actions**.
2. Click the **Variables** tab -> **New repository variable**. Add these four, one by one:

| Name | Value |
| --- | --- |
| `AWS_ROLE_ARN` | your GitHub role ARN (Step 1.3) |
| `ECR_REPOSITORY` | `edis-v2` |
| `ECS_CLUSTER` | `edis-cluster-v2` |
| `ECS_SERVICE` | `edis-service-v2` |

### 4.3 Run it once

1. On GitHub open the **Actions** tab.
2. Click **Deploy to AWS ECS** on the left. Click **Run workflow** -> **Run workflow**.
3. Wait until it finishes (about 5 to 10 minutes).
4. It will say "ECS service not found". **This is normal.** The app is now on the shelf.
5. Check: AWS -> ECR -> `edis-v2`. You should see an image with the tag `latest`.

---

## Step 5. ECS (Fargate runs your app)

### 5.1 Make the cluster

1. Search **ECS** -> **Clusters** -> **Create cluster**.
2. Name: `edis-cluster-v2`. Leave **AWS Fargate (serverless)** selected. Click **Create**.

### 5.2 Make the task definition (the recipe)

> Before you paste the JSON, run through the **"Before you push" list** in Step 4. The role, image, secret ARN and log group in the JSON must be the v2 names.

1. ECS -> **Task definitions** -> **Create new task definition** -> **Create new task definition with JSON**.
2. Delete what is in the box. Copy **everything** from your edited `deploy/task-definition.json` and paste it.
3. Click **Create**.

### 5.3 Make the service (keeps the app running)

1. ECS -> **Clusters** -> `edis-cluster-v2` -> **Services** tab -> **Create**.
2. Compute options: choose **Launch type**. Launch type: **FARGATE**.
3. Task definition family: **edis**. Revision: the latest.
4. Service name: `edis-service-v2`.
5. Desired tasks: **1**.
6. In **Service details**, find **Availability Zone rebalancing** and **turn it OFF**. If you leave it on, the next step shows a red error ("max running tasks value must be greater than 100").
7. Open **Deployment options**:
   - Minimum running tasks: **0**
   - Maximum running tasks: **100**
8. Open **Networking**:
   - Keep the default VPC and subnets.
   - Security group: remove the default one and choose **edis-app-sg-v2**.
   - Public IP: **Turned on**.
9. Do not add a load balancer. Click **Create**.
10. Wait 3 to 5 minutes until the service shows 1 task **Running**.

---

## Step 6. Open the app and watch the logs

1. ECS -> `edis-cluster-v2` -> `edis-service-v2` -> **Tasks** tab -> click the running task.
2. Find **Public IP** and copy it.
3. In your browser, open `http://<public-ip>:8080/api/health`. You should see `{"status":"ok", ...}`.
4. Open `http://<public-ip>:8080`. Create an account. Upload a document. Ask a question.
5. **See the logs:** CloudWatch -> **Log groups** -> `/ecs/edis-v2` -> click the newest log stream.
   (Or: on the task page, open the **Logs** tab.)

**From now on:** every push to `main` that passes the tests puts the new version on AWS by itself.

---

## Good to know

- **The IP changes after every deploy.** Copy the new one from the task page.
- **The link is `http`, not `https`.** This is fine for a short class. Do not enter real personal data.
- **Data is not kept.** If the app restarts or you deploy again, accounts and uploaded files are erased.
- **If AWS pages show "Signature not yet current"**, your computer clock is more than 5 minutes off. In Windows: Settings -> Time & language -> Date & time -> **Sync now**. Do this before you start, or some AWS pages (like CloudWatch log streams) will fail. The logs also show in ECS -> service -> **Logs** tab.
- **The very first push after the service exists** is the first time GitHub updates ECS for real (before that it only pushed the image). Watch the "Deploy to ECS" step on that run. The task is replaced, so the public IP changes.
- **First answer is slow.** The app downloads a small AI model the first time.
- **Everyone uses your Groq key.** Many students at once may hit Groq's limit. Test with a few first.

---

## Step 7. Delete everything (after the class)

**Full step-by-step guide: [CLEANUP_DEPLOYMENT.md](CLEANUP_DEPLOYMENT.md).** Short version below. Note: deleting IAM does **not** delete the other resources. Delete each one by hand, and delete IAM last.

1. **Stop the bill first:** ECS -> `edis-cluster-v2` -> `edis-service-v2` -> **Update** -> set desired tasks to **0** -> **Update**.
2. Then delete these (in any order):
   - ECS: delete the service, then the cluster. In **Task definitions**, deregister all `edis` versions.
   - ECR: delete the repository `edis-v2`.
   - Secrets Manager: delete `edis/prod-v2` (AWS waits 7 days, that is normal).
   - CloudWatch: delete the log group `/ecs/edis-v2`.
   - EC2: delete the security group `edis-app-sg-v2`.
   - IAM: delete both roles (`edis-task-execution-role-v2`, `edis-github-deploy-v2`) and the GitHub identity provider.
3. The next day, check Billing to confirm costs stopped.

---

## If something goes wrong

| Problem | What to do |
| --- | --- |
| GitHub workflow says "Not authorized to perform sts:AssumeRoleWithWebIdentity" | Almost always the `sub` line in the role's trust policy. GitHub sends `repo:<owner>@<owner-id>/<repo>@<repo-id>:ref:...` (with ID numbers), but the wizard writes it without the numbers. Do step **Part B2** in 1.3. Also check the `AWS_ROLE_ARN` variable is the full role ARN and is a **Variable**, not a Secret. |
| "403 Forbidden" when pushing the image (the image built fine) | The ECR line in the role's `edis-deploy-policy-v2` points to the wrong region or account. It must read `arn:aws:ecr:eu-north-1:<ACCOUNT_ID>:repository/edis-v2`. Fix it in IAM -> role `edis-github-deploy-v2` -> policy `edis-deploy-policy-v2`, then run the workflow again. Same check for `edis-read-secret-v2` (secret ARN region). |
| "The repository with name 'edis-v2' does not exist" when pushing the image | The ECR repo is missing, or it was created in a different region than `AWS_REGION` in `deploy.yml`. Create `edis-v2` in the same region (eu-north-1). |
| Task keeps stopping | ECS -> task -> **Logs** tab, and the "Stopped reason". Most often the secret ARN in the task definition is wrong. |
| "ResourceInitializationError ... AccessDeniedException ... not authorized to perform secretsmanager:GetSecretValue" | The role `edis-task-execution-role-v2` cannot read the secret. Open its policy `edis-read-secret-v2` and check the Resource line says `eu-north-1` (not another region) and your real 12-digit account number. Save, then ECS -> service -> **Update** -> tick **Force new deployment**. |
| "The Systems Manager parameter name specified for secret ... is invalid" when creating the task definition | The `valueFrom` lines in the JSON do not start with `arn:`. Each must look like `arn:aws:secretsmanager:eu-north-1:<ACCOUNT_ID>:secret:edis/prod-v2-XXXXXX:GROQ_API_KEY::`. |
| "The max running tasks value must be greater than 100 when Availability Zone rebalancing is turned on" | Turn **Availability Zone rebalancing OFF** in the service form (Step 5.3). |
| "unable to pull secrets or registry auth ... not authorized to perform ecr:GetAuthorizationToken" | The execution role is missing the AWS policy **AmazonECSTaskExecutionRolePolicy**. IAM -> Roles -> your execution role -> **Add permissions** -> **Attach policies** -> tick it. Then ECS -> service -> **Update service** -> **Force new deployment**. After this the role should have 2 policies: that one and the inline secret-read policy. |
| Other "ResourceInitializationError ... secrets" | The secret ARN is wrong, or step 1.2 (the `edis-read-secret-v2` policy) was skipped. |
| Cannot open the page | Check the security group `edis-app-sg-v2` allows port 8080, and the task has a Public IP. |
| Page opens but errors on chat | Look at the CloudWatch logs. A missing or wrong API key shows there. |
