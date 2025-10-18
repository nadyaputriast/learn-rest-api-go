# Proyek REST API Event Management dengan Go & Gin

Proyek ini adalah sebuah REST API yang dibangun menggunakan Go dan framework Gin, berfungsi untuk mengelola event (acara). Pengguna dapat mendaftar, login, membuat event, dan mendaftar sebagai peserta di event lain.

Proyek ini dibuat sebagai bagian dari pembelajaran dari tutorial video oleh **@CodeWithMufeed**: [Building a REST API with Go, Gin & JWT](https://youtu.be/ERZadn9artM?si=yssL4eIDe5nhC6Us).

## ✨ Fitur Utama

* **Autentikasi Pengguna:** Pendaftaran (`/register`) dan Login (`/login`) menggunakan **JWT** (JSON Web Tokens).
* **Manajemen Event (CRUD):**
    * Membuat, Membaca, Memperbarui, dan Menghapus event (Memerlukan autentikasi).
    * Melihat semua event dan detail event spesifik (Terbuka untuk umum).
* **Manajemen Peserta (Attendees):**
    * Menambahkan dan menghapus peserta dari sebuah event (Hanya oleh pemilik event).
    * Melihat semua peserta di sebuah event.
    * Melihat semua event yang diikuti oleh seorang peserta.
* **Dokumentasi API:** Dokumentasi otomatis interaktif menggunakan **Swagger (Swaggo)**.

---

## 🚀 Teknologi yang Digunakan

* **Bahasa:** [Go](https://golang.org/)
* **Framework:** [Gin-Gonic](https://gin-gonic.com/)
* **Database:** [SQLite3](https://www.sqlite.org/index.html)
* **Autentikasi:** [JWT (golang-jwt)](https://github.com/golang-jwt/jwt)
* **Password Hashing:** [Bcrypt](https://godoc.org/golang.org/x/crypto/bcrypt)
* **Dokumentasi API:** [Swaggo (Gin-Swagger)](https://github.com/swaggo/gin-swagger)
* **Manajemen Database:** [golang-migrate](https://github.com/golang-migrate/migrate)
* **Environment Variables:** [godotenv](https://github.com/joho/godotenv)
* **Live Reload:** [Air](https://github.com/cosmtrek/air) (opsional)

---

## 📋 Cara Menjalankan Proyek

Untuk menjalankan proyek ini di komputer lokal Anda, ikuti langkah-langkah berikut:

### 1. Prasyarat

* [Go](https://golang.org/doc/install) (versi 1.21 atau lebih baru)
* [golang-migrate/migrate-cli](https://github.com/golang-migrate/migrate/tree/master/cmd/migrate) (diperlukan untuk menjalankan migrasi database)

### 2. Instalasi

1.  **Clone repository ini:**
    ```bash
    git clone [https://github.com/nadyaputriast/learn-rest-api-go.git](https://github.com/nadyaputriast/learn-rest-api-go.git)
    cd learn-rest-api-go
    ```

2.  **Buat file `.env`:**
    Buat file bernama `.env` di root direktori proyek dan salin konten di bawah ini. `JWT_SECRET` bisa diubah menjadi string acak yang aman.

    ```env
    # Port untuk server
    PORT=8080

    # Kunci rahasia untuk menandatangani token JWT
    JWT_SECRET=kunci-rahasia-super-aman-anda-123

    # Koneksi string untuk database (menggunakan file data.db)
    DATABASE_URL=file:data.db
    ```

3.  **Install dependensi:**
    Perintah ini akan mengunduh semua library yang diperlukan yang tercantum di `go.mod`.
    ```bash
    go mod tidy
    ```

### 3. Database

Proyek ini menggunakan `golang-migrate` untuk mengelola skema database.

* **Jalankan Migrasi (Membuat tabel):**
    Perintah ini akan membaca file di `cmd/migrate/migrations` dan membuat tabel `users`, `events`, dan `attendees` di dalam file `data.db`.

    ```bash
    migrate -database "sqlite3://${PWD}/data.db" -path cmd/migrate/migrations up
    ```

### 4. Menjalankan Server

Ada dua cara untuk menjalankan server:

* **Mode Standar:**
    Perintah ini akan meng-compile dan menjalankan file `main.go` yang ada di dalam `cmd/api`.
    ```bash
    go run ./cmd/api
    ```

* **Mode Live-Reload (Menggunakan Air):**
    Proyek ini sudah dikonfigurasi dengan file `.air.toml`. Jika Anda telah menginstal `air`, Anda bisa menjalankannya untuk mode pengembangan. Server akan otomatis restart setiap kali Anda menyimpan perubahan pada file `.go`.
    ```bash
    air
    ```

Server Anda sekarang seharusnya berjalan di **`http://localhost:8080`**.

---

## 📚 Dokumentasi API (Swagger)

Setelah server berjalan, Anda dapat mengakses dokumentasi API lengkap yang dibuat secara otomatis oleh Swagger.

Buka browser Anda dan kunjungi:
**[http://localhost:8080/swagger/index.html](http://localhost:8080/swagger/index.html)**

Di sana Anda dapat melihat semua *endpoint* yang tersedia, *payload* yang diharapkan, dan bahkan mencoba mengirim permintaan API langsung dari browser.



---

## 🛣️ Daftar Endpoint

Berikut adalah ringkasan *endpoint* yang tersedia dalam API ini:

<details>
<summary><strong>Auth Endpoints</strong> (Otentikasi)</summary>

* `POST /api/v1/auth/register`: Mendaftarkan pengguna baru.
* `POST /api/v1/auth/login`: Login dan mendapatkan token JWT.

</details>

<details>
<summary><strong>Event Endpoints</strong> (Manajemen Acara)</summary>

* `GET /api/v1/events`: Mendapatkan daftar semua event.
* `GET /api/v1/events/:id`: Mendapatkan detail satu event.
* `POST /api/v1/events`: Membuat event baru (Perlu autentikasi).
* `PUT /api/v1/events/:id`: Memperbarui event (Perlu autentikasi, hanya pemilik).
* `DELETE /api/v1/events/:id`: Menghapus event (Perlu autentikasi, hanya pemilik).

</details>

<details>
<summary><strong>Attendee Endpoints</strong> (Manajemen Peserta)</summary>

* `GET /api/v1/events/:id/attendees`: Mendapatkan semua peserta dari sebuah event.
* `GET /api/v1/attendees/:id/events`: Mendapatkan semua event yang diikuti oleh seorang pengguna.
* `POST /api/v1/events/:id/attendees/:userId`: Menambahkan pengguna sebagai peserta (Perlu autentikasi, hanya pemilik event).
* `DELETE /api/v1/events/:id/attendees/:userId`: Menghapus peserta dari event (Perlu autentikasi, hanya pemilik event).

</details>