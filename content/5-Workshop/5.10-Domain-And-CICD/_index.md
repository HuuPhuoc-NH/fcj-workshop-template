---
title: "Domain, HTTPS Delivery (Nginx) & GitHub Actions CI/CD"
weight: 10
chapter: false
pre: " <b> 5.10. </b> "
aliases:
  - "/en/5-workshop/5.10-section/"
  - "/en/5-workshop/5.10-domain-s3-delivery/"
  - "/en/5-workshop/5.11-github-oidc-cicd/"
---

With **GitHub OIDC & the 2 S3 Artifact Buckets (`5.4`)**, **RDS (`5.5`)**, **SQS (`5.6`)**, **Cognito (`5.7`)**, **SSM Parameter Store (`5.8`)**, and the **online EC2 SSM runtime (`5.9`)** ready, this section (consolidating domain and HTTPS, GitHub OIDC, frontend deployment, and backend deployment) configures Let's Encrypt HTTPS via **Certbot & Nginx** for `app.<your-domain>`, installs the 2 **systemd** services (`exammaker-api` & `exammaker-worker`), executes the **GitHub Actions CI/CD** workflows (including the **EF Core Migration Bundle** & **Catalog Seed**), and runs the **First Admin Bootstrap** CLI tool.

---

### 1. Active Delivery & CI/CD Architecture Overview

| Area | Active Deployed Configuration | Evidence & Runbook Reference |
| :--- | :--- | :--- |
| **HTTPS Entry Point** | `https://app.<your-domain>/` DNS `A` record pointing to Elastic IP `<ELASTIC_IP>` | Nginx + Let's Encrypt (Certbot HTTP-01) on `aem-exammaker-ec2` ([Deployment runbook](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/docs/aws-o4-domain-https.md)) |
| **Artifact Storage (S3)** | `aem-dev-frontend-artifacts-<unique-suffix>` & `aem-dev-backend-artifacts-<unique-suffix>` | 2 private S3 buckets in `ap-southeast-1` ([Deployment runbook](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/docs/aws-o7-frontend-cicd.md)) |
| **CI/CD Automation** | `GitHub Actions → S3 → SSM Run Command → EC2` | Keyless OIDC federation assuming `aem-github-frontend-deploy-role` & `aem-github-backend-deploy-role` ([Deployment runbook](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/docs/aws-o6-github-oidc.md)) |
| **Migration, Seed & Rollback** | Runs `efbundle` before switching `current` symlink; verifies `/health` | Retains up to **5 recent releases** on EC2 for automatic rollback ([`docs/runbooks/cd-backend.md`](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/docs/runbooks/cd-backend.md)) |
| **CloudFront Decision** | No CloudFront / ALB / Route 53 Hosted Zone in active deployment | Removed on 27 Nov 2026 to preserve the \$200 budget and streamline operations |

---

### 2. DNS, Let's Encrypt Certificate (Certbot) & Nginx HTTPS on EC2

#### Step 1: Point DNS & Issue Let's Encrypt Certificate via Certbot HTTP-01

1. At your domain registrar, create an `A` record for `app.<your-domain>` pointing to `<ELASTIC_IP>` and verify resolution with `nslookup app.<your-domain>`.
2. Open **Systems Manager → Session Manager → Start session** on `aem-exammaker-ec2`. After running the host bootstrap script ([`infra/bootstrap/user-data.sh.example`](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/infra/bootstrap/user-data.sh.example)) to install Nginx and Certbot in `/opt/certbot`, enable the HTTP-only ACME config serving `/var/www/letsencrypt`, issue the certificate, and enable the automated renewal timer:

```bash
# 1. Request the Let's Encrypt certificate via HTTP-01 webroot challenge
sudo certbot certonly --webroot -w /var/www/letsencrypt \
  -d app.<your-domain> --email <team-email> --agree-tos --no-eff-email

# 2. Install the deploy hook (validates nginx -t before reload) and systemd renewal timer
sudo install -o root -g root -m 0750 \
  infra/certbot/renewal-hooks/deploy/10-reload-nginx.sh.example \
  /etc/letsencrypt/renewal-hooks/deploy/10-reload-nginx.sh
sudo install -o root -g root -m 0644 infra/systemd/certbot-renew.service.example \
  /etc/systemd/system/certbot-renew.service
sudo install -o root -g root -m 0644 infra/systemd/certbot-renew.timer.example \
  /etc/systemd/system/certbot-renew.timer
sudo systemctl daemon-reload
sudo systemctl enable --now certbot-renew.timer
```

