---
title: "Docker Compose Watch"
weight: 11
---
### docker compose watch ne isimize yariyor?

uygulama gelistirirken kodda ufak bir degisiklik yaptigimizda her seferinde `docker compose up -d --build` calistirip imajin bastan build olmasini beklemek vakit kaybettiriyor.

eskiden bunu sadece bind mount (`./src:/app/src`) ile cozuyorduk ama bind mount bazen dosya izinlerini (root vs user) bozuyor veya `node_modules` gibi klasorleri eziyor. yeni docker compose surumleriyle gelen `develop.watch` blogu sayesinde hangi dosya degisince compose'un ne yapacagini (dosyayi iceri kopyala, servisi restartla veya imaji yeniden build et) otomatik hale getiriyoruz.

### ornek (compose.yaml)

asagidaki ornekte bir Node.js / Go web uygulamasi icin 3 farkli watch kurali tanimliyoruz:

```yaml
services:
  web:
    build: .
    ports:
      - "3000:3000"
    develop:
      watch:
        # 1. kaynak kod degisince sadece dosyayi konteynerin icine kopyala (hot-reload)
        - action: sync
          path: ./src
          target: /app/src
          ignore:
            - "**/*.test.js"

        # 2. ayar dosyasi degisince dosyayi kopyala ve konteyneri otomatik restartla
        - action: sync+restart
          path: ./config.yaml
          target: /app/config.yaml

        # 3. bagimlilik dosyasi (package.json veya go.mod) degisince imaji bastan build et
        - action: rebuild
          path: ./package.json
```

### watch aksiyonlarinin (`action`) anlamlari

- **`sync`**: burada `path` ile verdigimiz host klasorundeki bir dosyayi kaydettigimiz anda compose sadece degisen dosyayi konteynerin icindeki `target` yoluna kopyaliyor. konteynerin icinde nodemon, air veya vite gibi hot-reload araci varsa aninda yenileniyor
- **`sync+restart`**: burada dosya degistiginde once konteynerin icine kopyaliyor, hemen ardindan o servisi otomatik restartliyor. hot-reload desteklemeyen config dosyalari (`Caddyfile`, `nginx.conf`, `config.yaml`) icin cok kullanisli
- **`rebuild`**: burada `package.json`, `requirements.txt`, `go.mod` veya `Dockerfile` gibi imajin yapisini degistiren bir dosya guncellendiginde compose arka planda otomatik `build` alip konteyneri yeni imajla degistiriyor
- **`ignore`**: burada `sync` yapilirken konteynerin icine kopyalanmasini istemedigimiz dosya veya klasorleri (`node_modules`, `.git`, test dosyalari) haric tutuyoruz

### nasil calistiriyoruz?

watch modunu baslatmanin iki yolu var:

1. servisleri baslatirken ayni terminalde watch modunu da acmak:
```bash
docker compose up --watch
```

2. zaten `docker compose up -d` ile arka planda calisan bir projede sadece dosya izleyicisini baslatmak:
```bash
docker compose watch
```

> Not: `watch` gelistirme (local dev) ortami icindir. Prod sunucuda kod degisimi yapilmadigi icin prod ortaminda kullanmiyoruz.
