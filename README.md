# Nginx sozlash qo'llanmasi

Ushbu papkadagi Nginx Docker orqali reverse proxy sifatida ishlaydi. Hozirgi konfiguratsiya barcha hostlarni `example.com` domeniga moslab qo'yilgan:

- `api.example.com` -> `backend:8000`
- `example-front1.example.com` -> `example-front1:80`
- `example-front2.example.com` -> `example-front2:80`

## Fayllar tuzilmasi

```text
docker-compose.yml
nginx/
  nginx.conf
  conf.d/
    00-default.conf
    api.conf
    example-front1.conf
    example-front2.conf
  ssl/
    example.com.pem
    example.com.key
```

## 1. DNS yozuvlarini tayyorlash

Domen panelida quyidagi `A` yozuvlarni server IP manzilingizga yo'naltiring:

```text
api.example.com       A      SERVER_IP
example-front1.example.com A SERVER_IP
example-front2.example.com A SERVER_IP
```

DNS tarqalganini tekshirish:

```bash
nslookup api.example.com
nslookup example-front1.example.com
nslookup example-front2.example.com
```

## 2. SSL sertifikatlarini almashtirish

Hozir configlar non-prod self-signed fayllardan foydalanadi:

```nginx
ssl_certificate /etc/nginx/ssl/example.com.pem;
ssl_certificate_key /etc/nginx/ssl/example.com.key;
```

Bu fayllar test/dev uchun. Real prod domen uchun CA tomonidan berilgan sertifikat olganingizdan keyin shu nomlar bilan almashtiring:

```nginx
ssl_certificate /etc/nginx/ssl/example.com.pem;
ssl_certificate_key /etc/nginx/ssl/example.com.key;
```

Agar boshqa fayl nomidan foydalansangiz, barcha `conf.d/*.conf` fayllarida `ssl_certificate` va `ssl_certificate_key` pathlarini moslang.

Agar Let's Encrypt ishlatsangiz, sertifikat odatda quyidagi domenlarni qamrab olishi kerak:

```text
api.example.com
example-front1.example.com
example-front2.example.com
```

## 3. Backend va frontend service nomlari

`docker-compose.yml` ichida Nginx quyidagi Docker service nomlariga proxy qiladi:

```text
backend
example-front1
example-front2
```

Shu service'lar bir xil Docker network ichida bo'lishi kerak. Bu nginx-only compose faylida `backend`, `example-front1`, `example-front2` service'lari aniqlanmagan, shuning uchun `depends_on` ishlatilmaydi.

Agar service nomlaringiz boshqacha bo'lsa, `nginx/conf.d/*.conf` ichidagi `proxy_pass` qiymatlarini moslang.

## 4. Configlarni tekshirish

Container ishga tushgan bo'lsa:

```bash
docker exec nginx nginx -t
```

Xato bo'lmasa qayta yuklash:

```bash
docker exec nginx nginx -s reload
```

Container hali yoqilmagan bo'lsa:

```bash
docker compose up -d nginx
docker exec nginx nginx -t
```

## 5. Ishga tushirish

Butun compose stackni ishga tushirish:

```bash
docker compose up -d
```

Loglarni ko'rish:

```bash
docker logs -f nginx
```

## 6. Tekshiruv so'rovlari

HTTP so'rov HTTPS'ga o'tishi kerak:

```bash
curl -I http://api.example.com
curl -I http://example-front1.example.com
curl -I http://example-front2.example.com
```

HTTPS ishlashini tekshirish:

```bash
curl -I https://api.example.com
curl -I https://example-front1.example.com
curl -I https://example-front2.example.com
```

## Muhim eslatmalar

- `00-default.conf` noma'lum host yoki IP orqali kirishni `444` bilan yopadi.
- `api.conf` admin URL uchun IP allowlist ishlatadi. Kerakli IP manzilingizni shu yerga qo'shing:

```nginx
allow 45.150.25.74;
allow 127.0.0.1;
deny all;
```

- `api.conf` ichidagi CORS hozir `*.example.com` uchun ochiq.
- Static fayllar `/usr/src/app/static/`, media fayllar `/usr/src/app/media/` dan beriladi. Bu pathlar `docker-compose.yml` volumes qismida mount qilingan.
