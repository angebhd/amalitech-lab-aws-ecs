# Architecture — Photo Uploader

A full-stack **photo gallery** on **Amazon ECS (Fargate)** in a custom multi-AZ
VPC, fronted by a public **Application Load Balancer**. Users upload images with
descriptions: the bytes go to a **private S3 bucket** served via **CloudFront**
(Origin Access Control), and the descriptions go to **Amazon RDS PostgreSQL**.
Deployments are **blue/green** (CodeDeploy). Infrastructure is provisioned by
**CloudFormation GitSync**; CI authenticates with **GitHub OIDC** (no static
keys). There is **no NAT Gateway** — private egress is via VPC endpoints only.

## 1. Network architecture

Tasks and the database run **inside the private subnets**; only the ALB lives in
the public subnets. With no NAT Gateway, the private subnets have no internet
route at all — every AWS dependency is reached through a VPC endpoint.

```mermaid
flowchart TB
    users(["Internet / Users"])

    subgraph CLOUD["AWS Cloud"]
        subgraph REGION["Region"]
            igw["Internet Gateway"]
            ecr[("Amazon ECR")]
            cw[("CloudWatch Logs")]
            sm[("Secrets Manager")]
            s3img[("S3 image bucket<br/>(private)")]
            cf["CloudFront<br/>PriceClass_200 · OAC"]

            subgraph VPC["VPC — 10.0.0.0/16"]
                subgraph AZA["Availability Zone A"]
                    subgraph PUBA["Public subnet — 10.0.0.0/24"]
                        albA["ALB interface (ENI)"]
                    end
                    subgraph PRIVA["Private subnet — 10.0.10.0/24"]
                        taskA["Fargate task :8080"]
                        rdsA["RDS PostgreSQL<br/>(primary)"]
                        vpceA["VPC endpoint ENIs<br/>ecr.api · ecr.dkr · logs · secretsmanager"]
                    end
                end

                subgraph AZB["Availability Zone B"]
                    subgraph PUBB["Public subnet — 10.0.1.0/24"]
                        albB["ALB interface (ENI)"]
                    end
                    subgraph PRIVB["Private subnet — 10.0.11.0/24"]
                        taskB["Fargate task :8080"]
                        vpceB["VPC endpoint ENIs<br/>ecr.api · ecr.dkr · logs · secretsmanager"]
                    end
                end
            end
        end
    end

    users -->|HTTP 80| igw --> albA & albB
    albA --> taskA
    albB --> taskB
    taskA --> vpceA
    taskB --> vpceB
    vpceA --> ecr & cw & sm
    vpceB --> ecr & cw & sm
    taskA -->|upload via S3 gateway endpoint| s3img
    taskA -->|JDBC 5432| rdsA
    taskB -->|JDBC 5432| rdsA
    users -->|HTTPS images| cf --> s3img
```

- Hierarchy: **AWS Cloud → Region → VPC → AZ → subnet → resource.** Two AZs,
  each with a **public** and a **private** subnet.
- ECS tasks sit in the two **private** subnets (`AssignPublicIp: DISABLED`),
  one per AZ for high availability. **RDS** lives in the same private subnets
  (via a DB subnet group spanning both).
