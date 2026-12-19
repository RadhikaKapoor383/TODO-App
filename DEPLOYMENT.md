# Docker, CI/CD and AWS deployment

This file explains the Docker setup, the GitHub Actions pipeline and how the app is deployed to an EC2 server.

## What was added

```
backend/Dockerfile
backend/.dockerignore
frontend/Dockerfile          (2 stages: build with node, serve with nginx)
frontend/nginx.conf          (serves React, forwards /api to the backend)
frontend/.dockerignore
docker-compose.yml           (local, builds from source)
docker-compose.prod.yml      (server, pulls images from Docker Hub)
.github/workflows/deploy.yml (the pipeline)
DEPLOYMENT.md
```

Two small changes in existing files:

1. `frontend/src/App.jsx`: `const API_URL = "/api/tasks";` (it was `http://localhost:5000/api/tasks`).
   A browser on someone else's machine cannot reach your localhost, so the frontend now calls a relative path and nginx forwards it to the backend.
2. `frontend/package.json`: added `"proxy": "http://localhost:5000"` so `npm start` still works on your laptop.

How requests flow:

```
Browser -> nginx (frontend container, port 80) -> /api/* -> backend container (5000) -> mongo container
```

## Clean up the repo first (one time)

`backend/node_modules` is committed to git (about 1900 files). It should not be. Remove it from git, the files stay on your disk:

```bash
git rm -r --cached backend/node_modules
git commit -m "stop tracking node_modules"
```

`.gitignore` already ignores it, so it will not come back.

## 1. Run with Docker locally

Docker Desktop must be running.

```bash
docker compose up --build
```

Open http://localhost:8080

Stop: `Ctrl+C`, then `docker compose down` (add `-v` to delete the database too).

Running without Docker still works as before: Mongo + `npm run dev` in backend, `npm start` in frontend.

## 2. Docker Hub

Create an account on hub.docker.com, then Account Settings > Security > New Access Token. Copy the token.

## 3. EC2 server

1. EC2 > Launch instance: Ubuntu 22.04, t2.micro, create a key pair (download the `.pem`).
2. Security group inbound rules: SSH (22) from your IP, HTTP (80) from anywhere.
3. Connect and install Docker:
   ```bash
   chmod 400 your-key.pem
   ssh -i your-key.pem ubuntu@<EC2_PUBLIC_IP>
   curl -fsSL https://get.docker.com | sudo sh
   sudo usermod -aG docker ubuntu
   exit
   ```
4. Log in again, then: `mkdir ~/app`

## 4. GitHub secrets

Repo > Settings > Secrets and variables > Actions > New repository secret:

| Secret | Value |
|---|---|
| DOCKERHUB_USERNAME | your Docker Hub username |
| DOCKERHUB_TOKEN | the access token |
| EC2_HOST | EC2 public IP |
| EC2_USER | `ubuntu` |
| EC2_SSH_KEY | whole `.pem` file, including the BEGIN and END lines |

## 5. Push

```bash
git add .
git commit -m "add docker and ci/cd"
git push
```

Open the Actions tab. Two jobs run:

1. `build-and-push` builds both images and pushes them to Docker Hub
2. `deploy` copies `docker-compose.prod.yml` to the server, pulls the new images and restarts the containers

When both are green, open `http://<EC2_PUBLIC_IP>`. That is the deployed URL.

The workflow only runs on pushes to `main`. If your branch is called `master`, change `branches: [main]` in the workflow.

## Useful commands on the server

```bash
docker ps
docker compose -f docker-compose.prod.yml logs -f
docker logs <container-name>
docker compose -f docker-compose.prod.yml down
```

## Problems you may hit

| Problem | Likely cause |
|---|---|
| Site does not open | port 80 not allowed in the security group |
| `Permission denied (publickey)` in the deploy job | `EC2_SSH_KEY` missing BEGIN/END lines, or wrong `EC2_USER` |
| docker permission denied in the deploy job | log out of the server and in again after `usermod` |
| Docker Hub login fails | used the password instead of the access token |
| Page opens but tasks do not load | backend crashed, check `docker logs` on the backend container |
| Old version still showing | pipeline not finished yet, or hard refresh the browser |

## Notes

- The backend reads `MONGO_URI`. In compose it is set to `mongodb://mongo:27017/todoapp`. `mongo` is the service name, Docker resolves it.
- Your `server.js` does not retry the Mongo connection, so the compose file waits for Mongo to be healthy before starting the backend (the `healthcheck` + `depends_on` part).
- The frontend Dockerfile uses `npm install`, not `npm ci`, because the lock file in `frontend/` is slightly out of sync with `package.json` and `npm ci` stops with an error.
- Stop or terminate the EC2 instance when you are done, so free tier hours are not used up.
