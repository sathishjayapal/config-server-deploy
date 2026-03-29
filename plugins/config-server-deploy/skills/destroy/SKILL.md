---
name: destroy-config-server
description: Tears down the config server AWS infrastructure using Terraform. Trigger when the user says "destroy config server", "tear down config server", "clean up AWS", "remove config server", or "terraform destroy".
tools: [Bash]
---

Destroy all config server infrastructure to avoid leaving resources running in the sandbox.

## Confirm before destroying

Always ask the user to confirm before proceeding — this is irreversible.

Say: "This will destroy the EC2 instance, VPC, security group, key pair, and SSM parameters. Are you sure?"

Wait for explicit confirmation before running.

## Run destroy

```bash
cd /Users/sathishjayapal/IdeaProjects/iAC-NikeRuns/aws-modules/config-server
terraform destroy -auto-approve
```

## After destroy

Confirm all resources were removed. If any resources fail to destroy, report the specific error and suggest:
1. Manually delete the stuck resource in the AWS console
2. Re-run `terraform destroy` to clean up the rest
