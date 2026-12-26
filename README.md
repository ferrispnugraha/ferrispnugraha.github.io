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

After installing Docker for your OS (see [Prerequisites](#prerequisites)):

```bash
git clone https://github.com/ferrispnugraha/ferrispnugraha.github.io.git
cd ferrispnugraha.github.io
docker compose -f docker-local.yml up --build -d
docker compose -f docker-local.yml logs --tail 30
# wait for "Server address: http://0.0.0.0:8080", then open http://localhost:8080
```

If your Linux user was just added to the `docker` group and the socket reports permission denied, log out and back in, or wrap the compose commands with `sg docker -c '...'`.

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

```bash
# Recommended: build locally
docker compose -f docker-local.yml up --build -d

# Optional: prebuilt image, when accessible
docker compose up -d
```

The server only starts after the initial build completes (~20–30s). Verify it is ready:

```bash
docker compose -f docker-local.yml ps          # local build
docker compose -f docker-local.yml logs --tail 30
# or, when using the prebuilt image:
# docker compose ps
# docker compose logs --tail 30
# ready when you see: Server address: http://0.0.0.0:8080
```

### Stop

The stop command must match the file used to start — each creates its own container
(`...-jekyll-1` vs `...-jekyll_custom-1`), and using the wrong one leaves the other
running and holding port 8080:

```bash
docker compose down                        # stops the prebuilt-image container (started via docker-compose.yml)
docker compose -f docker-local.yml down    # stops the locally-built container (started via docker-local.yml)
```

### Deploy

Automated via GitHub Actions (`.github/workflows/deploy.yml`): pushing to `main`
triggers `bundle exec jekyll build` (Ruby 3.2.2) and deploys `_site/` to GitHub
Pages via `JamesIves/github-pages-deploy-action`. No manual docker step is needed
for deployment — docker is for local testing only.

In case of deployment or workflow issue, please refer to al-folio repository and
[this issue](https://github.com/alshedivat/al-folio/issues/1398)
