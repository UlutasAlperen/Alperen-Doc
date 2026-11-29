---
title: "docker-compose-default-network"
weight: 12
---
# Default Network

A _huge_ benefit of Docker Compose is that it automatically creates a bridge network linking all the services in an application. This is called the [**default network**](https://docs.docker.com/compose/how-tos/networking/).

Services can communicate with each other by name, and we don't need to mess with `docker network create`. So if we want to take our two `caddy` servers, for example, and put them behind a load balancer (also using Caddy...), it requires very little config:

```yaml
services:
  caddy1:
    image: caddy
    volumes:
      - ./index1.html:/usr/share/caddy/index.html
  caddy2:
    image: caddy
    volumes:
      - ./index2.html:/usr/share/caddy/index.html
  load-balancer:
    image: caddy
    ports:
      - "8880:80"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
```

We remove the `ports` from `caddy1` and `caddy2`, making them accessible _only within the app's internal network_. Then we add a third service to act as the load balancer and expose it on port `8880`.

The only other thing we need is a tiny `Caddyfile` to tell the load balancer what to do. We can save this locally, then bind-mount it into the container at `/etc/caddy/Caddyfile`:

```caddyfile
:80

reverse_proxy caddy1:80 caddy2:80 {
  lb_policy round_robin
}
```

`load-balancer` can talk to `caddy1` and `caddy2` on port `80`, and it will distribute traffic between them with a [round-robin policy](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy#lb_policy).

If you need to set up more complex custom networking in a Compose application, that's possible. But the default network is usually sufficient.

## Example

**Put a Caddy load balancer in front of `caddy1` and `caddy2`** on the default network.

When you make changes to `compose.yaml`, they'll be incorporated the next time you run `docker compose up -d`.

1. In your `caddy-compose` directory, update `compose.yaml` to _remove_ `ports` from `caddy1` and `caddy2`.
2. Add a `load-balancer` service in `compose.yaml`.
    - Have it also use the `caddy` image.
    - Map container port `80` to host port `8880`.
    - Add a volume mount, mapping `./Caddyfile` to `/etc/caddy/Caddyfile`.
3. Create a `Caddyfile` that listens on `:80` and round-robins requests between `caddy1:80` and `caddy2:80`.
4. Run `docker compose up -d` to apply the changes. If port `8880` is still in use by an old container from the Networks chapter, **stop and remove it** first.
5. Run `curl http://localhost:8880` a few times and confirm the responses alternate between `Hello from Caddy 1` and `Hello from Caddy 2`.
6. Confirm that `http://localhost:8881` and `http://localhost:8882` no longer respond directly from your host machine.