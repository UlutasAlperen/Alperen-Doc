---
title: "Docker Compose"
weight: 10
bookCollapseSection: true
---

# Docker Compose

Birden fazla konteyner, network ve volume'ü tek bir `compose.yaml` dosyasından yönetmek için kullandığım notlar.

## Docker Compose konular

1. [docker-compose](docker-compose/)
2. [docker-compose-basic](docker-compose-basic/)
3. [docker-compose-services](docker-compose-services/)
4. [docker-compose-projects](docker-compose-projects/)
5. [docker-compose-managing](docker-compose-managing/)
6. [docker-compose-projects-lifecycle](docker-compose-projects-lifecycle/)
7. [docker-compose-logs](docker-compose-logs/)
8. [docker-compose-building-images](docker-compose-building-images/)
9. [docker-compose-environment-variables](docker-compose-environment-variables/)
10. [docker-compose-rebuilding-services](docker-compose-rebuilding-services/)
11. [docker-compose-watch](docker-compose-watch/)
12. [docker-compose-default-network](docker-compose-default-network/)
13. [docker-compose-custom-networks](docker-compose-custom-networks/)
14. [docker-compose-volumes](docker-compose-volumes/)
15. [var-olan-volume-uzerine-docker-compose](var-olan-volume-uzerine-docker-compose/)
16. [docker-compose-healthcheck-depends-on](docker-compose-healthcheck-depends-on/)
17. [docker-compose-override-profiles](docker-compose-override-profiles/)
18. [docker-compose-operations-exec-run](docker-compose-operations-exec-run/)
19. [docker-compose-cleanup](docker-compose-cleanup/)
20. [docker-compose-hardening-limits](docker-compose-hardening-limits/)
21. [docker-compose-templates](docker-compose-templates/)

### Temeller

İlk defa `compose.yaml` yazarken veya parametrelerin (`ports`, `restart`, `depends_on` vb.) yazılışını hızlıca hatırlamak gerektiğinde:

- [docker-compose](docker-compose/) = Compose mantığı, `Dockerfile` vs `compose.yaml`
- [docker-compose-basic](docker-compose-basic/) = Tier-1 / Tier-2 parametreler ve temel komutlar
- [docker-compose-services](docker-compose-services/) = `services` tanımı, `docker compose up -d`

### Yaşam Döngüsü ve Loglar

Çalışan projeyi kontrol etmek, verileri silmeden durdurmak (`stop` vs `down`) veya servis loglarına bakmak gerektiğinde:

- [docker-compose-projects](docker-compose-projects/) = Proje isimlendirme, `docker compose ps` ve `ls`
- [docker-compose-managing](docker-compose-managing/) = `docker compose stop` vs `docker compose down` farkı
- [docker-compose-projects-lifecycle](docker-compose-projects-lifecycle/) = `up`, `down`, `start`, `stop` özeti
- [docker-compose-logs](docker-compose-logs/) = `docker compose logs -f -n -t` ve `restart`

### Build, Env ve Watch

Kendi `Dockerfile`'ını Compose ile build ederken, `.env` dosyasından değişken verirken veya kod değiştikçe otomatik yenilensin istediğinde:

- [docker-compose-building-images](docker-compose-building-images/) = `build:` ile `Dockerfile` derleme
- [docker-compose-environment-variables](docker-compose-environment-variables/) = `environment:` ve `env_file` (`.env`)
- [docker-compose-rebuilding-services](docker-compose-rebuilding-services/) = `docker compose up -d --build`
- [docker-compose-watch](docker-compose-watch/) = `develop.watch` (`sync`, `rebuild`) ile hot-reload

### Ağ ve Volume

Veritabanı verilerini kalıcı tutmak, eski bir volume'ü bağlamak veya servisleri ayrı ağlara / ortak reverse proxy ağına ayırmak gerektiğinde:

- [docker-compose-default-network](docker-compose-default-network/) = Default bridge ağ ve Caddy load balancer
- [docker-compose-custom-networks](docker-compose-custom-networks/) = `internal: true` izolasyonu ve `external: true` ortak proxy ağı
- [docker-compose-volumes](docker-compose-volumes/) = Named volumes vs bind mounts
- [var-olan-volume-uzerine-docker-compose](var-olan-volume-uzerine-docker-compose/) = Var olan volume'ü `external: true` ile bağlama

### Prod Operasyon, Hardening ve Şablonlar

Sunucuda (VPS / homelab) servis sırasını ayarlamak, güncelleme/temizlik yapmak, güvenliği sıkılaştırmak veya hazır şablon kopyalamak gerektiğinde:

- [docker-compose-healthcheck-depends-on](docker-compose-healthcheck-depends-on/) = `healthcheck` ve `depends_on` (`service_healthy`)
- [docker-compose-override-profiles](docker-compose-override-profiles/) = `-f` override dosyaları, `profiles` ve `x-` YAML anchors
- [docker-compose-operations-exec-run](docker-compose-operations-exec-run/) = `exec` vs `run --rm`, `pull` ile güncelleme, `stats`/`top`/`cp`
- [docker-compose-cleanup](docker-compose-cleanup/) = `down --volumes` ve `system/volume prune`
- [docker-compose-hardening-limits](docker-compose-hardening-limits/) = `127.0.0.1` port bind, `read_only`, `cap_drop`, `secrets`, CPU/RAM/log limitleri
- [docker-compose-templates](docker-compose-templates/) = Kopyala-yapıştır hazır `compose.yaml` şablonları