#### Step 2: Install the Production Nginx HTTPS Configuration (`/etc/nginx/conf.d/exammaker.conf`)

Copy [`infra/nginx/exammaker.conf.example`](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/infra/nginx/exammaker.conf.example) to `/etc/nginx/conf.d/exammaker.conf` (replacing `app.example.invalid` with `app.<your-domain>`), create `/var/www/exammaker-frontend`, and run `sudo nginx -t && sudo systemctl reload nginx`:

```nginx
upstream exammaker_api {
    server 127.0.0.1:5000;
    keepalive 16;
}

server {
    listen 80;
    listen [::]:80;
    server_name app.<your-domain>;

    location ^~ /.well-known/acme-challenge/ {
        root /var/www/letsencrypt;
        try_files $uri =404;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}

server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name app.<your-domain>;

    ssl_certificate /etc/letsencrypt/live/app.<your-domain>/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app.<your-domain>/privkey.pem;

    add_header Strict-Transport-Security "max-age=31536000" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Content-Security-Policy "frame-ancestors 'none'" always;

    root /var/www/exammaker-frontend/current;

    location /api/ {
        proxy_pass http://exammaker_api;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        # Overwrite (not append) so clients cannot spoof X-Forwarded-For
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        add_header Cache-Control "no-store" always;
        add_header Strict-Transport-Security "max-age=31536000" always;
        add_header X-Content-Type-Options "nosniff" always;
    }

    location ^~ /_next/static/ {
        add_header Cache-Control "public, max-age=31536000, immutable" always;
        add_header Strict-Transport-Security "max-age=31536000" always;
        add_header X-Content-Type-Options "nosniff" always;
        try_files $uri =404;
    }

    location / {
        add_header Cache-Control "public, max-age=60" always;
        add_header Strict-Transport-Security "max-age=31536000" always;
        add_header X-Content-Type-Options "nosniff" always;
        add_header Referrer-Policy "strict-origin-when-cross-origin" always;
        add_header Content-Security-Policy "frame-ancestors 'none'" always;
        try_files $uri $uri/index.html $uri/ =404;
    }
}
```

> **Routing & Security Note:**
> - Nginx forwards `/api/*` to `127.0.0.1:5000` without stripping the `/api` prefix (all application REST routes live under `/api/v1/...`).
> - The Kestrel health probe `/health` (`http://127.0.0.1:5000/health`) is **bound strictly to loopback on EC2** for deployment/rollback verification and is **not exposed publicly through Nginx** (the project specification section 5.3).


---

### 3. Configure Systemd Services (`exammaker-api` & `exammaker-worker`) on EC2

On the `t4g.small` (2 GiB RAM) host, the API and Worker run under the unprivileged `exammaker` system user with strict cgroup memory ceilings (`MemoryMax=512M` for API, `MemoryMax=1024M` for Worker) and load runtime configuration from SSM Parameter Store via `ParameterStore__Path=/exammaker/dev`:

```bash
# Write the environment files pointing to the SSM prefix (no secrets stored on disk)
printf 'ParameterStore__Path=/exammaker/dev\n' | sudo tee /etc/exammaker/api.env /etc/exammaker/worker.env >/dev/null
sudo chmod 0640 /etc/exammaker/api.env /etc/exammaker/worker.env
```

#### A. `/etc/systemd/system/exammaker-api.service` ([`infra/systemd/exammaker-api.service.example`](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/infra/systemd/exammaker-api.service.example))

```ini
[Unit]
Description=AI Exam Maker API
After=network-online.target
Wants=network-online.target

[Service]
Type=exec
User=exammaker
Group=exammaker
WorkingDirectory=/opt/exammaker/current
EnvironmentFile=/etc/exammaker/api.env
ExecStart=/opt/exammaker/current/ExamMaker.Api --urls http://127.0.0.1:5000
Environment=ASPNETCORE_ENVIRONMENT=Production
Environment=DOTNET_GCHeapHardLimit=0x18000000
MemoryHigh=384M
MemoryMax=512M
Restart=on-failure
RestartSec=5
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/opt/exammaker

[Install]
WantedBy=multi-user.target
```

