---
title: "docker-compose-rebuilding-services"
weight: 11
---
# Rebuilding Services

So far, we've used a couple of different commands to make Docker Compose pick up changes:

- **If we edited `compose.yaml`** (like adding an environment variable) → `docker compose up -d` detects the change and recreates the container.
- **If we edited a bind-mounted file** (like `Caddyfile`) → `docker compose restart` restarts the service so it reads the updated file.

But if we make changes to a `Dockerfile` or any application code or files that get copied into the image, Compose _will not detect that automatically_. Once the image exists in the local cache, running plain `docker compose up -d` or `docker compose restart` just reuses the old image!

To tell Compose explicitly to rebuild the image before recreating the container, add the [`--build` flag](https://docs.docker.com/reference/cli/docker/compose/up/):

```sh
docker compose up -d --build
```

You might be tempted to add the `--build` flag all the time just to be safe. But keep in mind: that's slower; Compose will rebuild _every_ service that has a `build` key; and it will litter your system with old images until you [prune](https://docs.docker.com/reference/cli/docker/system/prune/).

## Rebuild Without Deploying

If you want Compose to rebuild images but _not_ to create containers with them yet, you can run [`docker compose build`](https://docs.docker.com/reference/cli/docker/compose/build/). The fresh images will be used the next time you run `docker compose up -d`.

This can be useful for making sure a new image builds successfully while the current container stays running.

## Assignment

**Update `goserver`'s code and relaunch the service, making sure it rebuilds.**

1. In the `goserver` directory, edit `main.go` by adding a second paragraph element right below `<p>Hello from Docker! I'm a Go server.</p>`:
```html
<p>Running with Docker Compose!</p>
```
> Leave the existing `<p>` tag unchanged.

2. Recompile the Linux `goserver` binary. Remember, Docker does _not_ run `go build` for us here; `Dockerfile` copies the _prebuilt binary_ into the image.
```bash
GOOS=linux go build
```

3. Run `docker compose up -d` without any other flags. Then check `http://localhost:8992` with `curl` or a browser. Confirm that your new line is **not there yet** – Compose reused the cached image.

4. Now have Compose recreate the container while rebuilding the image:
```bash
docker compose up -d --build
```
5. Make another request to `http://localhost:8992` and confirm both lines appear, including: `Running with Docker Compose!`