- The **ALB** is a single internet-facing load balancer with an interface in
  each public subnet; its listeners (`prod :80`, `test :8080`) and target-group
  routing are shown in [section 2](#2-bluegreen-traffic-routing).
- **No NAT Gateway.** The private route table has only the local route plus the
  **S3 gateway endpoint** prefix-list route. All other AWS calls go through
  **interface VPC endpoints** (`ecr.api`, `ecr.dkr`, `logs`, `secretsmanager`).
- **Image delivery is out-of-band of the VPC:** browsers fetch images directly
  from **CloudFront**, which reads the **private** S3 bucket via **OAC**. The
  Fargate task only ever *writes* to S3 (through the S3 gateway endpoint).

> **Why public subnets at all, if everything else is private?** Only the
> **internet-facing ALB** needs to be there (it must sit in IGW-routed subnets
> to receive inbound traffic). Without a NAT Gateway the public subnets host
> nothing else.

### Bootstrap without a NAT Gateway

The ECS service must reach a healthy steady state at stack-create time, before
any application image exists — so it starts on a tiny placeholder image. With no
internet egress, that public image is pulled through an **ECR pull-through
cache** (`ecr-public` prefix → `public.ecr.aws`): ECR fetches and caches it
server-side, and the task pulls the cached copy over the `ecr.dkr` endpoint.
CodeDeploy replaces it with the real image on the first deployment.

## 2. Blue/green traffic routing

The ALB has **two listeners** and **two target groups**. "Blue" and "Green" are
the two interchangeable slots — one holds the live task set, the other is free
for the next release.

```mermaid
flowchart LR
    alb["Application Load Balancer"]
    prod["Prod listener :80"]
    test["Test listener :8080"]
    blue["Blue target group :8080"]
    green["Green target group :8080"]
    live["ECS task set — current revision"]
    new["ECS task set — new revision"]

    alb --> prod
    alb --> test
    prod -->|live traffic| blue --> live
    test -->|pre-cutover validation| green --> new
    cd["CodeDeploy"] -.->|when green is healthy, swap prod to green| prod
    cd -.->|then drain and terminate| live
```

During a deploy CodeDeploy launches the new revision into the **idle** target
group (green), validates it via the test listener + ALB health checks, then
**repoints the production listener** from blue → green. The old task set is
drained (30 s deregistration delay) and terminated after a 5-minute bake window
(instant rollback during that window). The next deploy reverses the roles. The
ALB DNS name never changes; on Fargate there are no EC2 instances — CodeDeploy
manipulates **task sets** and the **listener→target-group** mapping.

## 3. Security groups (least privilege)

```mermaid
flowchart LR
    net(["0.0.0.0/0"]) -->|"port 80"| albsg["ALB SG"]
    albsg -->|"port 8080"| tasksg["Task SG"]
    tasksg -->|"port 443"| vpcesg["VPC Endpoint SG"]
    tasksg -->|"port 5432"| dbsg["RDS SG"]
```

- **ALB SG** — inbound `80` from the internet.
- **Task SG** — inbound app port `8080` only from the ALB SG.
- **VPC Endpoint SG** — inbound `443` only from the Task SG.
- **RDS SG** — inbound `5432` only from the Task SG.

## 4. Data flow — upload and display

```mermaid
flowchart LR
    user(["Browser"])
    app["ECS Fargate app"]
    s3[("S3 image bucket<br/>private")]
    rds[("RDS PostgreSQL")]
    cf["CloudFront (OAC)"]

    user -->|"POST /api/photos (file + description)"| app
    app -->|"PutObject (S3 gateway endpoint)"| s3
    app -->|"INSERT description + object key"| rds
    user -->|"GET /api/photos"| app
    app -->|"SELECT rows"| rds
    app -->|"returns CloudFront image URLs"| user
    user -->|"GET image"| cf -->|"OAC read"| s3
```

1. **Upload** — the app stores the image bytes in S3 under `photos/<uuid>.<ext>`
   and writes the description + object key to RDS.
2. **List** — the app returns each photo's description and a **CloudFront URL**
   (`https://<distribution>/<object-key>`).
3. **Display** — the browser loads images from CloudFront, which is the only
   principal allowed to read the private bucket (OAC + bucket policy
   `AWS:SourceArn`).

## 5. CI/CD and deployment pipeline

```mermaid
flowchart LR
    dev(["Developer push to main"]) --> gha["GitHub Actions<br/>OIDC, no static keys"]
    ssm[("SSM Parameter Store<br/>/photo-uploader/deploy/taskdef")]

    gha -->|"push image (latest + sha)"| ecr[("Amazon ECR")]
    gha -->|"seed config-source.zip ONCE"| s3[("S3 artifact bucket")]
    ssm -->|"taskdef.json (read once)"| gha

    ecr -->|"latest push event"| eb["EventBridge rule"]
    eb -->|start| cp["CodePipeline"]
    s3 -->|S3 source| cp
    cp -->|CodeDeployToECS| cd["CodeDeploy blue/green"]
    cd -->|register taskdef + shift traffic| ecs["ECS Fargate service"]
```

1. Push to `main` → GitHub Actions assumes an IAM role via **OIDC** and builds
   the image.
2. Image is pushed to ECR as **`latest`** (what the pipeline deploys) and
   **`ange_buhendwa_<sha>`** (traceability).
3. The deploy bundle is **static** — CloudFormation renders the task definition
   into **SSM Parameter Store** (real role ARNs, RDS/S3/CloudFront env, the
   Secrets Manager password reference, and the `:latest` image), so the workflow
   reads it from SSM and seeds `config-source.zip` to S3 **exactly once**. No
   per-push ARN injection, no per-push S3 upload.
4. The `latest` push emits an **EventBridge** event (filtered to the `latest`
   tag) that starts **CodePipeline** → **CodeDeploy** blue/green (section 2).

## 6. Application auto scaling

- ECS service: **min 1 / desired 1 / max 4** tasks.
- Target-tracking on **average CPU = 50%** (`ECSServiceAverageCPUUtilization`).

## 7. Components

| Layer | Resources |
|-------|-----------|
| Network | VPC, 2 public + 2 private subnets, IGW, route tables (**no NAT**) |
| Connectivity | VPC endpoints: `ecr.api`, `ecr.dkr`, `logs`, `secretsmanager` (interface) + `s3` (gateway) |
| Compute | ECS cluster, Fargate task definition, service (CODE_DEPLOY controller) |
| Edge | ALB, prod listener `:80`, test listener `:8080`, blue + green target groups |
| Storage | Private S3 image bucket, CloudFront (PriceClass_200) + OAC |
| Database | RDS PostgreSQL (`db.t3.micro`), DB subnet group, Secrets Manager secret |
| Images | ECR repo (scan on push, lifecycle keep last 10) + `ecr-public` pull-through cache |
| CI | GitHub Actions + IAM OIDC provider/role (ECR push, S3 seed, SSM read) |
| CD | EventBridge rule, CodePipeline, CodeDeploy app + deployment group, S3 artifacts, SSM taskdef |
| Observability | CloudWatch Logs (`/ecs/photo-uploader`), Container Insights |
| Scaling | Application Auto Scaling target + CPU target-tracking policy |

> Provisioned via **CloudFormation GitSync** from this `infrastructure` branch
> (`template.yaml` + `deployment-config.json`). The application code,
> `Dockerfile`, `deploy/appspec.yaml`, and GitHub Actions workflow live on `main`.
