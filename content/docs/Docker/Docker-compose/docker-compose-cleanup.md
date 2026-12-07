---
title: "Docker Compose Cleanup"
weight: 19
---
# Cleanup

Docker-managed volumes are ordinarily left alone by `docker compose down` – and for good reason. When you genuinely want a thorough cleanup that removes volumes too, pass the `--volumes` flag:

```sh
docker compose down --volumes
```

The [`--volumes` flag](https://docs.docker.com/reference/cli/docker/compose/down/#options) (short form `-v`) tells Compose to delete any _named_ volumes declared in the top-level `volumes` block of the current `compose.yaml`, along with any [_anonymous_ volumes](https://docs.docker.com/engine/storage/volumes/#named-and-anonymous-volumes) attached to the project's services.

This is a more destructive command. Use it only when you're intentionally resetting a project or cleaning up data you know you don't need anymore.

Seriously, don't get in the habit of adding `-v` as a matter of course. It'll burn you at some point.

## What `down --volumes` Leaves

Even with `--volumes`, `docker compose down` still leaves several things untouched:

- **Host files** – `compose.yaml` and any bind-mounted files on your host machine are never deleted by `docker compose down`, regardless of flags.
- **Container images** – pulled and built images stay cached locally (unless you explicitly pass `--rmi`).
- **Other projects** – `down` only ever removes resources belonging to the _current project_.

Plain `docker compose down` is meant to be low-risk. Adding `--volumes` means removing some data, but it's still scoped to one project.

## System-Level Pruning

Over time, Docker accumulates cruft across all the projects you work on. Below are the main system-level pruning commands worth knowing. _Use any of these with great care_.

- [`docker system prune`](https://docs.docker.com/reference/cli/docker/system/prune/): Removes all stopped containers, unused networks, dangling images (with a `<none>` tag) left behind by rebuilds, and dangling build cache. This leaves tagged images and all volumes.
- `docker system prune -a`: Same as the above, plus **all unused images** (even tagged ones) and all unused build cache. This still doesn't touch volumes.
- `docker system prune --volumes`: Same as default `system prune`, plus unused _anonymous_ volumes. (_Unlike `docker compose down --volumes`, this leaves named volumes alone_.)
- [`docker volume prune`](https://docs.docker.com/reference/cli/docker/volume/prune/): Removes only unused anonymous volumes.
- `docker volume prune -a`: Removes _all_ unused volumes, whether named or anonymous.

If you find this overwhelming, don't worry – it's _hella confusing_. Docker creates many kinds of resources on the host system and offers an equally wide range of cleanup commands. **When in doubt, stick to the plain forms of `docker compose down` and default `docker system prune`.**

## example

**Tear down your `ghost-compose` project, including its named volume, and prune dangling Docker cruft** before moving to the next chapter.

1. From the `ghost-compose` directory, take the project down while removing its volume:
```bash
docker compose down --volumes
```

2. Confirm that the cleanup worked:
    - `docker compose ps -a` shows no `ghost` container.
    - `docker network ls` no longer lists `ghost-compose_default`.
    - `docker volume ls` no longer lists `ghost-compose_ghost-data`.
	
3. Run `docker compose ls` and make sure none of this chapter's projects – `caddy-compose`, `goserver`, `ghost-compose` – are still up. If anything is running, use `docker compose down` in the relevant project directory.

4. Check for dangling images left behind from earlier rebuilds (like when you rebuilt `goserver`):
```sh
docker images -f dangling=true
```

5. Run a normal system prune (_without_ `-a` or `--volumes`) and confirm at the prompt:
```bash
docker system prune
```

6. Run `docker images -f dangling=true` again. There should be no more `<none>` images.
7. Run `docker images` to confirm that your tagged cached images (like `caddy` and `ghost`) are _still intact_.