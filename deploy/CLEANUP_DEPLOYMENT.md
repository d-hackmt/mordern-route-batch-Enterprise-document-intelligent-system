# Cleanup: delete everything we created on AWS

Do this after the class to stop all costs. Everything is done by clicking in the AWS console.

**Important: deleting IAM does NOT delete anything else.** IAM only holds permissions (roles and policies). The app, the image, the secret, the logs and the network rule are separate things. You must delete each one yourself. Follow the order below.

**Region:** use **Europe (Stockholm) `eu-north-1`** for everything except IAM (IAM is global and has no region).

**Why this order?** Stop the app first (that is what costs money). Then delete the things that depend on others. Delete IAM **last**, because GitHub and ECS use those roles until the very end.

---

## Step 1. Stop the app (stops the bill)

1. Search **ECS** -> **Clusters** -> `edis-cluster` -> `edis-service`.
2. Click **Update service**. Set **Desired tasks** to **0**. Click **Update**.
3. Wait until **Running tasks = 0**.

## Step 2. Delete the ECS service and cluster

1. Same page: click **Delete service**. Tick **Force delete** if asked. Type `delete`. Confirm.
2. Go back to **Clusters** -> select `edis-cluster` -> **Delete cluster**. Type `delete edis-cluster`. Confirm.
   (The console also removes the CloudFormation stacks it made for the service and cluster. This can take a few minutes.)

## Step 3. Delete the task definitions

1. ECS -> **Task definitions** -> click `edis`.
2. Tick **all revisions** -> **Actions** -> **Deregister**. Confirm.
3. Tick them again -> **Actions** -> **Delete**. Confirm.

## Step 4. Delete the image shelf (ECR)

1. Search **ECR** -> **Repositories**.
2. Tick `edis` -> **Delete**. Type `delete`. Confirm. (This deletes all images inside.)

## Step 5. Delete the secret

1. Search **Secrets Manager** -> click `edis/prod` -> **Actions** -> **Delete secret**.
2. Waiting period: choose **7 days** (this is the minimum in the console). Confirm.
   The secret is gone for the app right away. AWS removes it for good after 7 days. It costs a few cents at most.

## Step 6. Delete the logs

1. Search **CloudWatch** -> **Logs** -> **Log groups**.
2. Tick `/ecs/edis` -> **Actions** -> **Delete log group(s)**. Confirm.

## Step 7. Delete the network rule

1. Search **EC2** -> left menu **Security Groups**.
2. Tick `edis-app-sg` -> **Actions** -> **Delete security groups**. Confirm.
   If it says "in use", wait 2 to 3 minutes after Step 2 and try again (AWS is still removing the app's network card).

## Step 8. Delete the IAM items (last)

IAM is global. Open **IAM** from the search bar.

1. **Roles** -> tick `edis-github-deploy` -> **Delete**. Type the name. Confirm.
2. **Roles** -> tick `edis-task-execution-role` -> **Delete**. Type the name. Confirm.
3. **Identity providers** -> click `token.actions.githubusercontent.com` -> **Delete**. Type the name. Confirm.
4. (Optional) **Users** -> delete the extra IAM user you made in Step 1.1 of the setup guide. Keep your own login.
   Inline policies (`edis-deploy-policy`, `edis-read-secret`) are deleted together with their role. You do not delete them separately.

## Step 9. Clean up GitHub

Do this or every push will show a red "Deploy to AWS ECS" run (it can no longer sign in to AWS).

1. Repo -> **Settings** -> **Secrets and variables** -> **Actions** -> **Variables**. Delete `AWS_ROLE_ARN`, `ECR_REPOSITORY`, `ECS_CLUSTER`, `ECS_SERVICE`.
2. Repo -> **Actions** -> **Deploy to AWS ECS** (left list) -> **...** (top right) -> **Disable workflow**.
3. (Optional) Delete `deploy/` and `.github/workflows/deploy.yml` from the repo if you will never deploy again.

---

## Check that nothing is left

1. **Stockholm region:** open ECS, ECR, Secrets Manager, CloudWatch log groups, EC2 -> Security Groups, and **CloudFormation** -> Stacks. Each should have no `edis` item left. (A secret may still show as "scheduled for deletion". That is fine.)
2. **Other regions:** you first planned Mumbai (`ap-south-1`). Switch the region at the top right and check ECR, ECS and Secrets Manager there too, in case something was created by mistake.
3. **Billing:** open **Billing and Cost Management** the next day. The cost graph should stop growing.

## If a delete button is grey or fails

| Problem | Fix |
| --- | --- |
| Cannot delete the cluster | The service still exists or still has tasks. Finish Steps 1 and 2 first. |
| Cannot delete the security group ("in use") | Wait a few minutes after the tasks are gone, then retry. |
| Cannot delete the ECR repo | Use the **Delete** button and type `delete`. It removes the images with it. |
| CloudFormation stack stuck in `DELETE_FAILED` | Open CloudFormation -> the stack -> **Delete** -> choose to retain the stuck resource -> confirm. |
| Cannot delete the IAM role | Make sure the ECS service is deleted first. The role can only be deleted when nothing uses it. |

## What you can keep (free)

- The AWS account itself, your own IAM login and MFA.
- The AWS budget alert (it protects you from surprise bills).
- The ECS service-linked role `AWSServiceRoleForECS` (free, AWS created it, ignore it).
