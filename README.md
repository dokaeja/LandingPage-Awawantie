# LandingPage-Awawantie

Landing page **Sop Iga Awawantie**, rumah makan keluarga di Klaten (menu: sop iga, iga bakar, iga penyet). Project mata kuliah Digital Bisnis, Universitas AMIKOM Yogyakarta.

> **Status:** versi online sudah tidak aktif. Project hanya bisa dijalankan secara lokal dengan langkah di bawah.

## Gambaran Umum

Aplikasi web berbasis **Laravel** dengan satu halaman (*single page*) dan satu route, `GET /`, yang me-render `resources/views/welcome.blade.php`. Tidak ada fitur login, form, atau penggunaan database untuk halaman ini.

Section pada halaman:

| ID | Isi |
| :--- | :--- |
| `#home` | Hero, headline, tombol "Lihat Menu" |
| `#menu` | Tiga kartu menu: Sop Iga, Iga Bakar, Iga Penyet |
| `#lokasi` | Google Maps *embed*, alamat, jam operasional (09.00 - 17.00) |
| `#kontak` | Layanan pesan antar dan katering, tombol WhatsApp |
| `#footer` | Media sosial dan tautan platform delivery |

Navbar *sticky* dengan menu hamburger di mobile, efek *fade-up* saat scroll, dan *active link* sesuai posisi scroll (JavaScript inline di akhir `welcome.blade.php`).

## Tech Stack

| Komponen | Versi / Sumber |
| :--- | :--- |
| Backend | Laravel `^13.8`, PHP `^8.3` |
| Templating | Blade |
| Styling | Tailwind CSS via CDN (`cdn.tailwindcss.com`) |
| Font | Google Fonts: Playfair Display, Lora, Barlow Condensed |
| Peta | Google Maps Embed (iframe) |
| Build tool (opsional) | Vite `^8`, Tailwind `^4`, `laravel-vite-plugin` |
| Database default | SQLite (tidak dipakai oleh halaman ini) |
| Testing | PHPUnit `^12.5` |

## Struktur Direktori

Seluruh kode ada di subfolder `landingpage-websop/`.

```
LandingPage-Awawantie/
├── README.md
└── landingpage-websop/
    ├── app/                  # Model User, provider, controller dasar
    ├── bootstrap/            # app.php, providers.php
    ├── config/               # Konfigurasi Laravel
    ├── database/             # Migrasi (users, cache, jobs), seeder, factory
    ├── public/               # Entry point (index.php), favicon, robots.txt
    ├── resources/
    │   ├── views/
    │   │   └── welcome.blade.php   # Seluruh halaman landing page
    │   ├── css/app.css             # Bawaan Vite (tidak dimuat oleh view)
    │   └── js/app.js               # Bawaan Vite (tidak dimuat oleh view)
    ├── routes/web.php        # Route "/" -> view welcome
    ├── tests/                # Feature & Unit test bawaan
    ├── artisan               # CLI Laravel
    ├── composer.json         # Dependensi PHP
    ├── package.json          # Dependensi frontend (Vite, Tailwind)
    └── vite.config.js
```

Catatan: `welcome.blade.php` tidak memanggil `@vite`, sehingga halaman **tidak membutuhkan** `npm install` maupun `npm run build` untuk tampil.

## Requirements

| Kebutuhan | Keterangan |
| :--- | :--- |
| PHP | 8.3 atau lebih baru, dengan ekstensi umum Laravel: `ctype`, `curl`, `dom`, `fileinfo`, `mbstring`, `openssl`, `pdo_sqlite`, `tokenizer`, `xml` |
| Composer | Versi 2 |
| Git | Untuk clone repositori |
| Node.js + npm | **Opsional**, hanya jika ingin menjalankan Vite |
| Koneksi internet | **Wajib**: Tailwind CDN, Google Fonts, gambar placeholder (`placehold.co`), dan Google Maps dimuat dari internet |

## Instalasi dan Menjalankan

Repositori ini tidak menyertakan `.env.example` maupun folder `storage/`, jadi keduanya perlu dibuat manual.

**1. Clone dan masuk ke folder project**

```bash
git clone https://github.com/dokaeja/LandingPage-Awawantie.git
cd LandingPage-Awawantie/landingpage-websop
```

**2. Install dependensi PHP**

```bash
composer install
```

**3. Buat folder yang dibutuhkan Laravel**

Linux / macOS:

```bash
mkdir -p storage/framework/cache/data storage/framework/sessions storage/framework/views storage/logs bootstrap/cache
```

Windows (PowerShell):

```powershell
New-Item -ItemType Directory -Force storage/framework/cache/data, storage/framework/sessions, storage/framework/views, storage/logs, bootstrap/cache
```

**4. Buat file `.env`**

Buat file bernama `.env` di dalam `landingpage-websop/` dengan isi:

```env
APP_NAME="Sop Iga Awawantie"
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://localhost:8000

DB_CONNECTION=sqlite

SESSION_DRIVER=file
CACHE_STORE=file
QUEUE_CONNECTION=sync
```

Pengaturan `file` / `sync` membuat aplikasi berjalan tanpa migrasi database.

**5. Generate application key**

```bash
php artisan key:generate
```

**6. Jalankan server**

```bash
php artisan serve
```

Buka `http://localhost:8000`.
