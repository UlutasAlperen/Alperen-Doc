---
title: "docker-compose-projects"
weight: 4
---
# Compose Projects

We've been using different words for the stuff that gets defined in a `compose.yaml` – like "application" and "stack." That's okay, but Docker Compose's official term for this is a **project**.

Compose groups all the containers, networks, and volumes from a `compose.yaml` file into a project, which is [named after its directory by default](https://docs.docker.com/compose/how-tos/project-name/). Our current directory is `caddy-compose`, so that's also our project name.

The project name is used in two ways:

- **Prefixing resources** so multiple Compose stacks on your machine don't collide; containers get names like `caddy-compose-caddy1-1`, and the default network is `caddy-compose_default`.
- **Scoping commands** like `docker compose ps` and `docker compose logs` to the project _in your current directory_, so you can manage one application without touching anything else running in Docker.

If you want to set a different name for a Compose project, you can either add a top-level `name` field in `compose.yaml`, or use the `-p` flag when running `docker compose up`. But the directory name is usually fine.

## Checking Project Status

[`docker compose ps`](https://docs.docker.com/reference/cli/docker/compose/ps/) lists the running containers _for this project_, along with their status and published ports:

```sh
docker compose ps
```

Unlike `docker ps`, which shows every running container on your machine, `docker compose ps` filters down to just the services defined in the current `compose.yaml`.

## Listing All Projects

If you want to see _every_ active Compose project across your machine – from any directory – use [`docker compose ls`](https://docs.docker.com/reference/cli/docker/compose/ls/):

```sh
docker compose ls
```

## example

**Inspect your running `caddy-compose` project.**

1. From the `caddy-compose` directory, run `docker compose ps`. Confirm all three services are running (`caddy1`, `caddy2`, `load-balancer`), with only `load-balancer` publishing port `8880`.
2. Run `docker compose ls` and confirm `caddy-compose` appears as a running project. (_If you see anything else running, you might want to look into what it is..._)
3. Run `docker network ls` and find `caddy-compose_default`. Notice how the network name starts with your project name, `caddy-compose`.
