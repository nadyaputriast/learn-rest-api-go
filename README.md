# Go Gin REST API — Learning Project

Ringkasan singkat proyek: REST API sederhana menggunakan Gin, JWT auth, dan penyimpanan SQL (migrations ada di folder `migrate`). Dokumentasi API tersedia via Swagger.

## Prasyarat
- Go 1.20+ terinstall
- Database (project ini pakai SQL — sesuaikan `DATABASE_URL` untuk Postgres / MySQL / SQLite)
- (Opsional) swag CLI untuk generate docs:
  - go install github.com/swaggo/swag/cmd/swag@latest

## Struktur penting
- cmd/api — server, handler, middleware, routes
- internal/database — model DB (users, events, attendees)
- migrate — migrasi SQL dan tool migrasi sederhana
- docs — swagger generated files

## Konfigurasi (contoh .env)
Buat file `.env` di root (sesuaikan):
```
DATABASE_URL=postgres://user:pass@localhost:5432/dbname?sslmode=disable
JWT_SECRET=your_jwt_secret
PORT=8080
```

## Menjalankan migrasi
Project menyertakan folder `migrate`. Jalankan migrasi dari root:
```
cd c:\Kuliah\Go\Learning\14_REST_API
go run ./migrate
```
(Atau jalankan script/method migrasi yang disediakan di `migrate/main.go` — sesuaikan DB URL di .env.)

## Generate / Update Swagger
Jika perlu regenerate docs:
```
go install github.com/swaggo/swag/cmd/swag@latest
cd c:\Kuliah\Go\Learning\14_REST_API
swag init -g cmd/api/main.go -o docs
```
Setelah server jalan, buka UI:
- http://localhost:8080/swagger/index.html

## Menjalankan server
Jalankan dari root:
```
cd c:\Kuliah\Go\Learning\14_REST_API
go run ./cmd/api
```
Server default mendengarkan di port sesuai `PORT` (default 8080).

## Endpoint contoh
- Registrasi: POST /api/v1/auth/register
  - Content-Type: application/json
  - Body contoh:
    ```
    {"email":"test@example.com","password":"password123","name":"Test User"}
    ```
- Login: POST /api/v1/auth/login
  - Response: `{ "token": "<jwt>" }`
- Events: 
  - GET /api/v1/events
  - POST /api/v1/events (butuh Bearer token)

Contoh curl register:
```
curl -X POST http://localhost:8080/api/v1/auth/register \
 -H "Content-Type: application/json" \
 -d "{\"email\":\"test@example.com\",\"password\":\"password123\",\"name\":\"Test User\"}" \
 -w "\nHTTP Status: %{http_code}\n"
```

Contoh curl login:
```
curl -X POST http://localhost:8080/api/v1/auth/login \
 -H "Content-Type: application/json" \
 -d "{\"email\":\"test@example.com\",\"password\":\"password123\"}"
```

Gunakan token dari login sebagai header:
```
-H "Authorization: Bearer <token>"
```

## Catatan penting
- Jangan pernah mengembalikan field sensitif (mis. password) ke client — project sudah memakai DTO di handler untuk itu.
- Jika mendapatkan HTTP 500 saat register/login: cek log server (output terminal), cek koneksi DB, dan pastikan tabel sudah termigrasi.
- Swagger mendokumentasikan handler/public API — sebaiknya definisi request/response diletakkan di package `cmd/api` agar tidak mengekspos model DB internal.

Butuh README lebih rinci (contoh migrasi, env sample, atau langkah debugging)? Beri tahu bagian yang mau diperluas.