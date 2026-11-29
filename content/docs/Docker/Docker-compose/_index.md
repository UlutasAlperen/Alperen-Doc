---
title: "Docker Compose"
weight: 10
bookCollapseSection: true
---

# Docker Compose

[Docker Compose](https://docs.docker.com/compose/) birden fazla konteyner, ağ (network) ve kalıcı depolama biriminden (volume) oluşan uygulamaları tek bir `compose.yaml` (`docker-compose.yml`) dosyasında tanımlayıp tek komutla yönetmemizi sağlar. Tek tek uzun `docker run` komutları çalıştırmak yerine tüm mimariyi kod olarak saklarız.

> **Hızlı İpucu — Nereden Başlamalı?**
> - **Sıfırdan öğreniyorsan:** Aşağıdaki grupları **1'den 5'e doğru** sırayla takip et; örnekler (`caddy-compose`, `goserver`, `ghost-compose`) birbiri üzerine inşa ediliyor.
> - **Parametre veya komut hatırlamak istiyorsan:** Doğrudan [docker-compose-basic](docker-compose-basic/) sayfasına bak.
> - **Yeni projeye kopyala-yapıştır şablon arıyorsan:** En alttaki [docker-compose-templates](docker-compose-templates/) sayfasına atla.

---

### 1. Temeller ve İlk Servisleri Ayağa Kaldırma

Tek tek `docker run` yazmak yerine birden fazla konteyneri tek bir YAML dosyasında toplamak, `compose.yaml` içindeki parametrelerin (`ports`, `volumes`, `restart`, `depends_on`...) ne işe yaradığını hızlıca görmek ve ilk servislerini arka planda (`-d`) başlatmak için bu kısımdan başla:

1. [docker-compose](docker-compose/) = Docker Compose nedir, `Dockerfile` ile `compose.yaml` arasındaki fark
2. [docker-compose-basic](docker-compose-basic/) = Tier-1 ve Tier-2 `docker-compose.yml` parametreleri ve temel komutlar (cheat-sheet)
3. [docker-compose-services](docker-compose-services/) = `services` tanımı, `docker compose up` ve detached mode (`-d`)

---

### 2. Proje Yaşam Döngüsü, Durum Kontrolü ve Loglar

Ayağa kaldırdığın servislerin çalışıp çalışmadığını kontrol etmek, çalışan bir projeyi verileri veya ağları kaybetmeden durdurmak (`stop` vs `down` farkı) ve arka planda çalışan konteynerlerin loglarını canlı izlemek için bu konuları kullanıyoruz:

4. [docker-compose-projects](docker-compose-projects/) = Compose'un kaynakları proje adıyla gruplaması, `docker compose ps` ve `ls`
5. [docker-compose-managing](docker-compose-managing/) = `docker compose stop` (durdur) ile `docker compose down` (kaldır) arasındaki fark
6. [docker-compose-projects-lifecycle](docker-compose-projects-lifecycle/) = `up`, `down`, `start`, `stop` komutlarının imaj, ağ ve dosyalara etkisi
7. [docker-compose-logs](docker-compose-logs/) = `docker compose logs` (`-n`, `-t`, `-f`) ile log takibi ve `docker compose restart`

---

### 3. İmaj Derleme (Build), Ortam Değişkenleri ve Canlı Geliştirme

Hazır imaj (`nginx`, `postgres`) kullanmak yerine kendi yazdığın uygulamayı (`Dockerfile`) Compose içinden build etmek, şifre ve port ayarlarını `.env` dosyasından vermek ve kod değiştikçe imajın otomatik yenilenmesini (`watch`) sağlamak istediğinde buraya bak:

8. [docker-compose-building-images](docker-compose-building-images/) = `build:` anahtarı ile `Dockerfile` üzerinden imaj derleme (`goserver` örneği)
9. [docker-compose-environment-variables](docker-compose-environment-variables/) = `environment:` bloğu, `Dockerfile` `ENV` ezme ve `.env` (`env_file`) kullanımı
10. [docker-compose-rebuilding-services](docker-compose-rebuilding-services/) = Kod değiştiğinde `docker compose up -d --build` ile servisleri yeniden derleme
11. [docker-compose-watch](docker-compose-watch/) = `develop.watch` (`sync`, `sync+restart`, `rebuild`) ile canlı geliştirme (hot-reload)

---

### 4. Ağ Topolojisi (Networks) ve Kalıcı Veri (Volumes)

Konteynerleri silsen bile veritabanı kayıtlarının kaybolmamasını sağlamak, daha önce oluşturulmuş bir volume'ü yeni Compose dosyasına bağlamak ve servisleri birbirinden izole ağlarda veya ortak bir reverse proxy (Caddy/Traefik) ağında konuşturmak için:

12. [docker-compose-default-network](docker-compose-default-network/) = Otomatik oluşturulan default bridge network ve Caddy load balancer örneği
13. [docker-compose-custom-networks](docker-compose-custom-networks/) = Frontend / Backend ağ izolasyonu (`internal: true`) ve ortak reverse proxy ağı (`external: true`)
14. [docker-compose-volumes](docker-compose-volumes/) = Named volumes vs bind mounts farkı ve Ghost blog ile veri kalıcılığı
15. [var-olan-volume-uzerine-docker-compose](var-olan-volume-uzerine-docker-compose/) = Var olan bir Docker volume'ünü `external: true` ile Compose projesine bağlama

---

### 5. Prod / Homelab Operasyonları, Güvenlik (Hardening) ve Hazır Şablonlar

Projeyi gerçek bir sunucuya (VPS veya homelab) taşırken; veritabanı hazır olmadan API'nin çökmesini engellemek, dev/prod ayarlarını ayırmak, kesintisiz güncelleme yapmak, konteynerleri güvenlik/RAM/log limitleriyle sıkılaştırmak ve hazır şablonları kullanmak için:

16. [docker-compose-healthcheck-depends-on](docker-compose-healthcheck-depends-on/) = `healthcheck` (`pg_isready`) ve `depends_on` (`service_healthy`) ile doğru başlangıç sırası
17. [docker-compose-override-profiles](docker-compose-override-profiles/) = Çoklu ortam dosyaları (`-f`, `override`), `profiles` ve YAML şablonları (`x-`)
18. [docker-compose-operations-exec-run](docker-compose-operations-exec-run/) = `exec` vs `run --rm` farkı, kesintisiz `pull` güncelleme akışı ve `stats`/`top`/`cp`
19. [docker-compose-cleanup](docker-compose-cleanup/) = `docker compose down --volumes` ve `docker system/volume prune` ile disk temizliği
20. [docker-compose-hardening-limits](docker-compose-hardening-limits/) = `127.0.0.1` port bind (UFW tuzağı), `read_only`, `cap_drop`, `secrets` ve CPU/RAM/log limitleri
21. [docker-compose-templates](docker-compose-templates/) = Günlük kullanımda kopyala-yapıştır hazır `compose.yaml` şablonları (API+Postgres+Redis, Caddy Proxy, Monitoring, CMS)
