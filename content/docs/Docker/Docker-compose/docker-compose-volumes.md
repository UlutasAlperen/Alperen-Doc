---
title: "docker-compose-volumes"
weight: 14
---
## Named Volumes

When we set up Caddy earlier, we used **bind mounts** – mapping files that live on the host system directly into paths inside a container:

```yaml
services:
  load-balancer:
    image: caddy
    ports:
      - "8880:80"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
```

That was the right call for `Caddyfile` because it would be part of the project repo, saved in version control next to `compose.yaml`. Every time `load-balancer` starts, it reads the local config file.

Bind mounts aren't always the best fit, though. When a service manages _its own runtime data_ – like DB records or blog posts – it's usually better to let Docker handle the storage with a [**named volume**](https://docs.docker.com/reference/compose-file/volumes/).

## Two-Part Syntax

Configuring a named volume in `compose.yaml` takes two parts: **declaring the volume** in a top-level `volumes` section (_parallel_ to `services`), and **mounting** it inside the service that uses it.

```yaml
services:
  db:
    image: postgres
    volumes:
      - pg-data:/var/lib/postgresql/data

volumes:
  pg-data:
```

In this example, the `volumes` block declares `pg-data`. It doesn't specify anything else because we don't need extra config; we're just telling Compose to create the volume if it doesn't exist (or reuse it if it does). Then the `db` service mounts `pg-data` into Postgres's data directory.

Just like containers and the default network, Compose _prefixes_ named volumes with the project name. You'll end up with something like `myapp_pg-data`.

## Syntax Differences

Bind mounts and named volumes can look pretty similar under a service's `volumes` list. Pay close attention to the _host side_ of the mapping, to the left of the colon:

- **Bind mount:** Starts with an _explicit relative or absolute path_, for example `./Caddyfile` or `/etc/app/config`.

- **Named volume:** Uses a _bare volume name_ like `pg-data`, which matches an entry in the top-level `volumes` block.

If you put a volume name in a mapping that has no corresponding entry in the `volumes` block, `docker compose up` will immediately exit with an error.

That's Docker doing you a favor; you wouldn't want it to create a new volume because you made a typo.

Bind mounts are actually _riskier_ that way. If the exact path on the host side doesn't exist, Docker will happily create an empty directory for you. Then you'll be wondering why your service is broken.

## Volumes Persist

Running `docker compose stop`, or even `docker compose down`, does _not_ remove named volumes. Containers are meant to be ephemeral, created and destroyed as needed. **Application data is not that way.** Once a named volume exists, recreating containers with `down` and `up` automatically reattaches the same data.

Take care before deleting a Docker-managed volume! Once it's gone, the data inside is gone for good.

## Example

**Spin up a Ghost blog with a named volume in Compose, and make sure its data survives `docker compose down`.**

1. Create a new directory named `ghost-compose` and `cd` into it.
2. Create a `compose.yaml` file with a `ghost` service and a named volume:
    - Use the official `ghost` image.
    - Map host port `3001` to container port `2368`.
    - Set these `environment` variables:
        - `NODE_ENV`: `development`
        - `url`: `http://localhost:3001`
        - `database__connection__filename`: `/var/lib/ghost/content/data/ghost-dev.db`
    - Mount a named volume `ghost-data` at `/var/lib/ghost/content`, and declare `ghost-data:` under a top-level `volumes:` section.
3. Launch Ghost in detached mode:
```bash
docker compose up -d
```
> Give it a few seconds to finish booting (you can check `docker compose logs ghost` if it's still starting up).

4. Open `http://localhost:3001/ghost/#/setup` in your browser and set up the blog:
    - Site title: `Industrial Society and Its Future`
    - Fill in any name, email (e.g. `docker@test.com`), and password (`dario dickson `).
5. Visit `http://localhost:3001` and confirm that `Industrial Society and Its Future` appears. Also run `docker volume ls` and look for `ghost-compose_ghost-data`.
6. Tear down the project:
```bash
docker compose down
```

7. Run `docker volume ls` again to verify that `ghost-compose_ghost-data` hasn't been removed.
8. Spin the project back up:
```bash
docker compose up -d
```

9. Refresh `http://localhost:3001` (or `curl http://localhost:3001`) and confirm that `Industrial Society and Its Future` is still there.