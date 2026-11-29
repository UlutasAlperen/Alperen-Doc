---
title: "Docker Compose"
weight: 10
bookCollapseSection: true
---

# Docker Compose

[Docker Compose](https://docs.docker.com/compose/) birden fazla container, network ve volume'den oluşan uygulamaları tek bir `compose.yaml` (`docker-compose.yml`) dosyasında tanımlayıp tek komutla yönetmemizi sağlar.

## Docker Compose konular

1. [docker-compose](docker-compose/) = Docker Compose nedir, `Dockerfile` vs `compose.yaml` farkı
2. [docker-compose-basic](docker-compose-basic/) = Tier-1 ve Tier-2 `docker-compose.yml` parametreleri ve temel komutlar (cheat-sheet)
3. [docker-compose-services](docker-compose-services/) = `services` tanımı, `docker compose up` ve detached mode (`-d`)
4. [docker-default-network](docker-default-network/) = Otomatik oluşturulan default bridge network ve Caddy load balancer örneği
5. [docker-compose-projects](docker-compose-projects/) = Compose project kavramı, kaynak isimlendirme, `docker compose ps` ve `docker compose ls`
6. [docker-compose-managing](docker-compose-managing/) = `docker compose stop` vs `docker compose down` farkı
7. [docker-compose-projects-lifecycle](docker-compose-projects-lifecycle/) = Proje yaşam döngüsü özeti (`up`, `down`, `start`, `stop`)
8. [docker-compose-logs](docker-compose-logs/) = `docker compose logs` (`-n`, `-t`, `-f`) ve `docker compose restart`
9. [docker-compose-building-images](docker-compose-building-images/) = `build:` anahtarı ile `Dockerfile` üzerinden imaj derleme (`goserver` örneği)
10. [docker-compose-environment-variables](docker-compose-environment-variables/) = `environment:` bloğu, `Dockerfile` `ENV` ezme ve `env_file` (`.env`) kullanımı
11. [docker-compose-rebuilding-services](docker-compose-rebuilding-services/) = `docker compose up -d --build` ve `docker compose build` ile servisleri yeniden derleme
12. [docker-compose-volumes](docker-compose-volumes/) = Named volumes vs bind mounts, iki parçalı volume söz dizimi, Ghost blog ile veri kalıcılığı
13. [var-olan-volume-uzerine-docker-compose](var-olan-volume-uzerine-docker-compose/) = Var olan bir Docker volume'ünü `external: true` ile Compose projesine bağlama
14. [docker-compose-cleanup](docker-compose-cleanup/) = `docker compose down --volumes` ve sistem genelinde temizlik (`docker system/volume prune`)
15. [docker-compose-healthcheck-depends-on](docker-compose-healthcheck-depends-on/) = `healthcheck` (`pg_isready`) ve `depends_on` (`service_healthy`, `service_completed_successfully`) ile başlangıç sırası
16. [docker-compose-custom-networks](docker-compose-custom-networks/) = Frontend/backend ağ izolasyonu (`internal: true`) ve ortak reverse proxy ağı (`external: true`)
17. [docker-compose-override-profiles](docker-compose-override-profiles/) = Çoklu ortam dosyaları (`-f`, `override`), `profiles` ve YAML anchors (`x-`)
18. [docker-compose-watch](docker-compose-watch/) = `develop.watch` (`sync`, `sync+restart`, `rebuild`) ile canlı geliştirme akışı
19. [docker-compose-operations-exec-run](docker-compose-operations-exec-run/) = `exec` vs `run --rm` farkı, kesintisiz `pull` güncelleme akışı, `stats`/`top`/`cp`
20. [docker-compose-hardening-limits](docker-compose-hardening-limits/) = `127.0.0.1` port bind, `read_only`, `cap_drop`, `no-new-privileges`, `secrets`, CPU/RAM ve log limitleri
