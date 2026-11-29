---
title: "docker-compose-logs"
weight: 7
---
# Logs

Running a project in detached mode is convenient because you don't have to hold a terminal session hostage to it. The downside is that you won't necessarily see what's happening inside the containers. But there's an easy solution:

```sh
docker compose logs
```

[`docker compose logs`](https://docs.docker.com/reference/cli/docker/compose/logs/) prints the _entire terminal output_ (`stdout` and `stderr`) of _all services_ in the current project, in one combined text dump. Each line is prefixed with the name of the service that generated it. Still, it can be a lot to deal with at once.

If you add the name of a service, you can view logs for just that one:

```sh
docker compose logs load-balancer
```

## Last N Lines

Even one service can generate tons of log lines, especially if it's been running for a while. Sometimes you might just want to look at what's happened in a container _recently_ – for example, after an HTTP request fails with a `500` code.

You can tell `docker compose logs` to give you the _last N log items_ by adding the `-n` flag (long form `--tail`):

```sh
docker compose logs -n 20
docker compose logs -n 20 load-balancer
```

It works for either the combined logs or a single service.

## Timestamps

It can also help when troubleshooting a service to have log entries printed with their timestamps. Use the `-t` flag (long form `--timestamps`) for that:

```sh
docker compose logs -n 20 -t load-balancer
# Last 20 entries for load-balancer, timestamped
```

## Following Logs

Another _super handy_ feature is "follow mode," which attaches your terminal to the log stream and keeps it open so you can watch events as they happen. Just add the `-f` flag (long form `--follow`):

```sh
docker compose logs -f
docker compose logs -f load-balancer
```

Then press Ctrl+C when you're done watching.

I use this all the time. Running a project in detached mode and then following logs when needed is the best of both worlds.

## Restarting a Service

In this assignment, we're going to make a small change to the `Caddyfile`. You might think that running `docker compose up -d` again after that would incorporate any updates. But if `compose.yaml` doesn't change, Compose won't see any need to restart the containers!

Sometimes we need to tell Compose explicitly to restart a service. Run [`docker compose restart`](https://docs.docker.com/reference/cli/docker/compose/restart/), and Caddy will read the new version of our bind-mounted `Caddyfile` when the container comes back up:

```sh
docker compose restart load-balancer
```

Note, this stops and starts a container, but it _doesn't recreate it_. If you changed any values in `compose.yaml`, then `docker compose up -d` is what you want.

## Example

By default, Caddy logs only startup and shutdown events – not individual HTTP requests. Adding the [`log` directive](https://caddyserver.com/docs/caddyfile/directives/log) to a `Caddyfile` makes Caddy emit JSON-formatted access logs.

**Enable HTTP access logging on `load-balancer` and inspect its logs.**

1. In your `caddy-compose` directory, update `Caddyfile` by adding `log` just above the `reverse_proxy` block:
```caddyfile
:80

log
reverse_proxy caddy1:80 caddy2:80 {
  lb_policy round_robin
}
```

2. Restart the load balancer service so it picks up the updated `Caddyfile`:
```sh
docker compose restart load-balancer
```

> Run `docker compose ps` and look at the `load-balancer` row. `CREATED` shows how long ago the container was created, while `STATUS` shows how long it's been running since the restart.

3. Send a few requests to `http://localhost:8880` with `curl`, then run `docker compose logs load-balancer`. You should see JSON log lines containing `"handled request"`.

You can also try running `docker compose logs -f load-balancer`, then making `curl` requests from another terminal and watching the log entries appear live!