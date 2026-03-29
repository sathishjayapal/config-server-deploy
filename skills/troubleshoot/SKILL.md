---
name: troubleshoot-config-server
description: Diagnoses and fixes common config server deployment failures. Trigger when the user says "config server not working", "deployment failed", "container won't start", "SSM error", "can't connect", or "troubleshoot config server".
tools: [Bash, Read]
---

Diagnose config server failures by working through common failure modes in order.

## Step 1 — Check AWS credentials

```bash
aws sts get-caller-identity
```

If this fails, credentials are expired. Direct the user to refresh from the acloud.guru sandbox console and re-export `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`.

## Step 2 — Check Terraform state

```bash
cd /Users/sathishjayapal/IdeaProjects/iAC-NikeRuns/aws-modules/config-server
terraform show
```

If no state, infrastructure was not deployed. Run the deploy skill.
If state shows resources, check the EC2 instance status:
```bash
terraform output -raw public_ip
```

## Step 3 — Check EC2 instance is reachable

```bash
ping -c 3 $(cd /Users/sathishjayapal/IdeaProjects/iAC-NikeRuns/aws-modules/config-server && terraform output -raw public_ip)
```

If unreachable: security group may be blocking traffic. Check port 8888 is open in the AWS console under EC2 → Security Groups → config-server-sg.

## Step 4 — SSH in and check Docker

```bash
ssh -i /Users/sathishjayapal/IdeaProjects/iAC-NikeRuns/aws-modules/config-server/config-server-key.pem \
  ec2-user@$(cd /Users/sathishjayapal/IdeaProjects/iAC-NikeRuns/aws-modules/config-server && terraform output -raw public_ip) \
  "sudo docker ps -a && sudo docker logs config-server --tail 50"
```

### Common Docker failures and fixes

| Symptom | Cause | Fix |
|---|---|---|
| Container not in `docker ps` | user_data hasn't finished | Wait 2 more minutes, re-check |
| `Error: GIT_URI not set` | SSM fetch failed | Check IAM role has SSM permissions |
| `java.lang.IllegalStateException` on startup | Bad encrypt_key | Re-check SSM parameter `/config-server/encrypt_key` |
| `Could not clone repository` | Wrong GIT_URI | Re-check SSM parameter `/config-server/git_uri` |
| Container exiting immediately | OOM on t3.micro | Check `docker logs` for OOM; restart with `sudo docker start config-server` |

## Step 5 — Check SSM parameters

```bash
aws ssm get-parameter --name /config-server/git_uri --query 'Parameter.Value' --output text
aws ssm get-parameter --name /config-server/username --query 'Parameter.Value' --output text
```

If parameters are missing, the Terraform apply may have partially failed. Re-run `terraform apply`.

## Step 6 — Rebuild if all else fails

```bash
cd /Users/sathishjayapal/IdeaProjects/iAC-NikeRuns/aws-modules/config-server
terraform destroy -auto-approve && ./deploy.sh
```
