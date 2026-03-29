# config-server-deploy

Cowork plugin for deploying and managing `sathishproject-config-server` on AWS EC2 via Terraform.

## Prerequisites

- acloud.guru sandbox session (AWS credentials exported)
- `terraform.tfvars` filled in at `iAC-NikeRuns/aws-modules/config-server/`
- Docker image pushed to DockerHub: `travelhelper0h/sathishproject-config-server:latest`

## Skills

| Skill | Trigger phrases |
|---|---|
| **Deploy** | "deploy config server", "spin up config server" |
| **Destroy** | "destroy config server", "tear down config server" |
| **Status** | "check config server", "is it up", "health check" |
| **Troubleshoot** | "config server not working", "troubleshoot config server" |

## Quick start

1. Export AWS credentials from acloud.guru sandbox
2. Say **"deploy config server"**
