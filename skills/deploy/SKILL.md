---
name: deploy-config-server
description: Deploys sathishproject-config-server to AWS EC2 using Terraform. Trigger when the user says "deploy config server", "spin up config server", "provision config server", "run deploy.sh", or "deploy to AWS".
tools: [Bash, Read]
---

Deploy the config server by running deploy.sh from the Terraform module directory.

## Pre-flight checks

Before running, verify:
1. AWS credentials are exported in the shell (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`)
2. `terraform.tfvars` exists at `iAC-NikeRuns/aws-modules/config-server/terraform.tfvars`
3. Docker image `travelhelper0h/sathishproject-config-server:latest` is up to date on DockerHub

If credentials are missing, instruct the user to copy them from the acloud.guru sandbox console and export them.

## Run deployment

```bash
cd /Users/sathishjayapal/IdeaProjects/iAC-NikeRuns/aws-modules/config-server
./deploy.sh
```

The script will:
- Detect the user's public IP and lock SSH to it
- Run `terraform init` and `terraform apply`
- Wait 90 seconds for the container to start
- Run a health check against the config server
- Print the health URL and SSH command

## After deployment

Report the outputs to the user:
- `health_url` — link to verify the server is up
- `ssh_command` — ready-to-paste SSH command

If the health check returns non-200, advise the user to wait another 30 seconds and retry:
```bash
curl $(cd /Users/sathishjayapal/IdeaProjects/iAC-NikeRuns/aws-modules/config-server && terraform output -raw health_url)
```
