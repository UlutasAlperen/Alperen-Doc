---
title: "docker-compose-healthcheck-depends-on"
weight: 15
---
### depends_on ve healthcheck neden beraber kullaniliyor?

compose yazarken en cok dusulen tuzaklardan biri su: `depends_on: [db]` yazinca uygulama veritabaninin tamamen hazir olmasini bekleyecek saniyoruz ama aslinda oyle olmuyor.

duz `depends_on` sadece "once db konteynerini baslat, sonra backend konteynerini baslat" diyor. konteynerin baslamasi 1 saniye suruyor ama icindeki postgres'in ayaga kalkip porttan baglanti kabul etmeye baslamasi 3-5 saniye surebiliyor. bu sirada backend hemen baglanmaya calisip `connection refused` yiyor ve cokuyor.

bunu cozmek icin db servisine `healthcheck` yaziyoruz, backend tarafinda da "db sadece baslasin yetmez, saglikli (healthy) olana kadar bekle" diyoruz.

### ornek (compose.yaml)

asagidaki ornekte 3 servis var:
1. **`db`**: postgres veritabani, `pg_isready` ile kendi sagligini kontrol ediyor
2. **`migrate`**: db hazir olunca bir kere calisip tablolari olusturan ve kapanan servis
3. **`api`**: hem db'nin saglikli olmasini hem de migration'in basariyla bitmesini bekleyen ana uygulama

```yaml
services:
  db:
    image: postgres:16-alpine
    container_name: app-db
    restart: unless-stopped
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: secretpassword
      POSTGRES_DB: myapp
    volumes:
      - pg_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U admin -d myapp"]
      interval: 5s
      timeout: 3s
      retries: 5
      start_period: 10s

  migrate:
    image: my-api:latest
    command: ["./migrate", "up"]
    restart: "no"
    environment:
      DATABASE_URL: postgres://admin:secretpassword@db:5432/myapp?sslmode=disable
    depends_on:
      db:
        condition: service_healthy

  api:
    image: my-api:latest
    container_name: app-api
    restart: unless-stopped
    ports:
      - "8080:8080"
    environment:
      DATABASE_URL: postgres://admin:secretpassword@db:5432/myapp?sslmode=disable
    depends_on:
      db:
        condition: service_healthy
      migrate:
        condition: service_completed_successfully

volumes:
  pg_data:
```

### healthcheck parametrelerinin anlamlari

- **`test`**: burada konteynerin icinde calistirilacak kontrol komutunu yaziyoruz. komut `0` donerse saglikli, `1` donerse sagliksiz sayiliyor. postgres icin `pg_isready`, redis icin `redis-cli ping`, web servisleri icin `curl -f http://localhost:8080/health || exit 1` kullaniyoruz
- **`interval`**: burada kontrol komutunun kac saniyede bir calisacagini belirliyoruz
- **`timeout`**: burada calistirdigimiz kontrol komutu kac saniye icinde cevap vermezse basarisiz sayilsin onu yaziyoruz
- **`retries`**: burada konteynerin `unhealthy` olarak isaretlenmesi icin ust uste kac kere hata almasi gerektigini yaziyoruz
- **`start_period`**: burada konteyner ilk acilirken uygulamaya verdigimiz avans suresini yaziyoruz. bu sure icinde kontrol basarisiz olsa bile retry sayacindan dusmuyor, agir acilan db veya java uygulamalari icin cok ise yariyor

> Not: Eger kullandigin imaj minimal veya distroless ise icinde `curl` ya da `wget` olmayabilir. Oyle durumlarda healthcheck calismaz ve konteyner surekli `unhealthy` kalir. İmajin icinde hangi arac varsa (`pg_isready`, `nc`, ya da uygulamanin kendi `--health` flag'i) onu kullanmak lazim.

### depends_on condition tipleri

- **`service_started`**: bu varsayilan davranis. duz liste seklinde `depends_on: [db]` yazmakla ayni sey, sadece konteynerin olusturulup baslatilmasini bekler
- **`service_healthy`**: burada bagimli oldugumuz servisin `healthcheck` testinden gecip `healthy` durumuna gelmesini bekleriz (veritabanlari, cache, message broker icin hep bunu kullaniyoruz)
- **`service_completed_successfully`**: burada bagimli oldugumuz servisin calisip `exit code 0` ile hatasiz sekilde bitmesini bekleriz. ornekteki `migrate` servisi gibi tek seferlik init/setup isleri icin birebir

### durumu kontrol etme

projeyi `docker compose up -d` ile kaldirdiktan sonra durumuna baktigimizda `STATUS` kolonunda parantez icinde saglik durumunu goruyoruz:

```bash
docker compose ps
```

```
NAME      IMAGE                STATUS                   PORTS
app-db    postgres:16-alpine   Up 2 minutes (healthy)   5432/tcp
app-api   my-api:latest        Up 2 minutes             0.0.0.0:8080->8080/tcp
```

eger bir servis `unhealthy` olursa neden gecemedigini gormek icin son healthcheck ciktisina `docker inspect` ile bakabiliriz:

```bash
docker inspect --format "{{json .State.Health }}" app-db | jq
```
