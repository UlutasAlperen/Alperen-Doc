---
title: "docker-compose-environment-variables"
weight: 10
---
# Environment Variables

One advantage of letting Compose build and run your images is that `compose.yaml` gives you a clean place to declare runtime [environment variables](https://docs.docker.com/compose/how-tos/environment-variables/set-environment-variables/):

```yaml
services:
  api:
    build: .
    environment:
      PORT: "8080"
      LOG_LEVEL: debug
```

If you hardcode configuration in a `Dockerfile` – as we did earlier – you need to rebuild the image every time a value changes. Passing variables on the command line with `docker run -e FOO=BAR` also works (technically...), but it gets clunky _fast_.

Declaring env vars in `compose.yaml` is another "best of both worlds" setup: config is easy to track _and_ decoupled from container images. When you change a variable and rerun `docker compose up -d`, Compose recreates the container with the new config without rebuilding the image.

## Overriding `Dockerfile`

If a `Dockerfile` sets an `ENV` value and `compose.yaml` sets the same variable under `environment`, **Compose wins**. It works just like overriding a `Dockerfile`'s `ENV` default with `docker run -e`.

## Environment Files

You _definitely_ don't want secrets like API keys and database passwords in your `Dockerfile` or `compose.yaml`, since these files live in version control. Instead, you can put secrets in a gitignored `.env` file and load them into a Compose service with [`env_file`](https://docs.docker.com/compose/how-tos/environment-variables/set-environment-variables/#use-the-env_file-attribute):

```yaml
services:
  api:
    build: .
    environment:
      PORT: "8080"
      LOG_LEVEL: debug
    # A gitignored file for API keys etc.
    env_file: .env
```

## Example

The `Dockerfile` for `goserver` hardcodes `ENV PORT=8991`. Let's change that value by overriding it without touching the `Dockerfile`. **Configure `goserver` to listen on port `8992` using `environment` in `compose.yaml`.**

1. In the `goserver` directory, leave `Dockerfile` **as-is**.
2. Add an `environment` block under `server` in `compose.yaml`, setting `PORT` to `"8992"`.
3. Update `server`'s `ports` mapping from `"8991:8991"` to `"8992:8992"`.
4. Apply the changes:
```sh
docker compose up -d
```
> Notice that Compose recreates the `server` container right away without rebuilding the image.

5. Verify that `http://localhost:8992` responds with: `Hello from Docker! I'm a Go server.`
6. Also confirm that `http://localhost:8991` no longer responds.