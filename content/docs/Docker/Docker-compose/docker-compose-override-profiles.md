---
title: "Docker Compose Override Profiles"
weight: 17
---
### tek compose dosyasi buyuyunce ne yapiyoruz?

projeyi hem kendi bilgisayarimizda (dev) hem de sunucuda (prod) calistirirken ayarlar degisiyor. local'de kod klasorunu bind mount yapmak, debug portlarini acmak veya `pgadmin` gibi arayuz araclari calistirmak istiyoruz; prod'da ise hazir build edilmis imaji, kapali portlarla ve restart kurallariyla calistirmak istiyoruz.

bunun icin dosyayi kopyalayip iki ayri yerde ayni satirlari tekrar yazmak yerine compose'un **override (birlestirme)**, **profiles** ve **YAML anchors (`x-`)** ozelliklerini kullaniyoruz.

### 1. multiple compose files (`-f` ve `compose.override.yaml`)

temel ortak servisleri `compose.yaml` icine yaziyoruz. ortam bazli farklari ise ikinci bir dosyaya yazip ust uste bindiriyoruz.

**`compose.yaml` (ortak temel dosya):**

```yaml
services:
  api:
    image: my-api:1.0.0
    networks:
      - app_net

  db:
    image: postgres:16-alpine
    volumes:
      - db_data:/var/lib/postgresql/data
    networks:
      - app_net

networks:
  app_net:

volumes:
  db_data:
```

**`compose.prod.yaml` (sadece prod ayarlari):**

```yaml
services:
  api:
    restart: always
    environment:
      APP_ENV: production
      LOG_LEVEL: warn

  db:
    restart: always
```

prod ortaminda bu iki dosyayi birlestirerek calistirmak icin `-f` flag'i ile sirayla veriyoruz:

```bash
docker compose -f compose.yaml -f compose.prod.yaml up -d
```

> Not: Eger klasorde `compose.override.yaml` adinda bir dosya varsa, duz `docker compose up` yazdigimizda compose hic `-f` vermesek bile `compose.yaml` + `compose.override.yaml` ikilisini otomatik birlestirir. Bu yuzden local dev ayarlarini `compose.override.yaml` icine koymak cok pratiktir.

### 2. `profiles` ile istege bagli servisler

her zaman calismasina gerek olmayan (mesela veritabanina bakmak icin `pgadmin`, cache'e bakmak icin `redis-insight` veya test araclari) servislere `profiles` veriyoruz. boylece normal `docker compose up -d` yazinca acilmiyorlar, sadece biz o profili cagirinca aciliyorlar.

```yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_PASSWORD: secretpassword

  pgadmin:
    image: dpage/pgadmin4
    ports:
      - "5050:80"
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@local.dev
      PGADMIN_DEFAULT_PASSWORD: admin
    profiles:
      - debug
```

- normal baslatma (`pgadmin` **acilmaz**, sadece `db` acilir):
```bash
docker compose up -d
```

- debug profiliyle baslatma (`db` + `pgadmin` beraber acilir):
```bash
docker compose --profile debug up -d
```

### 3. YAML anchors (`x-`) ile tekrar eden ayarlari tek yerde toplama

5-10 servisli bir `compose.yaml` dosyasinda her servise tek tek `restart: unless-stopped` ve ayni `logging` blogunu kopyala-yapistir yapmak dosyayi cok sisiriyor.

compose'da `x-` ile baslayan bloklar ozel uzanti (extension) alanidir, compose bunlari servis sanmaz. YAML'in `&` (tanimlama) ve `*` (kullanma) ozelligiyle birlestirip sablon olarak kullaniyoruz:

```yaml
x-common-defaults: &common-defaults
  restart: unless-stopped
  logging:
    driver: json-file
    options:
      max-size: "10m"
      max-file: "3"

services:
  api:
    <<: *common-defaults
    image: my-api:latest

  worker:
    <<: *common-defaults
    image: my-worker:latest

  redis:
    <<: *common-defaults
    image: redis:7-alpine
```

### `docker compose config` ile son hali dogrulama

birden fazla dosya, `.env` degiskenleri ve `x-` sablonlari kullandigimizda compose'un bunlari birlestirince ortaya nasil bir YAML cikardigini gormek ve syntax hatasi var mi diye kontrol etmek icin su komutu calistiriyoruz:

```bash
docker compose config
# veya prod dosyasiyla birlesmis halini gormek icin:
docker compose -f compose.yaml -f compose.prod.yaml config
```
