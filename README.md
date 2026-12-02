# CRUD Sistem Informasi Perpustakaan

Tugas Praktikum Basis Data, Semester Ganjil 2026/2027.

- Nama: Ardian Dwi Ramadhani
- NIM: 26091397177
- Kelas: 2026 E
- Program Studi: Sarjana Terapan Manajemen Informatika, Fakultas Vokasi UNESA

Satu basis data (`db_perpustakaan`) dikelola oleh tiga aplikasi dengan fitur yang sama:
modul Buku (CRUD penuh) dan modul Peminjaman (JOIN, transaksi, pengembalian).

## Struktur

| Folder | Isi |
|---|---|
| `database/` | Skrip `db_perpustakaan.sql` |
| `perpus-php/` | Aplikasi PHP Native |
| `perpus-flask/` | Aplikasi Python (Flask) |
| `perpus-js/` | Aplikasi JavaScript (Node.js + Express) |
| `screenshots/` | Tangkapan layar pengujian (`php/`, `flask/`, `js/`) |

## Persiapan Basis Data

1. Jalankan MySQL (XAMPP).
2. Buka `http://localhost/phpmyadmin`, tab **Import**, pilih `database/db_perpustakaan.sql`, lalu **Import**.

## Menjalankan Aplikasi

### PHP
```
cd perpus-php
C:\xampp\php\php.exe -S localhost:8000
```
Buka `http://localhost:8000`.

### Python Flask
```
cd perpus-flask
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
flask --app app run --debug
```
Buka `http://127.0.0.1:5000`.

### JavaScript (Node.js)
```
cd perpus-js
copy .env.example .env
npm install
npm start
```
Buka `http://localhost:3000`.

## Skenario Pengujian

Setiap aplikasi diuji dengan 14 skenario (tambah, cari, edit, hapus, validasi,
penolakan foreign key, peminjaman, pengembalian, dan stok). Hasilnya ada di
folder `screenshots/php`, `screenshots/flask`, dan `screenshots/js`.
