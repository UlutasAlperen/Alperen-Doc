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

Birden fazla konteyner, ağ ve volume'den oluşan uygulamaları tek bir `compose.yaml` dosyasından yönetmek, derlemek ve prod/homelab ortamında güvenli şekilde çalıştırmak için kullandığım notlar ve hazır şablonlar:

- **Temeller & Başlangıç:** [docker-compose](docker-compose/docker-compose/), [docker-compose-basic (cheat-sheet)](docker-compose/docker-compose-basic/), [docker-compose-services](docker-compose/docker-compose-services/)
- **Yaşam Döngüsü & Loglar:** [docker-compose-projects](docker-compose/docker-compose-projects/), [docker-compose-managing (`stop` vs `down`)](docker-compose/docker-compose-managing/), [docker-compose-projects-lifecycle](docker-compose/docker-compose-projects-lifecycle/), [docker-compose-logs](docker-compose/docker-compose-logs/)
- **Build, Env & Canlı Geliştirme:** [docker-compose-building-images](docker-compose/docker-compose-building-images/), [docker-compose-environment-variables](docker-compose/docker-compose-environment-variables/), [docker-compose-rebuilding-services](docker-compose/docker-compose-rebuilding-services/), [docker-compose-watch](docker-compose/docker-compose-watch/)
- **Ağ & Kalıcı Veri (Volumes):** [docker-compose-default-network](docker-compose/docker-compose-default-network/), [docker-compose-custom-networks](docker-compose/docker-compose-custom-networks/), [docker-compose-volumes](docker-compose/docker-compose-volumes/), [var-olan-volume-uzerine-docker-compose](docker-compose/var-olan-volume-uzerine-docker-compose/)
- **Prod / Homelab, Güvenlik & Şablonlar:** [docker-compose-healthcheck-depends-on](docker-compose/docker-compose-healthcheck-depends-on/), [docker-compose-override-profiles](docker-compose/docker-compose-override-profiles/), [docker-compose-operations-exec-run](docker-compose/docker-compose-operations-exec-run/), [docker-compose-cleanup](docker-compose/docker-compose-cleanup/), [docker-compose-hardening-limits](docker-compose/docker-compose-hardening-limits/), [docker-compose-templates (Hazır Şablonlar)](docker-compose/docker-compose-templates/)

### Kurulum ve Operasyon

- [docker-kurulum-hardening-debian](docker-kurulum-hardening-debian/) = Debian'a güvenli kurulum, `daemon.json` hardening, iptables/UFW notları
- [docker-kurulum-hardening-rocky](docker-kurulum-hardening-rocky/) = Rocky'ye güvenli kurulum, firewalld + SELinux notları, Podman rootless karşılaştırması, `daemon.json` hardening
- [manage-docker-as-non-root-user](manage-docker-as-non-root-user/) = `docker` grubu, rootless notları, systemd ile boot'ta başlatma
