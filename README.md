# Infrastructure-as-code

The **Provision AWS Infrastructure** workflow uses Terraform to provision an S3 bucket for static website hosting. A newly opened issue triggers the workflow, and the `deploy` job runs when the issue title starts with `front`. The workflow uses the issue number in the run name. [Workflow file](.github/workflows/provision_aws_s3_bucket.yaml)

## Repository secrets

In the repository, go to **Settings → Secrets and variables → Actions → Secrets** and add the following secrets.

| Secret | Purpose |
| --- | --- |
| `AWS_ACCESS_KEY_ID` | Access key ID for the IAM identity that provisions and configures the S3 bucket. |
| `AWS_SECRET_ACCESS_KEY` | Secret access key paired with that access key ID. |
| `GH_TOKEN` | GitHub token with permission to write issue comments in this repository. The workflow passes it to GitHub CLI as `GITHUB_TOKEN`. |

## Workflow steps

1. **Checkout Repository** checks out the repository on an `ubuntu-latest` runner.
2. **Set up AWS CLI** uses the two AWS secrets to configure credentials for `us-east-1`.
3. **Extract Bucket Name from Issue** uses the entire issue title as `BUCKET_NAME` and writes it to `GITHUB_ENV` for the next step.
4. **Run Terraform** changes into `terraform/s3-static-website`, runs `terraform init`, and runs `terraform apply -auto-approve` with the issue title as the `bucket_name` variable. State storage follows the backend configuration of the module at that path.
5. **Add comment** runs `gh issue comment` after a successful apply and posts `The S3 bucket has been created! 🎉` on the triggering issue.

## Test with an issue

With the workflow on the default branch, open a new issue titled `front-demo-123`. Follow the run under **Actions → Provision AWS Infrastructure**. The Terraform module in this repository adds `static-site-` to the supplied name, so it would use `static-site-front-demo-123` for this example. [Terraform module](terraform/s3-bucket/main.tf)

**Current checkout:** The workflow expects `terraform/s3-static-website/`, while the Terraform module is at `s3-bucket/`. The **Run Terraform** step therefore stops at the directory change in this checkout, before initialization, provisioning, or the confirmation comment.

