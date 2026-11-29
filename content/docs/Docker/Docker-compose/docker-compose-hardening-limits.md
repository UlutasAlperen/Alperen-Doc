---
title: "docker-compose-hardening-limits"
weight: 20
---
### compose dosyalarini prod ortaminda nasil guvenli hale getiriyoruz?

varsayilan ayarlarla yazilan bir `compose.yaml` dosyasinda konteynerler genelde `root` olarak calisir, istedigi kadar RAM/CPU tuketebilir, loglariyla sunucu diskini %100 doldurabilir ve acilan portlar firewall kurallarini asip tum dunyaya acilabilir.

sunucuda (VPS veya homelab) calistirdigimiz compose projelerinde uyguladigimiz temel sikilastirma (hardening) adimlari asagida.

### 1. port acarken `0.0.0.0` (UFW / firewall bypass) tuzagi

`ports` altina `"8080:80"` veya `"5432:5432"` yazdigimizda docker bu portu `0.0.0.0` uzerinden acar ve `iptables` kurallarini dogrudan degistirir. yani sunucuda UFW ile 5432 portunu kapatsak bile docker UFW'yi bypass edip veritabanini tum internete acar!

eger bir porta sadece sunucunun kendisinden (veya ayni sunucudaki host Nginx/Caddy uzerinden ya da SSH tuneliyle) erisilecekse basina mutlaka `127.0.0.1:` ekliyoruz:

```yaml
    ports:
      # YANLIS: UFW'yi deler, tum dunyaya acilir
      # - "5432:5432"

      # DOGRU: sadece sunucu icinden (localhost) erisilebilir
      - "127.0.0.1:5432:5432"
```

### 2. tam sikilastirilmis (hardened) compose.yaml ornegi

asagidaki ornekte bir backend servisi ve postgres veritabanini; **root olmayan kullanici**, **salt-okunur (read-only) dosya sistemi**, **capability kisitlamasi**, **secrets**, **RAM/CPU limitleri** ve **log rotasyonu** ile kuruyoruz:

```yaml
services:
  api:
    image: my-api:1.2.0
    container_name: hardened-api
    restart: unless-stopped
    user: "1000:1000"
    read_only: true
    tmpfs:
      - /tmp:size=64M,noexec,nosuid,nodev
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    ports:
      - "127.0.0.1:8080:8080"
    secrets:
      - db_password
    environment:
      DB_HOST: db
      DB_USER: admin
      DB_PASSWORD_FILE: /run/secrets/db_password
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 512M
        reservations:
          cpus: "0.25"
          memory: 128M
    pids_limit: 100
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
    networks:
      - backend_net

  db:
    image: postgres:16-alpine
    container_name: hardened-db
    restart: unless-stopped
    security_opt:
      - no-new-privileges:true
    secrets:
      - db_password
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
      POSTGRES_DB: myapp
    volumes:
      - db_data:/var/lib/postgresql/data
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 1G
    logging:
      driver: json-file
      options:
        max-size: "20m"
        max-file: "3"
    networks:
      - backend_net

secrets:
  db_password:
    file: ./secrets/db_password.txt

networks:
  backend_net:
    driver: bridge
    internal: true

volumes:
  db_data:
```

### kullanilan hardening ve limit ayarlarinin anlamlari

- **`user: "1000:1000"`**: konteynerin icindeki uygulamayi `root` (`0:0`) yerine yetkisiz kullaniciyla calistirir
- **`read_only: true`**: konteynerin kok dosya sistemini salt-okunur yapar. uygulamada bir acik bulunsa bile saldirgan konteynerin icine zararli dosya yazamaz veya binary'leri degistiremez
- **`tmpfs`**: dosya sistemi `read_only` oldugunda uygulamanin gecici dosya yazmasi gereken `/tmp` klasorunu RAM uzerinde (`noexec` ile calistirilabilir dosya izni olmadan) acar
- **`security_opt: ["no-new-privileges:true"]`**: konteyner icindeki bir surecin `setuid` / `sudo` gibi yollarla sonradan yetki yukseltmesini kesin olarak engeller
- **`cap_drop: [ALL]`**: Linux kernel yetkilerinin (capabilities - raw socket acma, kernel modulu yukleme, dosya sahipligi degistirme vb.) tamamini konteynerden alir. eger sadece 80 portunu dinlemesi gerekiyorsa yanina `cap_add: [NET_BIND_SERVICE]` eklenir
- **`secrets` ve `*_FILE`**: sifreyi `environment` altinda duz metin verirsek `docker inspect` yapabilen herkes sifreyi acikca gorur. `secrets` kullandigimizda docker sifreyi sadece konteynerin icindeki `/run/secrets/db_password` dosyasina mount eder. Postgres, MySQL, Redis gibi resmi imajlarin cogu `POSTGRES_PASSWORD_FILE` gibi `_FILE` uzantili degiskenleri dogrudan destekler
- **`deploy.resources.limits`**: konteynerin en fazla ne kadar CPU (`cpus: "1.0"`) ve RAM (`memory: 512M`) kullanabilecegini sinirlar. memory leak olan bir servisin tum sunucuyu kilitlemesini onler
- **`pids_limit: 100`**: konteynerin ayni anda acabilecegi maksimum process/thread sayisini sinirlar (fork-bomb saldirilarina karsi korur)
- **`logging` (`max-size` / `max-file`)**: log dosyasinin boyutunu sinirlar (ornegin en fazla 3 adet 10MB dosya = toplam 30MB). bunu koymazsak aylar boyu calisan bir konteynerin JSON loglari sunucu diskini tamamen doldurabilir
