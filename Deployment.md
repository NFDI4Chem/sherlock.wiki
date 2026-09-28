# Deployment: Development Environment

This page explains how Sherlock gets from a commit on GitHub to the running development instance, and what you need to do to get your changes deployed.

| | |
|---|---|
| **Live instance** | https://sherlock.nmrxiv.org/ |
| **Docker Hub image** | [`nfdi4chem/sherlock`](https://hub.docker.com/repository/docker/nfdi4chem/sherlock/general) |
| **Hosting** | Virtual machine provisioned by the University of Jena |
| **Deployed branch** | `development` |
| **Image tag in use** | `dev` |
| **Deploy frequency** | Every 15 minutes (cron job on the server) |

---

## Overview

Deployment is **pull-based**. Two independent parts make it work:

1. **GitHub Actions** ([`.github/workflows/dev-build.yml`](../blob/development/.github/workflows/dev-build.yml)) builds a Docker image and pushes it to Docker Hub.
2. **A cron job on the VM** runs [`ops/deploy-script.sh`](../blob/development/ops/deploy-script.sh) every 15 minutes. It pulls the `dev` image and restarts the container if the image has changed.

GitHub never connects to the server. The server polls Docker Hub for new images.

```
 Developer                GitHub Actions                  Docker Hub                    Uni Jena VM
 ─────────                ──────────────                  ──────────                    ───────────
 merge / push   ───────►  "Build and Publish     ───────► nfdi4chem/sherlock:dev
 to development           image to DockerHub"             nfdi4chem/sherlock:<sha>
                          (amd64 + arm64 build)                    ▲
                                                                   |                   docker pull (every 15 min)
                                                                   └──────────────     cron → deploy-script.sh
                                                                                                 │
                                                                                                 ▼  
                                                                                       https://sherlock.nmrxiv.org/
```

---

## Part 1: CI build (`dev-build.yml`)

**Workflow name:** `Build and Publish to Development`

### Triggers

| Trigger | When |
|---|---|
| `push` to `development` | Automatically, on every push or merged PR into `development` |
| `workflow_dispatch` | Manually from the **Actions** tab. You must type `DEPLOY` in the `confirm` input, otherwise the job is skipped. |

### Concurrency

`cancel-in-progress: true` is set per workflow and branch. If you push again while a build is running, the older build is cancelled and only the latest commit is built.

### Steps

1. **Checkout** the repository.
2. **Set up QEMU** so images can be built for multiple architectures.
3. **Set up Docker Buildx**, which is needed for multi-platform builds and registry caching.
4. **Log in to Docker Hub** using the repository secrets `DOCKER_USERNAME` and `DOCKER_PASSWORD`.
5. **Build and push** from `./Dockerfile` for `linux/amd64` and `linux/arm64`.

### Tags produced

| Tag | Purpose |
|---|---|
| `nfdi4chem/sherlock:dev` | Moving tag. Always points to the latest `development` build. **The server deploys this tag.** |
| `nfdi4chem/sherlock:<commit-sha>` | Fixed tag for each commit. Use it to trace what is deployed or to roll back. |
| `nfdi4chem/sherlock:buildcache` | Build layer cache (`mode=max`) used to speed up later builds. Not a runnable image. |

---

## Part 2: Server deployment (`ops/deploy-script.sh`)

### Configuration

| Variable | Value |
|---|---|
| `PROJECT_DIR` | `/mnt/data/sherlock` (holds `docker-compose.yml`, `.env` and `data/`) |
| `COMPOSE_FILE` | `docker-compose.yml` |
| `SHERLOCK_IMAGE` | `nfdi4chem/sherlock:dev` |
| `LOG_FILE` | `/var/log/sherlock-deploy.log` |


Every 15 minutes, a cron job runs the deploy script from `/mnt/data/sherlock` and pulls the `nfdi4chem/sherlock:dev` image from Docker Hub. If the image has changed, it recreates only the sherlock container, and the MongoDB and PostgreSQL containers keep running. It then removes old, untagged images and records each step with a timestamp in `/var/log/sherlock-deploy.log`.

---

## How to get your changes deployed

1. **Create a feature branch** from `development`:
   ```bash
   git checkout development && git pull
   git checkout -b feature/my-change
   ```
3. **Open a pull request into `development`** and get it reviewed.
4. **Merge the PR.** This starts the *Build and Publish to Development* workflow.
5. **Watch the build** in the repository's **Actions** tab. The multi-arch build (especially arm64 under QEMU) can take a while.
6. **[Check Docker Hub](https://hub.docker.com/repository/docker/nfdi4chem/sherlock/general).** The `dev` tag and a tag matching your merge commit SHA should show a recent push time.
7. **Wait up to 15 minutes** for the next cron run on the server.
8. **Verify** at https://sherlock.nmrxiv.org/.

### Rebuilding without a new commit

Go to **Actions → Build and Publish to Development → Run workflow**, select `development`, type `DEPLOY` in the confirm field, and run it. The server picks up the new image on the next cron run.

---

## Changes that are *not* deployed automatically

The cron job only swaps the **Docker image** of the `sherlock` service. These changes need someone with server access to apply them manually in `/mnt/data/sherlock`:

| Change | Manual action on the server |
|---|---|
| `docker-compose.yml` (ports, volumes, new services, DB versions) | Update the file on the server, then `docker compose up -d` |
| New or changed environment variables | Edit `.env` on the server, then `docker compose up -d --force-recreate sherlock` |
| `ops/deploy-script.sh` itself | Copy the new version to the server |
| MongoDB or PostgreSQL image upgrades | Pull and recreate those services manually. Back up `data/` first. |
| Datasets (`data/nmrshiftdb`, `data/acd_labs_predictions`, `data/lsd/filters`) | Copy the files onto the server volumes |

---

## Operations and troubleshooting

**View deployment logs**
```bash
tail -n 100 /var/log/sherlock-deploy.log
```

**Deploy immediately without waiting for cron**
```bash
/mnt/data/sherlock/ops/deploy-script.sh
```

**Roll back to a previous build.** Every build is also tagged with its commit SHA:
```bash
docker pull nfdi4chem/sherlock:<old-sha>
docker tag  nfdi4chem/sherlock:<old-sha> nfdi4chem/sherlock:dev
cd /mnt/data/sherlock && docker compose up -d --force-recreate --no-deps sherlock
```
> The next cron run pulls `dev` from Docker Hub again and **overwrites this manual rollback**. For a rollback that sticks, revert the commit on `development` so CI publishes a fixed `dev` image.

---

## Maintainer

Nisha Sharma (nisha.sharma@uni-jena.de)
