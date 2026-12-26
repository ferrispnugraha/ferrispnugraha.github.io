# ferrispnugraha.github.io
This is the repository of my [personal website](https://ferrispnugraha.github.io).

Inspired from [al-folio](https://github.com/alshedivat/al-folio)

## Local development (Docker)

Two compose files are available, both serving the site at http://localhost:8080 with live reload:

| File | Image | When to use |
|------|-------|-------------|
| `docker-local.yml` | Built from the local `Dockerfile` (`al-folio-local-docker`) | **Recommended** — works from a fresh clone; also use after changing `Gemfile`/`Dockerfile` |
| `docker-compose.yml` | Prebuilt from Docker Hub (`ferrispnugraha/personal`) | Optional fast start when the image is accessible |

### Quick start

After installing Docker for your OS (see [Prerequisites](#prerequisites)), clone the repository (skip this if you already have a checkout):

```bash
git clone https://github.com/ferrispnugraha/ferrispnugraha.github.io.git
cd ferrispnugraha.github.io
```

**Windows (PowerShell or WSL with Docker Desktop):**

```bash
docker compose -f docker-local.yml up --build -d
docker compose -f docker-local.yml logs --tail 30
# wait for "Server address: http://0.0.0.0:8080", then open http://localhost:8080
```

**Linux:**

```bash
# If your user is in the docker group and docker works without sudo:
docker compose -f docker-local.yml up --build -d
docker compose -f docker-local.yml logs --tail 30

# If Docker reports permission denied (for example, right after
# usermod -aG docker, before logging out and back in):
sg docker -c 'docker compose -f docker-local.yml up --build -d'
sg docker -c 'docker compose -f docker-local.yml logs --tail 30'
# wait for "Server address: http://0.0.0.0:8080", then open http://localhost:8080
```

### Prerequisites

#### Windows

1. Install [Docker Desktop](https://docs.docker.com/desktop/setup/install/windows-install/) with the WSL 2 backend.
2. Start Docker Desktop and verify from PowerShell or WSL:
   ```powershell
   docker compose version
   ```
3. Clone the repository and run the Docker commands below from the repository root.

#### Linux (Ubuntu/Debian/Linux Mint)

Install Docker Engine and the Compose v2 plugin:

```bash
sudo apt-get update
sudo apt-get install -y docker.io docker-compose-v2
sudo systemctl enable --now docker
sudo usermod -aG docker "$USER"
newgrp docker   # or log out and log back in
docker run --rm hello-world
```

If you have not logged out and back in yet and plain `docker` reports permission denied, prefix the Docker commands below with `sg docker -c '...'`, for example `sg docker -c 'docker compose -f docker-local.yml up -d'`.

If `docker-compose-v2` is not available in your distribution's repositories, install Docker from the [official Docker Engine instructions](https://docs.docker.com/engine/install/) instead.

Check that port 8080 is free before starting:

```bash
ss -ltnp | grep ':8080'
```

On Linux, the container writes generated files (`_site/`, `.jekyll-cache/`, `Gemfile.lock`) as root. After stopping the server, restore ownership if needed:

```bash
sudo chown -R "$USER:$USER" _site .jekyll-cache Gemfile.lock
```

### Start (build & run)

First run, or after changing `Dockerfile`/`Gemfile` (recommended local build):

```bash
docker compose -f docker-local.yml up --build -d
sg docker -c 'docker compose -f docker-local.yml up --build -d'   # Linux without an active docker group
```

Later starts reuse the built image and can omit `--build`:

```bash
docker compose -f docker-local.yml up -d
sg docker -c 'docker compose -f docker-local.yml up -d'           # Linux without an active docker group
```

Optional: use the prebuilt image when it is accessible:

```bash
docker compose up -d
sg docker -c 'docker compose up -d'                               # Linux without an active docker group
```

The server only starts after the initial build completes (~20–30s). Verify it is ready:

```bash
docker compose -f docker-local.yml ps          # local build
docker compose -f docker-local.yml logs --tail 30
sg docker -c 'docker compose -f docker-local.yml logs --tail 30'   # Linux without an active docker group
# or, when using the prebuilt image:
# docker compose ps
# docker compose logs --tail 30
# ready when you see: Server address: http://0.0.0.0:8080
```

### Stop

Stop with the same compose file you started with — each service has a different
container name (`...-jekyll-1` vs `...-jekyll_custom-1`), and stopping the wrong one
leaves the other running and holding port 8080:

```bash
# Windows, or Linux with the docker group active
docker compose -f docker-local.yml down    # local build (recommended)
docker compose down                        # prebuilt image, if used

# Linux without an active docker group
sg docker -c 'docker compose -f docker-local.yml down'
sg docker -c 'docker compose down'         # only if started with docker-compose.yml
```

### Deploy

Automated via GitHub Actions (`.github/workflows/deploy.yml`): pushing to `main`
triggers `bundle exec jekyll build` (Ruby 3.2.2) and deploys `_site/` to GitHub
Pages via `JamesIves/github-pages-deploy-action`. No manual docker step is needed
for deployment — docker is for local testing only.

In case of deployment or workflow issue, please refer to al-folio repository and
[this issue](https://github.com/alshedivat/al-folio/issues/1398)
