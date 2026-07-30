# aws-pipeline-test

A minimal end-to-end AWS deployment pipeline: a static site baked into an Nginx
container image, built and pushed to Amazon ECR by GitHub Actions, then deployed
over SSH to an EC2 instance provisioned with Terraform.

The site itself is the [Future Imperfect](https://html5up.net/future-imperfect)
template by HTML5 UP — it's placeholder content. The point of this repo is the
pipeline around it.

## Architecture

```
push to main ──► GitHub Actions
                   │
                   ├─ build-and-push ─► docker build ─► ECR (tags: <git sha>, latest)
                   │
                   └─ deploy-to-ec2 ──► ssh ──► EC2 ─► docker pull :latest
                                                    └─► docker run -p 80:80
```

Terraform (`terraform/`) creates the EC2 host, its security group, an SSH key
pair, and an IAM instance profile with ECR read access. Docker is installed on
the instance via `user_data` at first boot.

## Layout

| Path | What |
|---|---|
| `Dockerfile` | `nginx:1.27-alpine` + `html/` copied to the web root |
| `html/` | Static site (HTML5 UP template, CCA 3.0) |
| `terraform/main.tf` | EC2 instance, security group, key pair, IAM role/profile |
| `terraform/outputs.tf` | `instance_public_ip` |
| `.github/workflows/deploy.yml` | Build/push to ECR, then deploy to EC2 |

## Prerequisites

- An AWS account, and an ECR repository. **The ECR repository is not managed by
  Terraform in this repo** — create it yourself (e.g.
  `aws ecr create-repository --repository-name aws-pipeline-test`) before the
  workflow runs.
- Terraform >= 1.0, AWS provider `~> 6.0`.
- An SSH key pair at `~/.ssh/pipeline-test-key` / `.pub`. The public key path is
  hardcoded in `main.tf`:

  ```bash
  ssh-keygen -t ed25519 -f ~/.ssh/pipeline-test-key -C pipeline-test
  ```

## Provision the infrastructure

```bash
cd terraform
terraform init
terraform apply
```

Defaults: region `eu-central-1`, instance type `t3.micro`, Ubuntu 24.04
(noble, latest matching AMI). Override with `-var`, e.g.
`terraform apply -var aws_region=eu-west-1`.

Note the output:

```bash
terraform output instance_public_ip
```

`user_data_replace_on_change = true` is set — editing the `user_data` script
**replaces the instance**, giving it a new public IP. Update the `EC2_HOST`
secret afterwards.

## GitHub secrets

The workflow needs all of these set under **Settings → Secrets and variables →
Actions**:

| Secret | Value |
|---|---|
| `AWS_ACCESS_KEY_ID` | IAM user key with ECR push rights |
| `AWS_SECRET_ACCESS_KEY` | matching secret |
| `AWS_REGION` | e.g. `eu-central-1` |
| `ECR_REPOSITORY` | repository name, e.g. `aws-pipeline-test` |
| `EC2_HOST` | public IP or DNS from the Terraform output |
| `EC2_SSH_KEY` | **private** key contents for `pipeline-test-key` |

## Pipeline behaviour

Triggers: every push to `main`, plus a weekly cron (`0 3 * * 1`, Mondays 03:00
UTC) so the image gets rebuilt against a fresh Nginx base layer.

`build-and-push` builds the image and pushes it twice — once tagged with the
commit SHA (immutable record) and once as `latest`.

`deploy-to-ec2` runs only after a successful push. It fetches an ECR login
password on the runner, SSHes in as `ubuntu`, logs Docker into ECR, then stops
and removes the old `web-app` container, pulls `:latest`, and starts a
replacement with `--restart unless-stopped` on port 80.

This is a stop-then-start rollout, so **expect a few seconds of downtime per
deploy**. There is no health check and no automatic rollback — if the new image
is broken, the site stays broken until the next push.

## Run it locally

```bash
docker build -t aws-pipeline-test .
docker run --rm -p 8080:80 aws-pipeline-test
# http://localhost:8080
```

## Verify a deploy

```bash
curl -I http://$(cd terraform && terraform output -raw instance_public_ip)
ssh -i ~/.ssh/pipeline-test-key ubuntu@<host> docker ps
```

If `docker ps` is empty right after `terraform apply`, `user_data` may still be
installing Docker — check `/var/log/cloud-init-output.log` on the instance.

## Known rough edges

Deliberate scope limits for a test project, listed so they aren't mistaken for
oversights:

- **Security group is wide open.** Ports 22 and 80 accept `0.0.0.0/0`. Narrow
  the SSH rule to your own address before leaving this running.
- **No HTTPS.** Port 80 only, no certificate, no load balancer.
- **Long-lived IAM keys** in GitHub secrets rather than OIDC role assumption.
- **Deploys are ECR-`latest`-based**, so the deploy job doesn't pin the SHA it
  just built — a concurrent run could ship a different image.
- **No remote Terraform state.** State is local and gitignored, so the
  infrastructure is only manageable from the machine that created it.
- `ecr_registry_url` in `main.tf` is declared with a placeholder account ID and
  isn't actually consumed by any resource.

## License

The site template is Future Imperfect by [HTML5 UP](https://html5up.net), free
for personal and commercial use under the [CCA 3.0
license](https://html5up.net/license). See `html/LICENSE.txt`.
