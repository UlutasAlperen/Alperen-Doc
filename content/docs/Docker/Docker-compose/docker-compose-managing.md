---
title: "docker-compose-managing"
weight: 6
---
# Stop vs. Down

Compose gives you two ways to shut down a running project: `docker compose stop` and `docker compose down`. They sound similar, but they leave different things behind.

## `docker compose stop`

[`docker compose stop`](https://docs.docker.com/reference/cli/docker/compose/stop/) stops all running containers in the current project, **without removing them** and without touching the default network:

```sh
docker compose stop
```

This works just like `docker stop` – and it's also what happens when you hit Ctrl+C while running `docker compose up` in _non_-detached mode.

Stopped containers disappear from `docker compose ps`, but they **still show up in `docker compose ps -a`** with an `Exited` status, and you can bring them back up with `docker compose start` (or again `docker compose up`).

## `docker compose down`

[`docker compose down`](https://docs.docker.com/reference/cli/docker/compose/down/) goes further: it stops **and removes** the project's containers, and deletes the auto-created default network:

```sh
docker compose down
```

Use `down` when you're done with a project or want a clean slate. The next time you run `docker compose up -d`, Compose recreates the containers and default network fresh from `compose.yaml`.

Neither `stop` nor `down` removes pulled images or touches files on your host machine. Your `compose.yaml`, `Caddyfile`, and HTML files stay right where they are.