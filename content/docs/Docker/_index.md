---
title: "Docker"
weight: 3
bookCollapseSection: true
---
[Docker](https://docs.docker.com/) is _the_ container platform. Nearly every DevOps workflow uses it to package, ship and run applications. I use Docker to:

- Package apps with their dependencies into portable images
- Run isolated containers across homelab and production
- Persist state with volumes and connect containers with networks
- Ship images via registries (Docker Hub) into deployment pipelines
- And much more

## Docker konular

1. [docker-kurulum-hardening-debian](docker-kurulum-hardening-debian/)
2. [manage-docker-as-non-root-user](manage-docker-as-non-root-user/)
3. [docker-containers-images](docker-containers-images/)
4. [docker-volumes](docker-volumes/)
5. [docker-build](docker-build/)
6. [optimize-container-images-with-multi-stage-builds](optimize-container-images-with-multi-stage-builds/)
7. [docker-network](docker-network/)
8. [docker-exec-shell](docker-exec-shell/)
9. [docker-logs](docker-logs/)
10. [Docker Compose](docker-compose/)
11. [docker-publish](docker-publish/)
12. [docker-kurulum-hardening-rocky](docker-kurulum-hardening-rocky/)
13. [docker-distroless-container-images](docker-distroless-container-images/)

### Temeller

- [docker-containers-images](docker-containers-images/) = Container ve image kavramları, `docker run`, `docker ps`, `docker stop`
- [docker-volumes](docker-volumes/) = `docker volume create/ls/inspect`, Ghost örneği ile kalıcı veri
- [docker-exec-shell](docker-exec-shell/) = `docker exec`, interactive shell (`-it /bin/sh`)
- [docker-network](docker-network/) = `--network none`, custom bridge network, Caddy load balancer
- [docker-logs](docker-logs/) = `docker logs -f --tail`, `docker stats`, `docker top`, resource limits

### Build ve Publish

- [docker-build](docker-build/) = Dockerfile yazma, `docker build -t`, Go/Python server dockerize etme, `ENV PORT`
- [optimize-container-images-with-multi-stage-builds](optimize-container-images-with-multi-stage-builds/) = Multi-stage build ile Go (~800MB+ → 15-20MB) ve TypeScript image optimizasyonu, `COPY --from`
- [docker-distroless-container-images](docker-distroless-container-images/) = distroless image hiyerarşisi (`static` → `base` → `cc` → runtimes), `FROM scratch` karşılaştırması, `trivy` ile CVE taraması, `:nonroot`/`:debug` tag'leri, Chainguard/Chisel alternatifleri
- [docker-publish](docker-publish/) = Docker Hub'a `docker push/pull`, tag (`latest` vs semver), deployment pipeline

### [Docker Compose](docker-compose/)

1. [docker-compose](docker-compose/docker-compose/) = Docker Compose giriş, `Dockerfile` vs `compose.yaml`
2. [docker-compose-basic](docker-compose/docker-compose-basic/) = Tier-1 / Tier-2 `docker-compose.yml` parametreleri ve temel komutlar
3. [docker-compose-services](docker-compose/docker-compose-services/) = `services` tanımı, `docker compose up` ve detached mode (`-d`)
4. [docker-default-network](docker-compose/docker-default-network/) = Otomatik default bridge network ve Caddy load balancer
5. [docker-compose-projects](docker-compose/docker-compose-projects/) = Project kavramı, kaynak isimlendirme, `docker compose ps` ve `ls`
6. [docker-compose-managing](docker-compose/docker-compose-managing/) = `docker compose stop` vs `docker compose down`
7. [docker-compose-projects-lifecycle](docker-compose/docker-compose-projects-lifecycle/) = Yaşam döngüsü özeti (`up`, `down`, `start`, `stop`)
8. [docker-compose-logs](docker-compose/docker-compose-logs/) = `docker compose logs` (`-n`, `-t`, `-f`) ve `docker compose restart`
9. [docker-compose-building-images](docker-compose/docker-compose-building-images/) = `build:` ile `Dockerfile` üzerinden imaj derleme
10. [docker-compose-environment-variables](docker-compose/docker-compose-environment-variables/) = `environment:`, `Dockerfile` `ENV` ezme ve `env_file` (`.env`)
11. [docker-compose-rebuilding-services](docker-compose/docker-compose-rebuilding-services/) = `docker compose up -d --build` ve `docker compose build`
12. [docker-compose-volumes](docker-compose/docker-compose-volumes/) = Named volumes vs bind mounts, Ghost blog ile veri kalıcılığı
13. [var-olan-volume-uzerine-docker-compose](docker-compose/var-olan-volume-uzerine-docker-compose/) = Var olan volume'ü `external: true` ile Compose'a bağlama
14. [docker-compose-cleanup](docker-compose/docker-compose-cleanup/) = `docker compose down --volumes` ve `docker system/volume prune`
15. [docker-compose-healthcheck-depends-on](docker-compose/docker-compose-healthcheck-depends-on/) = `healthcheck` ve `depends_on` (`service_healthy`, `service_completed_successfully`) ile başlangıç sırası
16. [docker-compose-custom-networks](docker-compose/docker-compose-custom-networks/) = Frontend/backend ağ izolasyonu (`internal: true`) ve ortak reverse proxy ağı (`external: true`)
17. [docker-compose-override-profiles](docker-compose/docker-compose-override-profiles/) = Çoklu ortam dosyaları (`-f`, `override`), `profiles` ve YAML anchors (`x-`)
18. [docker-compose-watch](docker-compose/docker-compose-watch/) = `develop.watch` (`sync`, `sync+restart`, `rebuild`) ile canlı geliştirme akışı
19. [docker-compose-operations-exec-run](docker-compose/docker-compose-operations-exec-run/) = `exec` vs `run --rm` farkı, kesintisiz `pull` güncelleme akışı, `stats`/`top`/`cp`
20. [docker-compose-hardening-limits](docker-compose/docker-compose-hardening-limits/) = `127.0.0.1` port bind, `read_only`, `cap_drop`, `no-new-privileges`, `secrets`, CPU/RAM ve log limitleri

### Kurulum ve Operasyon

- [docker-kurulum-hardening-debian](docker-kurulum-hardening-debian/) = Debian'a güvenli kurulum, `daemon.json` hardening, iptables/UFW notları
- [docker-kurulum-hardening-rocky](docker-kurulum-hardening-rocky/) = Rocky'ye güvenli kurulum, firewalld + SELinux notları, Podman rootless karşılaştırması, `daemon.json` hardening
- [manage-docker-as-non-root-user](manage-docker-as-non-root-user/) = `docker` grubu, rootless notları, systemd ile boot'ta başlatma
