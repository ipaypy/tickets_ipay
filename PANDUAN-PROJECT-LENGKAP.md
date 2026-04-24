# Panduan Lengkap Project Tickets (Versi Mudah Dipahami)

Dokumen ini dibuat untuk membantu kamu memahami project ini dari awal sampai bisa jalan dan bisa dipakai untuk demo lab keamanan.

## 1. Project Ini Tentang Apa?

Project ini adalah aplikasi Laravel untuk latihan secure coding.

Fitur utamanya:
- Aplikasi tiket (CRUD ticket)
- Lab keamanan (XSS, SQL Injection, CSRF, Authentication, Authorization, BAC/IDOR, File Upload)
- Versi aman (secure) dan versi rentan (vulnerable) untuk perbandingan
- Testing dan tooling keamanan (PHPUnit, PHPStan, Composer Audit, Security Checker, Telescope)

Tujuan project:
- Belajar cara serangan terjadi
- Belajar cara pencegahan yang benar di Laravel

## 2. Teknologi yang Dipakai

Dari `composer.json`, stack utama project:
- PHP `^8.2`
- Laravel Framework `^12.0`
- Laravel Telescope
- Pest/PHPUnit untuk test
- PHPStan untuk static analysis
- `enlightn/security-checker` untuk cek kerentanan dependency

## 3. Struktur Folder Utama (Simple)

Berikut folder yang paling penting:

- `app/`
  - Isi logic backend Laravel.
  - `Http/Controllers/` berisi controller untuk tiap lab dan fitur.
  - `Models/` berisi model database (`User`, `Ticket`, dll).
  - `Policies/` berisi policy authorization (`TicketPolicy`).

- `routes/`
  - Definisi URL aplikasi.
  - `web.php` berisi hampir semua route fitur dan lab.
  - `auth.php` berisi route login/register/reset password bawaan Laravel.

- `resources/views/`
  - Semua tampilan Blade.
  - Dibagi per modul: `tickets/`, `xss-lab/`, `sqli-lab/`, `csrf-lab/`, `bac-lab/`, `file-upload-lab/`, dll.

- `database/`
  - `migrations/` untuk struktur tabel.
  - `seeders/` untuk data awal/testing.

- `tests/`
  - Test unit dan feature.

- `.github/workflows/`
  - CI GitHub Actions (`laravel.yml`) untuk auto test saat push/pull request.

- `public/`
  - Web root yang diakses browser.

- `storage/`
  - Log aplikasi, cache, file runtime.

## 4. Peta Controller Penting

Di `app/Http/Controllers/`:
- `TicketController.php` -> CRUD ticket utama
- `ValidationLabController.php` -> demo input validation secure vs vulnerable
- `XSSLabController.php` -> lab XSS
- `SqliLabController.php` -> lab SQL Injection
- `CsrfLabController.php` -> lab CSRF
- `SecurityTestController.php` -> halaman testing/security checklist
- `Auth/AdminController.php` -> dashboard admin, users, reports
- `Lab/SecureController.php` -> BAC secure (dengan policy)
- `Lab/VulnerableController.php` -> BAC vulnerable (contoh IDOR)
- `FileUpload/` -> secure upload dan vulnerable upload
- `VulnerableAuth/` -> auth yang sengaja rentan untuk pembelajaran

## 5. Peta View (Folder Tampilan)

Di `resources/views/`:
- `tickets/` -> halaman ticket (index, create, edit, show)
- `auth/` -> login/register/dashboard secure
- `vulnerable-auth/` -> versi auth rentan
- `validation-lab/` -> index, secure, vulnerable
- `xss-lab/` -> halaman XSS secure/vulnerable
- `sqli-lab/` -> halaman SQLi
- `csrf-lab/` -> overview, how-it-works, attack, protection, ajax
- `bac-lab/` -> secure/vulnerable dashboard dan tickets
- `file-upload-lab/` -> overview, logging, upload basics, secure, vulnerable
- `security-testing/` -> halaman test keamanan tambahan

## 6. Cara Menjalankan Project (Lokal)

Langkah cepat:

1. Install dependency PHP
```bash
composer install
```

2. Siapkan environment
```bash
cp .env.example .env
php artisan key:generate
```

3. Siapkan database
- Buat database baru (misal: `tickets`), lalu sesuaikan `.env`
- Jalankan migration + seeding:
```bash
php artisan migrate --seed
```

4. Jalankan server
```bash
php artisan serve
```

5. Buka di browser
- `http://127.0.0.1:8000`

## 7. Akun Login Test (Seeder)

