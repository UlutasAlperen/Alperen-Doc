---
title: "docker-compose-services"
weight: 3
---
# Services

Docker Compose refers to the various things that run in a given stack as [**services**](https://docs.docker.com/reference/compose-file/services/). For our purposes, that basically means each **container** that we run will be represented by a service. Here's a basic example:

```yaml
services:
  web:
    image: nginx
    ports:
      - "8080:80"
    volumes:
      - ./index.html:/usr/share/nginx/html/index.html
  cache:
    image: redis
```

This declares two services, `web` and `cache`. The `web` service uses an off-the-shelf [nginx](https://nginx.org/) image for its container, and the `cache` service uses [Redis](https://redis.io/open-source/). We wouldn't need a `Dockerfile` for either of those.

`web` also has a port mapping, `8080:80`, which means that `localhost:8080` on our local machine will forward to port `80` (HTTP) in the nginx container. And there's a volume mapping, which takes `index.html` in the same directory as the `compose.yaml` file (`./`) and makes it the default `index.html` that nginx responds with. So when you visit `http://localhost:8080`, you'll see the contents of `./index.html`.

## `docker compose up`

Once you have everything defined in `compose.yaml`, you can launch it by running `docker compose up`. It'll download or build the container images and run them with whatever config values you set, like `ports` and `volumes`.

```sh
docker compose up
# Everything downloads and builds, spins up
# Command stays running; you see all events live
```

When you run this, your terminal session will stay in the `docker compose` command. That can be convenient, especially for testing, if you want to see everything that happens in the running containers. But as soon as you stop the command with Ctrl+C, _all the containers will stop_. We'll learn a way of avoiding that soon.

## Installing Docker Compose

If you installed Docker any time recently in any of the common ways – like [Docker Desktop](https://docs.docker.com/desktop/) or [OrbStack](https://orbstack.dev/) – then **you should have Compose installed already**. To verify:

```sh
docker compose version
```

For any `docker` command to work, including `docker compose`, you need to have the Docker daemon running. That usually means launching Docker Desktop.

Certain Docker installations, particularly on Linux, may not come with Compose built-in. If you're in that situation, see the [Docker Compose installation instructions](https://docs.docker.com/compose/install/).

## Assignment

 **Let's create that, this time using Docker Compose.**

1. Ensure you have Docker Compose installed and accessible. This should print something like `Docker Compose version vN.N.N`:
```bash
docker compose version
```

2. Create a new directory named `caddy-compose` and `cd` into it.

3. Create a `compose.yaml` file with the following contents:
```yaml
services:
  caddy1:
    image: caddy
    ports:
      - "8881:80"
    volumes:
      - ./index1.html:/usr/share/caddy/index.html
  caddy2:
    image: caddy
    ports:
      - "8882:80"
    volumes:
      - ./index2.html:/usr/share/caddy/index.html
```

4. Create an `index1.html` file with the following contents:
```html
<!doctype html>
<title>Hello from Caddy 1</title>
Oh, hi Mark
```

5. Create an `index2.html` file with the following contents:
```html
<!doctype html>
<title>Hello from Caddy 2</title>
You're tearing me apart Lisa
```
6. Launch everything:
```bash
docker compose up
```

7. Leave the `docker compose` command running. Either visit `http://localhost:8881` in a web browser, or `curl` it from another terminal session. You should get a page titled `Hello from Caddy 1`.
8. Either visit `http://localhost:8882` in a web browser, or `curl` it from another terminal session. You should get a page titled `Hello from Caddy 2`.
9. Still leave the `docker compose` command running!

# Detached Mode

Running `docker compose up` in the foreground is great when you want to watch container output live, but it ties up your terminal – and hitting Ctrl+C or accidentally closing the terminal session kills the entire stack.

Good thing `docker compose up` has a [detached mode](https://docs.docker.com/reference/cli/docker/compose/up/): add `--detach` or `-d`. This is just like how we used `docker run -d` before.

```sh
docker compose up -d
```