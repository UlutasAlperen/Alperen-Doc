---
title: "Docker Compose Templates"
weight: 21
---
### hazir docker compose sablonlari (copy-paste)

yeni bir projeye veya homelab kurulumuna baslarken sifirdan `compose.yaml` yazmakla ugrasmamak icin en cok kullandigim hazir sablonlari buraya topladim. ihtiyacina gore kopyalayip imaj ve sifre kisimlarini degistirerek direkt `docker compose up -d` ile ayaga kaldirabilirsin.

---

### 1. Backend API + PostgreSQL + Redis (Klasik Prod / Web App Sablonu)

en cok kullandigimiz uclu: bir backend uygulamasi, kalici veritabani olarak Postgres ve cache/kuyruk icin Redis. `healthcheck`, `depends_on`, `127.0.0.1` port baglama ve log sinirlama ayarlari icinde hazir.

```yaml
x-logging: &default-logging
  driver: json-file
  options:
    max-size: "10m"
    max-file: "3"

services:
  api:
    build: .
    # hazir imaj kullanacaksan build yerine image ac:
    # image: my-api:latest
    container_name: app-api
    restart: unless-stopped
    ports:
      - "127.0.0.1:8080:8080"
    env_file:
      - .env
    environment:
      DATABASE_URL: postgres://${DB_USER:-admin}:${DB_PASSWORD:-secret}@db:5432/${DB_NAME:-appdb}?sslmode=disable
      REDIS_ADDR: redis:6379
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    networks:
      - backend_net
    logging: *default-logging

  db:
    image: postgres:16-alpine
    container_name: app-db
    restart: unless-stopped
    environment:
      POSTGRES_USER: ${DB_USER:-admin}
      POSTGRES_PASSWORD: ${DB_PASSWORD:-secret}
      POSTGRES_DB: ${DB_NAME:-appdb}
    volumes:
      - pg_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 5s
      timeout: 3s
      retries: 5
    networks:
      - backend_net
    logging: *default-logging

  redis:
    image: redis:7-alpine
    container_name: app-redis
    restart: unless-stopped
    command: ["redis-server", "--appendonly", "yes"]
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5
    networks:
      - backend_net
    logging: *default-logging

networks:
  backend_net:
    driver: bridge

volumes:
  pg_data:
  redis_data:
```

> Not: `${DB_USER:-admin}` yazimi su ise yariyor: eger `.env` dosyasinda `DB_USER` varsa onu alir, yoksa varsayilan olarak `admin` kullanir.

---

### 2. Merkezi Caddy Reverse Proxy Sablonu (Otomatik HTTPS)

VPS veya homelab uzerinde birden fazla uygulamayi tek sunucuda barindirirken 80 ve 443 portunu tek bir Caddy konteynerine veriyoruz. diger compose projelerini `proxy_net` agina baglayip Caddy uzerinden disari aciyoruz.

> Baslamadan once ortak agi bir kere olusturuyoruz: `docker network create proxy_net`

```yaml
services:
  caddy:
    image: caddy:2-alpine
    container_name: caddy-proxy
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
      - "443:443/udp" # HTTP/3 icin
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data
      - caddy_config:/config
    networks:
      - proxy_net

networks:
  proxy_net:
    external: true

volumes:
  caddy_data:
  caddy_config:
```

yanina koyacagimiz ornek **`Caddyfile`**:

```caddyfile
app.ulutasalperen.com {
    encode zstd gzip
    reverse_proxy app-api:8080
}
```

---

### 3. Local Gelistirme Veritabani Sablonu (PostgreSQL + pgAdmin)

kendi bilgisayarimizda kod yazarken hizlica bir Postgres kaldirmak ve gerektiginde web arayuzunden (`pgAdmin`) tablolara bakmak icin kullandigim sablon. `pgadmin` servisi `debug` profilinde oldugu icin sadece istedigimizde aciliyor.

```yaml
services:
  db:
    image: postgres:16-alpine
    container_name: local-postgres
    restart: unless-stopped
    ports:
      - "127.0.0.1:5432:5432"
    environment:
      POSTGRES_USER: dev
      POSTGRES_PASSWORD: devpassword
      POSTGRES_DB: devdb
    volumes:
      - local_pgdata:/var/lib/postgresql/data

  pgadmin:
    image: dpage/pgadmin4:latest
    container_name: local-pgadmin
    restart: unless-stopped
    ports:
      - "127.0.0.1:5050:80"
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@local.dev
      PGADMIN_DEFAULT_PASSWORD: admin
    volumes:
      - local_pgadmin:/var/lib/pgadmin
    profiles:
      - debug

volumes:
  local_pgdata:
  local_pgadmin:
```

- sadece Postgres baslatmak icin: `docker compose up -d`
- pgAdmin ile beraber baslatmak icin: `docker compose --profile debug up -d`

---

### 4. Hizli Sunucu Izleme Sablonu (Prometheus + Grafana + Node Exporter)

tek bir Linux sunucunun CPU, RAM, disk ve konteyner metriklerini izlemek icin hafif monitoring sablonu.

```yaml
services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    restart: unless-stopped
    command:
      - "--config.file=/etc/prometheus/prometheus.yml"
      - "--storage.tsdb.path=/prometheus"
      - "--storage.tsdb.retention.time=15d"
    ports:
      - "127.0.0.1:9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prom_data:/prometheus
    networks:
      - monitor_net

  node-exporter:
    image: prom/node-exporter:latest
    container_name: node-exporter
    restart: unless-stopped
    command:
      - "--path.rootfs=/host"
    pid: host
    volumes:
      - "/:/host:ro,rslave"
    networks:
      - monitor_net

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    restart: unless-stopped
    ports:
      - "127.0.0.1:3000:3000"
    environment:
      GF_SECURITY_ADMIN_USER: admin
      GF_SECURITY_ADMIN_PASSWORD: strongpassword
    volumes:
      - grafana_data:/var/lib/grafana
    networks:
      - monitor_net

networks:
  monitor_net:
    driver: bridge

volumes:
  prom_data:
  grafana_data:
```

yanina koyacagimiz minimal **`prometheus.yml`**:

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: "node"
    static_configs:
      - targets: ["node-exporter:9100"]
```

---

### 5. MariaDB / MySQL + Uygulama (CMS / Otomasyon Sablonu)

WordPress, Nextcloud veya MySQL tabanli bir servis kurarken kullandigim saglik kontrollu (`healthcheck`) veritabani + uygulama sablonu.

```yaml
services:
  app:
    image: wordpress:latest
    container_name: cms-app
    restart: unless-stopped
    ports:
      - "127.0.0.1:8085:80"
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wpuser
      WORDPRESS_DB_PASSWORD: wppassword
      WORDPRESS_DB_NAME: wpdb
    volumes:
      - app_files:/var/www/html
    depends_on:
      db:
        condition: service_healthy
    networks:
      - cms_net

  db:
    image: mariadb:11
    container_name: cms-db
    restart: unless-stopped
    environment:
      MARIADB_ROOT_PASSWORD: rootsecretpassword
      MARIADB_DATABASE: wpdb
      MARIADB_USER: wpuser
      MARIADB_PASSWORD: wppassword
    volumes:
      - db_files:/var/lib/mysql
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - cms_net

networks:
  cms_net:
    driver: bridge

volumes:
  app_files:
  db_files:
```
