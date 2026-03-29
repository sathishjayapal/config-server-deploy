---
name: status-config-server
description: Checks if the config server is running and healthy. Trigger when the user says "check config server", "is config server running", "config server status", "health check", or "is it up".
tools: [Bash]
---

Check the health and status of the deployed config server.

## Get the health URL from Terraform output

```bash
cd /Users/sathishjayapal/IdeaProjects/iAC-NikeRuns/aws-modules/config-server
terraform output -raw health_url
```

If this fails (no state file), the infrastructure has not been deployed. Tell the user to run the deploy skill first.

## Run health check

```bash
curl -s $(cd /Users/sathishjayapal/IdeaProjects/iAC-NikeRuns/aws-modules/config-server && terraform output -raw health_url) | jq .
```

## Interpret the response

- **HTTP 200 with `"status": "UP"`** — healthy, report the full URL to the user
- **HTTP 200 with `"status": "DOWN"`** — server is up but config backend has an issue; check Git URI and credentials
- **Connection refused / timeout** — container is not running; suggest running the troubleshoot skill
- **HTTP 401** — server is up but basic auth is required; credentials may be wrong

Also check Docker status if SSH access is available:
```bash
ssh -i /Users/sathishjayapal/IdeaProjects/iAC-NikeRuns/aws-modules/config-server/config-server-key.pem \
  ec2-user@$(cd /Users/sathishjayapal/IdeaProjects/iAC-NikeRuns/aws-modules/config-server && terraform output -raw public_ip) \
  "sudo docker ps && sudo docker logs config-server --tail 20"
```
