
# Starting project

## Prerequisites

| Tool | Minimum version | Check |
|---|---|---|
| Docker Engine | 20.10 | `docker --version` |
| Docker Compose | v2 (the `docker compose` plugin, not the old `docker-compose`) | `docker compose version` |
| Git | any | `git --version` |

- Docker 20.10+ is required: the containers run as a non-root user but listen on port 80, which older versions do not allow.
- On Linux, your user must be able to run Docker without `sudo` (be in the `docker` group): `docker ps` should work.
- Ports **80** (poll) and **3000** (result) must be free on your machine. Check with `ss -tlnp | grep -E ':(80|3000) '`: no output means they are free.

## Create your own .env

Create two `.env`\
One in `./poll` and another in `./result`\
Copy each `.env.example` in your `.env`, and replace variables by your personal values.

## Build project in different environnements
**DEV** 
```bash
docker compose -f docker-compose.dev.yaml up -d --build
```

**PROD** 
```bash
docker compose up -d --build
```