#### B. `/etc/systemd/system/exammaker-worker.service` ([`infra/systemd/exammaker-worker.service.example`](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/infra/systemd/exammaker-worker.service.example))

```ini
[Unit]
Description=AI Exam Maker Worker
After=network-online.target
Wants=network-online.target

[Service]
Type=exec
User=exammaker
Group=exammaker
WorkingDirectory=/opt/exammaker/current
EnvironmentFile=/etc/exammaker/worker.env
ExecStart=/opt/exammaker/current/ExamMaker.Worker
Environment=DOTNET_GCHeapHardLimit=0x30000000
MemoryHigh=768M
MemoryMax=1024M
Restart=on-failure
RestartSec=5
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/opt/exammaker

[Install]
WantedBy=multi-user.target
```

---

### 4. GitHub Actions CI/CD Workflows (Frontend & Backend)

#### A. Frontend Deployment Workflow (`.github/workflows/deploy-frontend.yml`)

The [`deploy-frontend.yml`](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/.github/workflows/deploy-frontend.yml) workflow authenticates via OIDC into `aem-github-frontend-deploy-role`, builds the Next.js static export (`out/`), injects CSP script hashes, packages the tarball with a SHA-256 checksum, uploads to S3, and invokes SSM Run Command to switch `/var/www/exammaker-frontend/current`:

