# AWS ECS CI/CD — Application

Spring Boot 4 web application containerized with Docker and deployed to
**Amazon ECS (Fargate)** via **CodePipeline + CodeDeploy (blue/green)**.

> The infrastructure (VPC, ECS cluster, ALB, CodePipeline, etc.) lives in a
> separate repository:
> [`amalitech-lab-aws-ecs-infra`](https://github.com/angebhd/amalitech-lab-aws-ecs-infra).

## CI/CD flow

1. Push to `main` → GitHub Actions authenticates via **OIDC** (no static keys).
2. **Renders** `deploy/taskdef.json` by injecting the task/execution role ARNs
   and region from repository variables, then uploads the bundle (taskdef +
   appspec) to S3 as `config-source.zip` — **only if the rendered content
   changed** (a content hash is compared against the object already in S3).
3. Builds the Docker image and pushes **two tags** to ECR:
   - `ange_buhendwa_<commit-sha>` — immutable, for traceability.
   - `latest` — mutable; its push triggers CodePipeline.
4. CodePipeline reads the rendered `config-source.zip` from S3 and the image
   digest from the ECR source, substitutes `<IMAGE1_NAME>`, and runs a
   **CodeDeploy blue/green** deployment on the ECS Fargate service.

## Deploy files

| File | Purpose |
|------|---------|
| `deploy/taskdef.json` | ECS task definition. `<EXECUTION_ROLE_ARN>`, `<TASK_ROLE_ARN>`, `<AWS_REGION>` are injected by CI from repo variables; `<IMAGE1_NAME>` is filled by CodeDeploy. |
| `deploy/appspec.yaml` | CodeDeploy ECS AppSpec. `<TASK_DEFINITION>` filled by CodeDeploy. |

> The role ARNs are kept in GitHub repository variables (not committed). See
> the runbook (`NOTES-question.md`) for why they are injected in CI rather than
> resolved from SSM.

## GitHub Actions repository variables

Set these as **repository variables** (Settings → Secrets and variables →
Variables) — not secrets:

| Variable | Example |
|----------|---------|
| `AWS_ROLE_ARN` | `arn:aws:iam::<account-id>:role/ecs-cicd-github-oidc-role` |
| `AWS_REGION` | `eu-north-1` |
| `ECR_REPOSITORY` | `ecs-cicd-app` |
| `ECS_EXECUTION_ROLE_ARN` | `arn:aws:iam::<account-id>:role/ecs-cicd-task-exec-role` |
| `ECS_TASK_ROLE_ARN` | `arn:aws:iam::<account-id>:role/ecs-cicd-task-role` |

The role ARN values come from the stack's `TaskExecutionRoleArn` /
`TaskRoleArn` outputs.

## Health check

The app exposes `/actuator/health` (Spring Boot Actuator). The ALB target
groups use this path. Allow ~180 s after a new task starts before declaring
it unhealthy (configured in the infra stack).

## Local development

```bash
./gradlew bootRun          # start on :8080
curl localhost:8080/actuator/health   # → {"status":"UP"}
```
