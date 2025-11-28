# MEAN App — Containerized + CI/CD Ready

This package prepares your **crud-dd-task-mean-app** (frontend + backend) for containerized deployment with Docker, Docker Compose, Nginx reverse proxy, and a GitHub Actions CI/CD pipeline that builds and pushes Docker images to Docker Hub and deploys to an Ubuntu VM via SSH.

> **Before using**: replace the placeholder values (YOUR_DOCKERHUB_USERNAME, YOUR_FRONTEND_IMAGE, YOUR_BACKEND_IMAGE, VM_* secrets) with your real values as explained below.

## Included files
- `frontend/Dockerfile` — builds Angular frontend
- `backend/Dockerfile` — builds Node/Express backend
- `docker-compose.yml` — orchestrates frontend, backend, mongodb, nginx (for local/dev)
- `deploy/remote-docker-compose.yml` — docker-compose for the VM using Docker Hub images
- `nginx/nginx.conf` — reverse proxy config
- `.github/workflows/ci-cd.yml` — GitHub Actions pipeline to build/push and deploy via SSH
- `README.md` — this file
- `scripts/docker-login-and-push.sh` — helper (optional)
- `scripts/vm-setup-commands.sh` — commands to run on the VM to prepare environment
- `screenshots/` — placeholders where you can add screenshots requested by the task

## Quick workflow (high level)
1. Create a GitHub repo and push project (your app code + the files from this package).
   - Your repository URL: https://github.com/ganeshchinthakunta
2. Update the GitHub Actions workflow secrets:
   - `DOCKERHUB_USERNAME`
   - `DOCKERHUB_TOKEN` (or Docker Hub password)
   - `SSH_HOST` (your VM IP)
   - `SSH_USER` (e.g., ubuntu)
   - `SSH_KEY` (private key for SSH, newline preserved)
   - `REMOTE_COMPOSE_PATH` (e.g., `/home/ubuntu/deploy`)
3. Configure image names in `.github/workflows/ci-cd.yml` (or keep placeholders and set repo in Action env).
4. On the VM: install Docker, Docker Compose. Put `remote-docker-compose.yml` into `REMOTE_COMPOSE_PATH` and run `docker-compose up -d`.
5. Push code — GitHub Actions will build images, push them, SSH into VM and run `docker-compose pull && docker-compose up -d`.

## Replace these placeholders
- `YOUR_DOCKERHUB_USERNAME`
- `YOUR_FRONTEND_IMAGE` e.g. `youruser/frontend-repo:latest`
- `YOUR_BACKEND_IMAGE` e.g. `youruser/backend-repo:latest`
- `YOUR_GITHUB_REPO_URL` - used in instructions; not required in scripts.

## Using the archive
1. Extract this archive into the top-level of your `crud-dd-task-mean-app` repository (the same level as `frontend/` and `backend/` from the original project).
2. Edit files (Docker Hub username, image tags, and VM details).
3. Commit and push.

---

See the `README` sections below for the detailed file contents and purpose.