```yaml
name: Deploy frontend

on:
  push:
    branches: [main]
    paths:
      - "frontend/**"
      - "docs/api/openapi.yaml"
      - ".github/workflows/deploy-frontend.yml"
      - "infra/deploy/deploy-frontend-on-ec2.sh"
      - "infra/iam/**"
  workflow_dispatch:

permissions:
  contents: read
  id-token: write

concurrency:
  group: deploy-frontend-main
  cancel-in-progress: false

env:
  AWS_REGION: ap-southeast-1
  AWS_ROLE_ARN: ${{ vars.AWS_ROLE_ARN }}
  FRONTEND_BUCKET_NAME: ${{ vars.FRONTEND_BUCKET_NAME }}
  EC2_INSTANCE_ID: ${{ vars.EC2_INSTANCE_ID }}
  FRONTEND_PUBLIC_URL: ${{ vars.FRONTEND_PUBLIC_URL }}
  NEXT_PUBLIC_COGNITO_DOMAIN: ${{ vars.NEXT_PUBLIC_COGNITO_DOMAIN }}
  NEXT_PUBLIC_COGNITO_CLIENT_ID: ${{ vars.NEXT_PUBLIC_COGNITO_CLIENT_ID }}
  # Optional: school name printed on exam sheets ; unset omits the line.
  NEXT_PUBLIC_SCHOOL_NAME: ${{ vars.NEXT_PUBLIC_SCHOOL_NAME }}

jobs:
  deploy:
    name: Deploy frontend
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    timeout-minutes: 20
    defaults:
      run:
        working-directory: frontend
    steps:
      - name: Check out source
        uses: actions/checkout@11d5960a326750d5838078e36cf38b85af677262 # v4

      - name: Set up Node.js
        uses: actions/setup-node@49933ea5288caeca8642d1e84afbd3f7d6820020 # v4
        with:
          node-version: "22"
          cache: npm
          cache-dependency-path: frontend/package-lock.json

      - name: Validate public build configuration
        run: |
          [[ "$NEXT_PUBLIC_COGNITO_DOMAIN" == https://* ]] || {
            echo "NEXT_PUBLIC_COGNITO_DOMAIN must start with https://"
            exit 1
          }
          test -n "$NEXT_PUBLIC_COGNITO_CLIENT_ID"
          [[ "$FRONTEND_BUCKET_NAME" =~ ^[a-z0-9][a-z0-9.-]{1,61}[a-z0-9]$ ]] || {
            echo "FRONTEND_BUCKET_NAME is not a valid S3 bucket name"
            exit 1
          }
          test -n "$EC2_INSTANCE_ID"
          [[ "$FRONTEND_PUBLIC_URL" =~ ^https://[A-Za-z0-9.-]+(/[^[:space:]]*)?$ ]] || {
            echo "FRONTEND_PUBLIC_URL must be a simple HTTPS URL"
            exit 1
          }
          test -n "$AWS_ROLE_ARN"

      - name: Install dependencies
        run: npm ci

      - name: Build static frontend
        run: npm run build

      - name: Save build artifact for rollback
        uses: actions/upload-artifact@ea165f8d65b6e75b540449e92b4886f43607fa02 # v4.6.2
        with:
          name: frontend-out-${{ github.sha }}
          path: frontend/out
          if-no-files-found: error
          overwrite: true
          retention-days: 90

      - name: Configure AWS credentials with OIDC
        uses: aws-actions/configure-aws-credentials@e3dd6a429d7300a6a4c196c26e071d42e0343502 # v4.0.2
        with:
          aws-region: ${{ env.AWS_REGION }}
          role-to-assume: ${{ vars.AWS_ROLE_ARN }}
          role-session-name: frontend-deploy-${{ github.run_id }}

      - name: Package frontend release
        id: package
        run: |
          release_id="${GITHUB_SHA}-${GITHUB_RUN_ID}-${GITHUB_RUN_ATTEMPT}"
          archive="$RUNNER_TEMP/frontend.tar.gz"
          checksum="$archive.sha256"
          tar -C out -czf "$archive" .
          (cd "$(dirname "$archive")" && sha256sum "$(basename "$archive")" > "$checksum")
          echo "release_id=$release_id" >> "$GITHUB_OUTPUT"
          echo "archive=$archive" >> "$GITHUB_OUTPUT"
          echo "checksum=$checksum" >> "$GITHUB_OUTPUT"

      - name: Upload release to S3
        env:
          RELEASE_ID: ${{ steps.package.outputs.release_id }}
          ARCHIVE: ${{ steps.package.outputs.archive }}
          CHECKSUM: ${{ steps.package.outputs.checksum }}
        run: |
          prefix="frontend/releases/$RELEASE_ID"
          aws s3 cp "$ARCHIVE" "s3://$FRONTEND_BUCKET_NAME/$prefix/frontend.tar.gz"
          aws s3 cp "$CHECKSUM" "s3://$FRONTEND_BUCKET_NAME/$prefix/frontend.tar.gz.sha256"
          aws s3 cp ../infra/deploy/deploy-frontend-on-ec2.sh "s3://$FRONTEND_BUCKET_NAME/$prefix/deploy-frontend-on-ec2.sh"

      - name: Deploy release through SSM
        env:
          RELEASE_ID: ${{ steps.package.outputs.release_id }}
        run: |
          prefix="frontend/releases/$RELEASE_ID"
          script_key="$prefix/deploy-frontend-on-ec2.sh"
          command_json=$(jq -n \
            --arg bucket "$FRONTEND_BUCKET_NAME" \
            --arg script_key "$script_key" \
            --arg release_id "$RELEASE_ID" \
            --arg region "$AWS_REGION" \
            --arg public_url "$FRONTEND_PUBLIC_URL" \
            '{commands: [
              ("aws s3 cp --region " + ($region|@sh) + " s3://" + ($bucket|@sh) + "/" + ($script_key|@sh) + " /tmp/deploy-frontend-" + ($release_id|@sh) + ".sh"),
              ("sudo bash /tmp/deploy-frontend-" + ($release_id|@sh) + ".sh --region " + ($region|@sh) + " --bucket " + ($bucket|@sh) + " --artifact-key " + (("frontend/releases/" + $release_id + "/frontend.tar.gz")|@sh) + " --checksum-key " + (("frontend/releases/" + $release_id + "/frontend.tar.gz.sha256")|@sh) + " --release-id " + ($release_id|@sh) + " --public-url " + ($public_url|@sh))
            ]}')
          command_id=$(aws ssm send-command \
            --document-name AWS-RunShellScript \
            --instance-ids "$EC2_INSTANCE_ID" \
            --parameters "$command_json" \
            --comment "Deploy frontend $RELEASE_ID" \
            --query "Command.CommandId" \
            --output text)

          for attempt in $(seq 1 60); do
            status=$(aws ssm get-command-invocation \
              --command-id "$command_id" \
              --instance-id "$EC2_INSTANCE_ID" \
              --query "Status" \
              --output text 2>/dev/null || true)
            case "$status" in
              Success) exit 0 ;;
              Failed|Cancelled|TimedOut|Undeliverable|Terminated)
                aws ssm get-command-invocation --command-id "$command_id" --instance-id "$EC2_INSTANCE_ID" || true
                exit 1 ;;
            esac
            sleep 5
          done
          echo "SSM command did not finish within 5 minutes: $command_id" >&2
          exit 1
```

