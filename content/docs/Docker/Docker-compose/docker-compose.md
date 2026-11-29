---
title: "docker-compose"
weight: 1
---
# Docker Compose

Three containers, a shared network, and several file mounts. That's a lot to keep track of when you manage each piece manually.

Fortunately, there's a better way: [Docker Compose](https://docs.docker.com/compose/intro/compose-application-model/). Compose lets us describe a multi-container application, along with its networking, storage, and configuration, _in a single YAML file_. Then we can spin the whole stack up or tear it down with one `docker compose` command.

For deploying a complex, production application stack to the internet, you'll probably reach for [Kubernetes](https://kubernetes.io/) rather than Docker Compose. Compose isn't meant to replace a full orchestrator, but it _is_ a great fit for running multi-container setups locally on your own machine.

In this chapter, we'll cover the basics of Docker Compose: how to write the `compose.yaml` file that declares a setup, and the main principles and gotchas to keep in mind when designing applications this way.

## Dockerfile vs. `compose.yaml`

One of the most important things to understand about Docker Compose is that it does _not_ replace the `Dockerfile`. A `Dockerfile` defines how to **build** a single image. With Compose, you'll still write a `Dockerfile` for any custom image your setup needs.

If you want to use an _off-the-shelf_ Docker image like `caddy` in a Compose setup, you don't need a `Dockerfile` for it. We'll show how this works a bit later.

Instead of replacing Docker primitives, Compose adds a `compose.yaml` file on top. That file declares how to **run and connect** all the pieces of a multi-container setup – containers, networks, volumes – so you can treat the whole stack as one system.

`compose.yaml` also gets added to version control alongside your `Dockerfile`s and app code. That makes it easy for anyone who clones the repo to use the same setup.