# Photo Uploader — Infrastructure

CloudFormation (deployed via **GitSync**) for a highly available, containerized
full-stack **photo gallery** on **Amazon ECS (Fargate)**: upload images with
descriptions, store the bytes in a **private S3 bucket** served through
**CloudFront** (OAC), and keep descriptions in **Amazon RDS PostgreSQL**.
Deployments are **blue/green** via CodeDeploy, triggered by image pushes.

> This is the **`infrastructure`** branch — infra code only. The application
> code (Spring Boot app + `Dockerfile`) lives on `main`.

## Architecture

```
Browser ──▶ ALB (public subnets, 2 AZ)  ──prod :80 / test :8080──▶ blue/green TGs
                                                  │
                                                  ▼
                       ECS Fargate service (private subnets, 2 AZ)
                          │  upload bytes ──▶ S3 (private)   metadata ──▶ RDS PostgreSQL
                          │  pulls image + secrets + logs via VPC endpoints (NO NAT)
                          ▼
                        Amazon ECR

Browser ──▶ CloudFront (PriceClass_200, OAC) ──▶ S3 image bucket (private)

GitHub Actions ──(OIDC)──▶ build + push image (latest + sha) to ECR
                       └──▶ seed config-source.zip ONCE (taskdef from SSM + appspec)
ECR `latest` push ──▶ EventBridge ──▶ CodePipeline (S3 source) ──▶ CodeDeploy (blue/green) ──▶ ECS
```

## Key design choices

- **No NAT Gateway.** The private subnets have no route to the internet; tasks
  reach AWS only through **VPC endpoints**: `ecr.api`, `ecr.dkr`, `logs`,
  `secretsmanager` (interface) + `s3` (gateway). Cost-optimized and fully
  private egress.
- **Bootstrap via ECR pull-through cache.** With no NAT the placeholder image
  can't be pulled from the public internet, so an `ecr-public` pull-through
  cache rule serves `public.ecr.aws` images over the ECR endpoints. The seed
  task just returns HTTP 200 until CodeDeploy ships the real image.
- **Private S3 + CloudFront OAC.** The image bucket blocks all public access;
  the bucket policy grants `s3:GetObject` only to the CloudFront distribution
  (matched by `AWS:SourceArn`). No OAI, no public ACLs.
- **RDS PostgreSQL** (`db.t3.micro`, single-AZ by default — flip `DbMultiAz`),
  private, encrypted, credentials generated into **Secrets Manager** and
  injected into the container as `DB_PASSWORD`.
- **Least-privilege security groups**: ALB `:80` from the internet → tasks
  `:8080` from the ALB only → endpoints `:443` from tasks only → RDS `:5432`
  from tasks only.
- **Auto scaling**: 1 desired / 1 min / 4 max, target tracking on average CPU.
- **OIDC**: GitHub Actions assumes an IAM role — no static keys.

## CI/CD — task definition lives in SSM, bundle seeded once

The workflow no longer injects role ARNs or re-uploads the deploy bundle on
every push. Instead:

- CloudFormation renders the **full task definition into SSM Parameter Store**
  (`/photo-uploader/deploy/taskdef`) with the real role ARNs, RDS/S3/CloudFront
  environment, the Secrets Manager password reference, and the `:latest` image.
- The bundle (`taskdef.json` from SSM + `appspec.yaml` from `main`) is **static**,
  so the workflow seeds `config-source.zip` to the artifact bucket **once**.
- Each `latest` image push fires the EventBridge rule → CodePipeline → CodeDeploy.

## Files

| File | Purpose |
|------|---------|
| `template.yaml` | The full CloudFormation stack. |
| `deployment-config.json` | GitSync deployment file (template path + parameters + tags). |
| `ARCHITECTURE.md` | Diagrams and component reference. |

> `appspec.yaml` lives with the application on `main` under `deploy/`. The
> task definition is rendered by this template into SSM and pulled into the
> bundle by the GitHub Actions workflow.

## Deploy (GitSync)

1. CloudFormation console: **Create stack → Sync from Git**, point at this
   repo/branch, select `deployment-config.json` as the deployment file.
2. CloudFormation provisions the stack and re-syncs on every push to this branch.

### After deploy — GitHub repo variables (app repo, `main`)

| Variable | Value |
|----------|-------|
| `AWS_ROLE_ARN` | `GitHubActionsRoleArn` output |
| `AWS_REGION` | the deployment region |
| `ECR_REPOSITORY` | `photo-uploader-app` |

Then push to `main`: the workflow builds the image, seeds the bundle, and pushes
`latest` — which triggers the first blue/green deployment and replaces the
bootstrap placeholder.

> **Teardown note:** empty the `*-images-*` and `*-artifacts-*` S3 buckets
> before deleting the stack (CloudFormation cannot delete non-empty buckets).

## Outputs

`AlbDnsName`, `CloudFrontDomain`, `ImageBucketName`, `DbEndpoint`,
`EcrRepositoryUri`, `GitHubActionsRoleArn`, `ArtifactBucketName`,
`TaskDefParameterName`, `ClusterName`, `ServiceName`.