#### B. Backend Deployment Workflow, EF Core Migration Bundle & Auto-Rollback (`.github/workflows/deploy-backend.yml`)

The [`deploy-backend.yml`](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/.github/workflows/deploy-backend.yml) workflow compiles `ExamMaker.Api`, `ExamMaker.Worker`, and the **`efbundle` (EF Core Migration Bundle)** as self-contained `linux-arm64` binaries, uploads them to S3, and triggers [`infra/deploy/deploy-on-ec2.sh`](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/infra/deploy/deploy-on-ec2.sh) via SSM Run Command:

```yaml
name: Deploy backend

on:
  push:
    branches: [main]
    paths:
      - "backend/**"
      - "infra/deploy/deploy-on-ec2.sh"
      - "infra/deploy/rollback-backend.sh"
      - "infra/deploy/setup-backend-cd.sh"
      - "infra/deploy/verify-backend-cd.sh"
      - ".github/workflows/deploy-backend.yml"
  workflow_dispatch:
    inputs:
      create_rds_snapshot:
        description: "Take a manual RDS snapshot before running EF Core migrations (recommended for large schema changes)"
        type: boolean
        required: false
        default: false
      skip_migrations:
        description: "Skip EF Core migration bundle execution (emergency code-only hotfix)"
        type: boolean
        required: false
        default: false

permissions:
  contents: read
  id-token: write

concurrency:
  group: deploy-backend-main
  cancel-in-progress: false

env:
  AWS_REGION: ap-southeast-1
  AWS_BACKEND_ROLE_ARN: ${{ vars.AWS_BACKEND_ROLE_ARN }}
  BACKEND_ARTIFACTS_BUCKET: ${{ vars.BACKEND_ARTIFACTS_BUCKET }}
  EC2_TAG_NAME: aem-exammaker-ec2
  RDS_INSTANCE_ID: exammaker-dev-pg
  SSM_PREFIX: /exammaker/dev
  KEEP_RELEASES: "5"

jobs:
  deploy:
    name: Deploy backend
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    timeout-minutes: 30
    steps:
      - name: Check out source
        uses: actions/checkout@11d5960a326750d5838078e36cf38b85af677262 # v4

      - name: Validate deployment configuration
        run: |
          test -n "$AWS_BACKEND_ROLE_ARN" || { echo "ERROR: Repository variable AWS_BACKEND_ROLE_ARN is required." >&2; exit 1; }
          test -n "$BACKEND_ARTIFACTS_BUCKET" || { echo "ERROR: Repository variable BACKEND_ARTIFACTS_BUCKET is required." >&2; exit 1; }

      - name: Set up .NET SDK
        uses: actions/setup-dotnet@67a3573c9a986a3f9c594539f4ab511d57bb3ce9 # v4
        with:
          global-json-file: backend/global.json

      - name: Restore backend solution for linux-arm64
        working-directory: backend
        run: dotnet restore ExamMaker.slnx -r linux-arm64

      - name: Publish API and Worker (self-contained linux-arm64)
        working-directory: backend
        run: |
          rm -rf dist/release
          mkdir -p dist/release
          dotnet publish src/ExamMaker.Api/ExamMaker.Api.csproj \
            -c Release -r linux-arm64 --self-contained true --no-restore \
            -o dist/release
          dotnet publish src/ExamMaker.Worker/ExamMaker.Worker.csproj \
            -c Release -r linux-arm64 --self-contained true --no-restore \
            -o dist/release

      - name: Build EF Core migration bundle (linux-arm64)
        working-directory: backend
        run: |
          dotnet tool install --global dotnet-ef --version 10.0.4
          export PATH="$HOME/.dotnet/tools:$PATH"
          dotnet ef migrations bundle \
            --project src/ExamMaker.Infrastructure/ExamMaker.Infrastructure.csproj \
            --startup-project src/ExamMaker.Infrastructure/ExamMaker.Infrastructure.csproj \
            --configuration Release \
            --self-contained \
            --target-runtime linux-arm64 \
            --output dist/release/efbundle \
            --force
          chmod +x dist/release/efbundle

      - name: Package release archive and checksum
        id: package
        run: |
          SHORT_SHA="${GITHUB_SHA::12}"
          TIMESTAMP="$(date -u +%Y%m%d%H%M%S)"
          RELEASE_ID="${TIMESTAMP}-${SHORT_SHA}"
          ARCHIVE_NAME="exammaker-backend-${RELEASE_ID}.tar.gz"
          S3_KEY="backend/releases/${ARCHIVE_NAME}"

          cp infra/deploy/deploy-on-ec2.sh backend/dist/release/deploy-on-ec2.sh
          chmod +x backend/dist/release/deploy-on-ec2.sh

          mkdir -p dist-artifacts
          tar -czf "dist-artifacts/${ARCHIVE_NAME}" -C backend/dist/release .
          (cd dist-artifacts && sha256sum "${ARCHIVE_NAME}" > "${ARCHIVE_NAME}.sha256")

          echo "release_id=${RELEASE_ID}" >> "$GITHUB_OUTPUT"
          echo "archive_name=${ARCHIVE_NAME}" >> "$GITHUB_OUTPUT"
          echo "s3_key=${S3_KEY}" >> "$GITHUB_OUTPUT"

      - name: Save release archive as GitHub artifact
        uses: actions/upload-artifact@ea165f8d65b6e75b540449e92b4886f43607fa02 # v4.6.2
        with:
          name: backend-release-${{ steps.package.outputs.release_id }}
          path: |
            dist-artifacts/${{ steps.package.outputs.archive_name }}
            dist-artifacts/${{ steps.package.outputs.archive_name }}.sha256
          if-no-files-found: error
          overwrite: true
          retention-days: 30

      - name: Configure AWS credentials with OIDC
        uses: aws-actions/configure-aws-credentials@e3dd6a429d7300a6a4c196c26e071d42e0343502 # v4.0.2
        with:
          aws-region: ${{ env.AWS_REGION }}
          role-to-assume: ${{ vars.AWS_BACKEND_ROLE_ARN }}
          role-session-name: backend-deploy-${{ github.run_id }}

      - name: Upload release archive and checksum to S3
        run: |
          aws s3 cp "dist-artifacts/${{ steps.package.outputs.archive_name }}" \
            "s3://${BACKEND_ARTIFACTS_BUCKET}/${{ steps.package.outputs.s3_key }}" \
            --only-show-errors
          aws s3 cp "dist-artifacts/${{ steps.package.outputs.archive_name }}.sha256" \
            "s3://${BACKEND_ARTIFACTS_BUCKET}/${{ steps.package.outputs.s3_key }}.sha256" \
            --only-show-errors

      - name: Optional manual pre-migration RDS snapshot
        if: github.event_name == 'workflow_dispatch' && inputs.create_rds_snapshot == true
        run: |
          SNAP_ID="exammaker-dev-pre-mig-${GITHUB_SHA::8}-$(date -u +%Y%m%d%H%M%S)"
          echo "==> Creating manual pre-migration RDS snapshot '${SNAP_ID}'..."
          aws rds create-db-snapshot \
            --region "$AWS_REGION" \
            --db-instance-identifier "$RDS_INSTANCE_ID" \
            --db-snapshot-identifier "$SNAP_ID" >/dev/null
          echo "==> Waiting for RDS snapshot '${SNAP_ID}' to become available..."
          aws rds wait db-snapshot-available \
            --region "$AWS_REGION" \
            --db-snapshot-identifier "$SNAP_ID"
          echo "==> Snapshot '${SNAP_ID}' is available."

      - name: Deploy release and run migrations on EC2 via SSM Run Command
        env:
          RELEASE_ID: ${{ steps.package.outputs.release_id }}
          S3_KEY: ${{ steps.package.outputs.s3_key }}
          SKIP_MIGRATIONS: ${{ github.event_name == 'workflow_dispatch' && inputs.skip_migrations == true && '1' || '0' }}
        run: |
          EC2_INSTANCE_ID="$(aws ec2 describe-instances \
            --region "$AWS_REGION" \
            --filters "Name=tag:Name,Values=${EC2_TAG_NAME}" "Name=instance-state-name,Values=running" \
            --query "Reservations[].Instances[] | sort_by(@, &LaunchTime) | [-1].InstanceId" \
            --output text | tr -d '\r\n')"

          if [ -z "$EC2_INSTANCE_ID" ] || [ "$EC2_INSTANCE_ID" = "None" ]; then
            echo "ERROR: No running EC2 instance found with tag Name='${EC2_TAG_NAME}' in ${AWS_REGION}." >&2
            exit 1
          fi

          BOOTSTRAP_CMD="$(cat <<EOF
          set -euo pipefail
          TMP_WORK=\$(mktemp -d /tmp/exammaker-deploy.XXXXXXXXXX)
          trap 'rm -rf "\$TMP_WORK"' EXIT
          aws s3 cp "s3://${BACKEND_ARTIFACTS_BUCKET}/${S3_KEY}" "\$TMP_WORK/release.tar.gz" --region "${AWS_REGION}" --only-show-errors
          aws s3 cp "s3://${BACKEND_ARTIFACTS_BUCKET}/${S3_KEY}.sha256" "\$TMP_WORK/release.tar.gz.sha256" --region "${AWS_REGION}" --only-show-errors
          EXPECTED_SHA=\$(awk '{print \$1}' "\$TMP_WORK/release.tar.gz.sha256")
          ACTUAL_SHA=\$(sha256sum "\$TMP_WORK/release.tar.gz" | awk '{print \$1}')
          if [ "\$EXPECTED_SHA" != "\$ACTUAL_SHA" ]; then
            echo "ERROR: SHA256 checksum mismatch for release archive." >&2
            exit 1
          fi
          tar -xzf "\$TMP_WORK/release.tar.gz" -C "\$TMP_WORK" ./deploy-on-ec2.sh
          chmod +x "\$TMP_WORK/deploy-on-ec2.sh"
          ARCHIVE_PATH="\$TMP_WORK/release.tar.gz" \
          RELEASE_ID="${RELEASE_ID}" \
          AWS_REGION="${AWS_REGION}" \
          SSM_PREFIX="${SSM_PREFIX}" \
          SKIP_MIGRATIONS="${SKIP_MIGRATIONS}" \
          KEEP_RELEASES="${KEEP_RELEASES}" \
            "\$TMP_WORK/deploy-on-ec2.sh"
          EOF
          )"

          PARAMS_JSON="$(jq -nc --arg cmd "$BOOTSTRAP_CMD" '{commands: [$cmd]}')"
          COMMAND_ID="$(aws ssm send-command \
            --region "$AWS_REGION" \
            --document-name "AWS-RunShellScript" \
            --instance-ids "$EC2_INSTANCE_ID" \
            --comment "Deploy backend release ${RELEASE_ID}" \
            --timeout-seconds 600 \
            --parameters "$PARAMS_JSON" \
            --query "Command.CommandId" \
            --output text | tr -d '\r\n')"

          echo "==> Dispatched SSM Run Command (Release: ${RELEASE_ID}). Polling status..."
          STATUS="Pending"
          for _ in $(seq 1 120); do
            sleep 5
            INV_JSON="$(aws ssm get-command-invocation \
              --region "$AWS_REGION" \
              --command-id "$COMMAND_ID" \
              --instance-id "$EC2_INSTANCE_ID" \
              --output json 2>/dev/null || echo '{"Status":"Pending"}')"
            STATUS="$(jq -r '.Status // "Pending"' <<<"$INV_JSON")"
            case "$STATUS" in
              Pending|InProgress|Delayed)
                continue
                ;;
              *)
                break
                ;;
            esac
          done

          echo "==> SSM Command finished with status: ${STATUS}"
          echo "--- STDOUT ---"
          jq -r '.StandardOutputContent // ""' <<<"$INV_JSON"
          STDERR_CONTENT="$(jq -r '.StandardErrorContent // ""' <<<"$INV_JSON")"
          if [ -n "$STDERR_CONTENT" ]; then
            echo "--- STDERR ---" >&2
            printf '%s\n' "$STDERR_CONTENT" >&2
          fi

          if [ "$STATUS" != "Success" ]; then
            echo "ERROR: Backend deployment failed on EC2 (SSM status=${STATUS})." >&2
            exit 1
          fi
```