Dari seeder, akun umum yang dipakai:
- Admin: `admin@wikrama.sch.id` / `password`
- Staff: `staff@wikrama.sch.id` / `password`
- User: `budi@student.wikrama.sch.id` / `password`
- User: `siti@student.wikrama.sch.id` / `password`

Catatan:
- Gunakan admin untuk akses route `/admin`
- Gunakan staff untuk cek role menengah (misalnya reports)
- Gunakan user biasa untuk uji batas akses

## 8. URL Penting per Modul

### A. Core
- Home: `/`
- Dashboard secure: `/dashboard`
- Tickets: `/tickets`

### B. Demo Blade
- `/demo-blade`

### C. Input Validation
- `/validation-lab`
- `/validation-lab/vulnerable`
- `/validation-lab/secure`

### D. XSS Lab
- `/xss-lab`
- plus sub-halaman secure/vulnerable reflected, stored, DOM

### E. CSRF Lab
- `/csrf-lab`
- `/csrf-lab/how-it-works`
- `/csrf-lab/attack-demo`
- `/csrf-lab/protection-demo`
- `/csrf-lab/ajax-demo`

### F. SQL Injection Lab
- `/sqli-lab`
- `/sqli-lab/how-it-works`
- `/sqli-lab/vulnerable-search`
- `/sqli-lab/vulnerable-login`
- `/sqli-lab/blind-sqli`
- `/sqli-lab/secure-search`
- `/sqli-lab/cheatsheet`

### G. Authentication/Authorization Lab
- `/auth-lab`
- `/authorization-lab`
- `/vulnerable/login`
- `/vulnerable/show-users`
- `/admin`
- `/reports`

### H. BAC/IDOR Lab
- `/bac-lab`
- `/bac-lab/comparison`
- `/bac-lab/secure/tickets`
- `/bac-lab/vulnerable/tickets`

### I. File Upload Lab
- `/file-upload-lab`
- `/file-upload-lab/overview/logging`
- `/file-upload-lab/overview/upload-basics`
- `/file-upload-lab/vulnerable`
- `/file-upload-lab/secure`

### J. Telescope
- `/telescope`

## 9. Testing & Security Commands

### PHPUnit / Pest
```bash
php artisan test --testdox
```

### PHPStan
Wajib kasih path analisa:
```bash
php vendor/bin/phpstan analyse app/ routes/ --level=max
```

### Composer Audit (SCA)
```bash
composer audit
```

### Security Checker (package sudah ada)
```bash
php vendor/bin/security-checker security:check
```

### GitHub Actions
CI workflow ada di:
- `.github/workflows/laravel.yml`

## 10. Alur Besar Project (Biar Kebayang)

Alur request sederhana:
1. User akses URL
2. Route di `routes/web.php` menentukan controller
3. Controller proses request (validasi, auth, query)
4. Model akses database
5. Controller kirim data ke Blade view
6. View ditampilkan ke browser

## 11. File yang Sering Kamu Sentuh Saat Development

Kalau mau ubah fitur, biasanya kamu edit:
- Route: `routes/web.php`
- Logic: `app/Http/Controllers/...`
- Tampilan: `resources/views/...`
- Validasi model/rules: request class atau controller
- Data awal demo: `database/seeders/DatabaseSeeder.php`

## 12. Troubleshooting Cepat

### 1) Error: Target class tidak ditemukan
Biasanya karena namespace/controller tidak cocok.
Solusi:
- Cek `use ...Controller` di route
- Cek namespace di file controller
- Jalankan:
```bash
composer dump-autoload
php artisan optimize:clear
```

### 2) Route 404
- Cek route ada di `routes/web.php`
- Cek middleware auth/role
- Cek login status user

### 3) Permission/akses ditolak (403)
- Cek role user (admin/staff/user)
- Cek policy/gate/middleware role

### 4) Test gagal
- Baca pesan error detail
- Pastikan data seed/migration sinkron
- Cek perubahan route auth/profile

## 13. Catatan Penting Keamanan

- Jangan pernah percaya input user tanpa validasi server-side
- Selalu escape output di Blade (`{{ }}`) kecuali sangat perlu raw HTML
- Pakai policy/gate untuk authorization
- Jangan mencontoh implementasi vulnerable untuk production
- Gunakan lab vulnerable hanya untuk pembelajaran

## 14. Ringkasan Singkat

Kalau mau paham project ini cepat:
1. Mulai dari `routes/web.php` (peta URL)
2. Lanjut ke controller per modul
3. Lihat view per folder lab
4. Jalankan seeder untuk data demo
5. Coba login 3 role (admin/staff/user) dan bandingkan akses

Selesai. Dengan dokumen ini, kamu harus bisa baca struktur project dan tahu folder mana yang harus dibuka dulu saat ingin edit fitur tertentu.
