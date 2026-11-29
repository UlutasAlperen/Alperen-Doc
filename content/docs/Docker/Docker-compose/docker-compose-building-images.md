---
title: "docker-compose-building-images"
weight: 8
---
# Building Images

So far we've kept things simple with off-the-shelf images like Caddy and nginx. All we had to do in `compose.yaml` was list the image name for each service. Frankly, in the real world, plenty of services _are_ that simple – grab the official `caddy` image, mount a `Caddyfile`, and you're done. Compose doesn't fight you on that.

Often, however, you'll need to package your own code into an image (or customize a prebuilt one), which means writing a `Dockerfile`.

Compose handles this with the [`build` key](https://docs.docker.com/reference/compose-file/build/). In the common scenario where you have a single `Dockerfile` in the same directory as `compose.yaml`, you just point `build` at `.`:

```yaml
services:
  api:
    build: .
    ports:
      - "8080:8080"
  cache:
    image: redis
```

When you run `docker compose up -d`, Compose builds the `api` image from the local `Dockerfile`, pulls any prebuilt images like `redis` from a registry, and starts everything together.

If your `Dockerfile` lives in a subdirectory, you can pass that path directly, e.g. `build: ./api`. For even more control – say, a custom filename like `Dockerfile.dev` – `build` also accepts an [expanded block](https://docs.docker.com/reference/compose-file/build/#illustrative-example) with `context` and `dockerfile` fields.

## Example

we built a Go server (`goserver`) with a `Dockerfile`. Let's use that project here and let Compose handle building and running it for us.`u can find the file's bottom of the article`

**Wrap your `goserver` project with a `compose.yaml` file and launch it.**

1. `cd` into your `goserver` directory from earlier, and confirm that `main.go`, `go.mod`, and `Dockerfile` are still there.

2. Build a Linux binary of `goserver` to be copied into the container:
```bash
GOOS=linux go build
```

3. If any old `goserver` container is still using port `8991`, stop and remove it.

4. Create a `compose.yaml` file in the `goserver` directory, defining a service named `server`:
    - Set `build` to use the existing `Dockerfile`:
```yaml
build: .
```

  - Map container port `8991` to host port `8991`.
5. Build and start the service in detached mode:
```bash
docker compose up -d
```
6. Send a request to `http://localhost:8991` with `curl`, or visit that URL in a browser, and confirm you see: `Hello from Docker! I'm a Go server.`



### the file i use for this example

 #### main.go file
 
```go
package main

import (
	"fmt"
	"log"
	"net/http"
	"time"
)

func main() {
	m := http.NewServeMux()

	m.HandleFunc("/", handlePage)

	const port = "8991"
	srv := http.Server{
		Handler:      m,
		Addr:         ":" + port,
		WriteTimeout: 30 * time.Second,
		ReadTimeout:  30 * time.Second,
	}

	// this blocks forever, until the server
	// has an unrecoverable error
	fmt.Println("server started on", port)
	err := srv.ListenAndServe()
	log.Fatal(err)
}

func handlePage(w http.ResponseWriter, r *http.Request) {
	w.Header().Set("Content-Type", "text/html")
	w.WriteHeader(200)
	const page = `<html>
<head></head>
<body>
	<p> Hello from Docker! I'm a Go server. </p>
</body>
</html>
`
	w.Write([]byte(page))
}


```

#### dockerfile

```yaml
FROM debian:stable-slim

COPY goserver /bin/goserver

CMD ["/bin/goserver"]
```