---

### 5. Database Migrations, GDPT 2018 Catalog Seed & First Admin Bootstrap

#### A. Automated Schema Migration & Catalog Seeding via `efbundle`

During Backend deployment on EC2, `deploy-on-ec2.sh` reads `/exammaker/dev/ConnectionStrings/ExamMaker` from SSM Parameter Store into memory and executes `./efbundle` **before** flipping `/opt/exammaker/current`:
- Applies all **13 domain tables**, snapshot immutability triggers (`exam_version_questions`), composite foreign keys, and partial unique indexes.
- Automatically **seeds the GDPT 2018 curriculum catalog** ([`docs/catalog-seed-draft.md`](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/docs/catalog-seed-draft.md)) comprising **4 academic departments**, **4 subjects** (*Mathematics, Physics, Chemistry, Biology*), and **82 curriculum topics** across grades 10–12.
- After `efbundle` succeeds and the symlink switches, the script restarts `exammaker-api` and `exammaker-worker` and probes `curl -fsS http://127.0.0.1:5000/health` for up to 30 seconds (automatically rolling back to the previous release if the health check fails).

#### B. Bootstrapping the First Administrator (`ExamMaker.Bootstrap` — the project specification section 3.3)

Because Cognito self-registration is disabled (`AllowAdminCreateUserOnly = true`) and no public API endpoint permits privilege escalation, the **first Administrator account** is provisioned once via the dedicated CLI tool `tools/ExamMaker.Bootstrap` ([`docs/a4-user-management.md`](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/docs/a4-user-management.md)):

