# Ariyuka Inventory

Aplikasi inventory Laravel dengan tiga service di Docker Compose:

- `pencatatan` untuk master produk dan mutasi stok.
- `laporan` untuk ringkasan stok dan halaman cetak laporan.
- `notif` untuk antrean notifikasi dan komunikasi.

## Database Neon

Ubah `DATABASE_URL` di `.env` memakai connection string PostgreSQL dari Neon.

Contoh:

```env
DATABASE_URL=postgresql://user:password@ep-example.ap-southeast-1.aws.neon.tech/ariyuka?sslmode=require
```

## Menjalankan

```bash
docker compose up --build -d
docker compose exec pencatatan php artisan migrate --seed
```

URL:

- http://pencatatan.localhost
- http://laporan.localhost
- http://notif.localhost
- http://localhost:8080 untuk dashboard Traefik

Jika Windows tidak resolve `*.localhost` dengan baik, tambahkan host berikut ke `C:\Windows\System32\drivers\etc\hosts`:

```text
127.0.0.1 pencatatan.localhost
127.0.0.1 laporan.localhost
127.0.0.1 notif.localhost
```
