---
title: "Docker Compose Operations Exec Run"
weight: 18
---
### gunluk operasyonda en cok kullandigimiz komutlar

projeyi `up -d` ile ayaga kaldirdiktan sonra gunluk hayatta en cok yaptigimiz isler: konteynerin icinde komut calistirmak, tek seferlik backup/migration almak, yeni cikan imaj surumlerine guncellemek ve kaynak tuketimini izlemek.

### 1. `docker compose exec` vs `docker compose run --rm` farki

bu iki komut cok karistiriliyor ama kullanim amaclari tamamen farkli:

- **`docker compose exec`**: zaten **calismakta olan** bir konteynerin icine girer veya icinde komut calistirir. yeni konteyner olusturmaz.
- **`docker compose run --rm`**: `compose.yaml` icindeki bir servisin ayarlarini (ag, volume, env) kullanarak **yepyeni gecici bir konteyner** acar, verdigimiz komutu calistirir ve `--rm` sayesinde isi bitince o gecici konteyneri otomatik siler. ana servis kapali olsa bile calisir.

```bash
# 1. EXEC: calisan db konteynerinin icinde psql acmak veya yedek almak
docker compose exec db psql -U admin -d myapp
docker compose exec -T db pg_dump -U admin myapp > backup.sql

# 2. RUN --rm: gecici bir konteyner acip migration veya paket kurulumu yapmak
docker compose run --rm api ./migrate up
docker compose run --rm web npm install
```

> Not: Script veya cronjob icinden `docker compose exec` calistirirken `-T` flag'ini ekliyoruz (ornegin `docker compose exec -T db pg_dump ...`), cunku cron ortaminda interaktif terminal (TTY) olmadigi icin `-T` vermezsek hata verir.

### 2. homelab / prod imaj guncelleme akisi (`pull` ve `--remove-orphans`)

servislerimizin yeni surumu ciktiginda (veya imaji guncelledigimizde) kesintiyi en aza indirerek guncellemek icin su sirayi izliyoruz:

```bash
# 1. konteynerleri durdurmadan once yeni imajlari arka planda indir
docker compose pull

# 2. sadece imaji veya ayari degisen konteynerleri yeniden olustur,
#    compose.yaml'dan sildigimiz eski yetim (orphan) servisler varsa onlari da temizle
docker compose up -d --remove-orphans

# 3. bosta kalan eski (<none> tag'li) imaj katmanlarini temizle
docker image prune -f
```

> Neden once `down` yapmiyoruz? Cunku once `down` sonra `up -d` yaparsak imajlar inene kadar tum servisler kapali kalir. Once `pull` sonra dogrudan `up -d` yaparsak imajlar inerken eski konteynerler calismaya devam eder, indirme bitince sadece saniyeler icinde yenisiyle degisir.

### 3. kaynak izleme ve dosya kopyalama (`stats`, `top`, `cp`, `events`)

- **`docker compose stats`**: sadece bu projedeki konteynerlerin canli CPU, RAM ve Network kullanimini gosterir:
```bash
docker compose stats
```

- **`docker compose top`**: bu projedeki konteynerlerin icinde calisan process'leri (PID, kullanici ve komutlariyla) listeler:
```bash
docker compose top
```

- **`docker compose cp`**: host ile proje servisi arasinda dosya kopyalar (konteyner adini ezberlemeye gerek kalmadan servis adiyla calisir):
```bash
# konteynerin icinden host'a dosya cekmek
docker compose cp api:/app/logs/error.log ./error.log

# host'tan konteynerin icine dosya atmak
docker compose cp ./config.json api:/app/config.json
```