```powershell
# Run once from an operator terminal (or on EC2) with DB & Cognito configuration loaded
$env:Bootstrap__Email = Read-Host "Admin email address able to receive invitation"
$env:Bootstrap__FullName = Read-Host "Admin full name"
dotnet run --project backend/tools/ExamMaker.Bootstrap
Remove-Item Env:Bootstrap__Email, Env:Bootstrap__FullName -ErrorAction SilentlyContinue
```

- Acquires the shared PostgreSQL advisory transaction lock and executes only when **zero admin records exist** in `users`.
- Calls Cognito `AdminCreateUser` (sending a temporary password invitation email), assigns the user to the `admin` group, and commits the corresponding `users` (`role = 'admin'`, `is_active = true`) and `audit_logs` records in a single transaction.
- The administrator signs in via Cognito Managed Login at `https://app.<your-domain>/`, changes the temporary password on first login, and provisions Department Heads (`head`) and Teachers (`teacher`) through `/admin/users`.

{{% notice tip %}}
**Section 5.10 Completion Checklist:**
1. `https://app.<your-domain>/` serves valid HTTPS through Nginx/Certbot with all 4 security headers and the `certbot-renew.timer` active.
2. Both `exammaker-api.service` (`127.0.0.1:5000`) and `exammaker-worker.service` run cleanly, loading parameters from `/exammaker/dev`.
3. `efbundle` has initialized all 13 tables + seeded 4 departments / 4 subjects / 82 topics, and the first Admin account has been bootstrapped.
{{% /notice %}}

The complete YAML above is copied from project revision `27c2ce7`; it belongs to the application repository, not this report website. Set repository variables for the deployment environment. A comment-only `run:` step is not deployment evidence. CI and the two deployment workflows are independently triggered on pushes to `main`; the deploy workflows do not automatically wait for CI through cross-workflow `needs`/`workflow_run`.


See host screenshots in [section 5.9](../5.9-ec2-ssm-runtime/) and bucket screenshots in [section 5.4](../5.4-iam-and-s3/). Actions evidence is linked in [section 5.13](../5.13-operational-evidence/); a reused screenshot is not another test run.
