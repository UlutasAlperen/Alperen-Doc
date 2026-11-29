---
title: "docker-compose-custom-networks"
weight: 13
---
### neden default network her zaman yetmiyor?

compose dosyalarinda hic `networks:` tanimlamazsak compose otomatik olarak tek bir default ag olusturuyor ve tum servisleri bu aga sokuyor. kucuk testlerde bu harika ama isin icine reverse proxy (caddy, nginx, traefik), backend api ve veritabani girdiginde hepsi ayni agda olursa caddy konteyneri dogrudan postgres veritabanina da erisebilir hale geliyor.

guvenlik ve duzen icin servisleri kendi aralarinda katmanlara (frontend ve backend agi gibi) ayiriyoruz. ayrica homelab veya prod sunucularda farkli klasorlerdeki compose projelerini tek bir reverse proxy'ye baglamak icin `external: true` ag yapisini kullaniyoruz.

### ornek 1 - frontend ve backend ag izolasyonu (compose.yaml)

bu ornekte 2 farkli ag var:
- **`frontend_net`**: sadece `caddy` ve `api` bu agda, disaridan gelen trafik buradan geciyor
- **`backend_net`**: sadece `api` ve `db` bu agda. ustelik `internal: true` verdigimiz icin bu agin dis internete cikisi da kapali. `caddy` ile `db` birbirini hicbir sekilde goremiyor

```yaml
services:
  caddy:
    image: caddy:2-alpine
    container_name: proxy
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
    networks:
      - frontend_net

  api:
    image: my-api:latest
    container_name: backend-api
    restart: unless-stopped
    networks:
      - frontend_net
      - backend_net

  db:
    image: postgres:16-alpine
    container_name: postgres-db
    restart: unless-stopped
    environment:
      POSTGRES_PASSWORD: secretpassword
    volumes:
      - db_data:/var/lib/postgresql/data
    networks:
      - backend_net

networks:
  frontend_net:
    driver: bridge
  backend_net:
    driver: bridge
    internal: true

volumes:
  db_data:
```

> Not: `api` servisi hem `frontend_net` hem de `backend_net` icinde oldugu icin ortada kopru gorevi goruyor. `caddy` sadece `api:8080`'e ulasabilir, `db:5432`'ye ping bile atamaz.

### ornek 2 - ayri compose projelerini tek reverse proxy agina baglama (external: true)

homelab'de veya VPS'te genelde tek bir reverse proxy (mesela Caddy veya Nginx Proxy Manager) kuruyoruz, diger uygulamalari (Gitea, Grafana, Uptime Kuma vb.) kendi ayri klasorlerinde ayri `compose.yaml` dosyalariyla yonetiyoruz.

bu farkli projelerin ayni reverse proxy ile konusabilmesi icin once ortak bir docker network olusturuyoruz:

```bash
docker network create proxy_net
```

sonra diger uygulamalarin `compose.yaml` dosyalarinda bu agi `external: true` diyerek cagiriyoruz:

```yaml
services:
  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    restart: unless-stopped
    # disariya port acmamiza bile gerek yok, trafigi proxy_net uzerinden caddy verecek
    expose:
      - "3000"
    networks:
      - proxy_net

networks:
  proxy_net:
    external: true
```

### network parametrelerinin anlamlari

- **`driver: bridge`**: tek bir sunucu (host) uzerinde konteynerleri birbirine baglayan standart izole sanal ag tipi
- **`internal: true`**: bu agdaki konteynerlerin dis internete cikisini tamamen kapatir. sadece kendi aralarinda konusabilirler (veritabani ve redis gibi disariyla isi olmayan servisler icin cok guvenli)
- **`external: true`**: compose'a "bu agi sen yeni olusturma ve `docker compose down` yapinca silme, zaten sistemde var olan agi kullan" demektir
- **`name`**: compose varsayilan olarak agin basina klasor adini (`proje_frontend_net` gibi) ekler. eger tam istedigimiz isimle olussun istersek `name: custom_ag_adi` yazabiliyoruz
