*Sistem Reservasi Hotel*

== Sistem Reservasi Hotel adalah aplikasi berbasis web yang dirancang untuk mempermudah proses pemesanan kamar hotel secara online. Dengan sistem ini, pengguna dapat melihat daftar kamar hotel yang tersedia, melakukan reservasi sesuai tanggal yang diinginkan, serta mengelola data reservasi melalui dashboard admin.

*Fitur Utama*

-- Landing Page --
Menampilkan daftar kamar hotel lengkap dengan gambar, harga, dan fasilitas yang tersedia.

-- Reservasi Kamar --
User dapat memilih kamar, menentukan tanggal check-in dan check-out, serta melakukan booking dengan mengisi data diri.

-- Autentikasi User & Admin --

- User: registrasi & login untuk melihat riwayat booking.

- Admin: login untuk mengelola kamar dan reservasi.

-- Dashboard User --
Menampilkan daftar riwayat reservasi milik user yang sedang login.

-- Dashboard Admin --
 - CRUD data kamar hotel.
 - Mengelola daftar reservasi (ubah status: pending, confirmed, cancelled).

 
 *Ruang Lingkup*

1. Pengguna (User)

- Melihat daftar kamar hotel yang tersedia.

- Melakukan reservasi kamar dengan memilih tanggal check-in & check-out.

- Melihat daftar/riwayat reservasi setelah login.

*Administrator (Admin)*

- Login ke sistem untuk mengelola data.

- CRUD data kamar (menambah, mengedit, menghapus kamar).

- Melihat daftar reservasi yang masuk.

- Mengubah status reservasi (pending, confirmed, cancelled).

*Sistem*

- Menyimpan data user, kamar, dan reservasi dalam database.

- Menampilkan data sesuai peran (user/admin).




_____________________________________________________________________
_____________________________________________________________________




Software Requirements Specification (SRS) – Web Hotel
*1. Pendahuluan*
*1.1 Tujuan*

Tujuan dokumen ini adalah untuk mendefinisikan kebutuhan fungsional dan non-fungsional dari Web Hotel,
sebuah aplikasi berbasis web untuk manajemen hotel yang memudahkan admin dalam mengelola kamar dan pemesanan, 
serta memungkinkan tamu melakukan booking secara online.

*1.2 Usecase*
Aktor:

Admin – mengelola kamar, booking, laporan.
User / Tamu – melihat kamar, melakukan booking.

Web Hotel adalah sistem berbasis web yang menyediakan fitur untuk:

*Admin:*

1. Login / Logout – Admin dapat mengakses dashboard.

2. Dashboard Admin – Tampilan ringkas dengan navigasi ke Kamar dan Booking.

3. CRUD Kamar – Menambah, mengedit, menghapus, dan melihat daftar kamar.

4. Manajemen Booking – Melihat daftar booking tamu.

5. Filter & Sort Booking – Filter booking berdasarkan nama, email, check-in, check-out. Sort berdasarkan nama, kamar, tanggal check-in/out.

6. Export Booking – Ekspor booking ke PDF dan Excel.

*Tamu / Pengguna:*

1.Melihat daftar kamar hotel.

2.Melakukan booking kamar melalui form pemesanan.

3.Mendaftar dan login untuk melakukan booking.

Sistem dibangun dengan Laravel (backend) dan Tailwind CSS (frontend), menggunakan MySQL sebagai database.

*1.3 Definisi, Akronim, dan Singkatan*

CRUD → Create, Read, Update, Delete.

PDF → Portable Document Format.

Excel → Format spreadsheet Microsoft Excel.

Admin → Pengguna dengan hak akses penuh untuk mengelola sistem.

User / Tamu → Pengguna biasa yang melakukan booking kamar.

__________________________________________________________________________________________________________________

*2. Deskripsi Umum*
2.1 Perspektif Sistem

Web Hotel adalah sistem mandiri berbasis web yang dapat diakses melalui browser. Sistem ini menggunakan arsitektur client-server:

o Client → Browser (Chrome, Firefox, Edge, dll).

o Server → Laravel Framework, database MySQL, Tailwind CSS untuk tampilan.

2.2 Fungsi Sistem

Sistem menyediakan fungsi berikut:

Untuk Admin:

1. Manajemen Kamar

- Tambah kamar baru.

- Edit informasi kamar (nama, harga, deskripsi, gambar).

- Hapus kamar yang sudah tidak tersedia.

- Lihat daftar semua kamar.

2. Manajemen Booking

- Lihat daftar booking tamu.

- Filter booking berdasarkan nama, email, check-in, check-out.

- Urutkan booking berdasarkan nama, kamar, tanggal check-in/out.

- Ekspor booking ke PDF atau Excel.

3. Dashboard Admin

o Akses halaman khusus admin.

o Tampilan ringkas untuk navigasi ke Kamar dan Booking.

Untuk Tamu:

1. Lihat Daftar Kamar

Menampilkan daftar kamar beserta harga dan deskripsi.

2. Form Booking Kamar

Pilih kamar, tanggal check-in dan check-out, isi nama & email.

Booking tersimpan otomatis ke database.

3. Autentikasi

Registrasi dan login.

Akun default: admin dan user.

2.3 Karakteristik Pengguna

Admin: memiliki pengetahuan dasar tentang komputer dan web, mengelola data kamar dan booking.

User / Tamu: dapat menggunakan browser standar untuk booking kamar. Tidak perlu pengetahuan teknis khusus.

2.4 Batasan Sistem

Sistem hanya berbasis web, tidak tersedia versi mobile native.

Tidak terintegrasi dengan payment gateway (hanya booking offline).

Memerlukan koneksi internet untuk mengakses server.

3. Kebutuhan Fungsional
| ID | Fungsi            | Deskripsi                                                                  |
| -- | ----------------- | -------------------------------------------------------------------------- |
| F1 | Autentikasi       | Login & register untuk admin dan user.                                     |
| F2 | Dashboard Admin   | Menampilkan menu navigasi ke manajemen kamar dan booking.                  |
| F3 | CRUD Kamar        | Admin dapat menambah, mengedit, menghapus, dan melihat daftar kamar.       |
| F4 | Manajemen Booking | Admin dapat melihat daftar booking tamu.                                   |
| F5 | Filter Booking    | Admin dapat filter booking berdasarkan nama, email, check-in, check-out.   |
| F6 | Sorting Booking   | Admin dapat urutkan booking berdasarkan nama, kamar, tanggal check-in/out. |
| F7 | Export Booking    | Admin dapat mengunduh laporan booking dalam format PDF atau Excel.         |
| F8 | Booking Kamar     | Tamu dapat melakukan booking dengan memilih kamar dan tanggal.             |
| F9 | Tampilan Kamar    | Tamu dapat melihat daftar kamar beserta harga dan deskripsi.               |

4. Kebutuhan Non-Fungsional
| Kategori     | Deskripsi                                                                                  |
| ------------ | ------------------------------------------------------------------------------------------ |
| Performa     | Sistem dapat menampilkan daftar kamar dan booking dalam waktu < 2 detik untuk < 1000 data. |
| Keamanan     | Menggunakan autentikasi Laravel untuk login, hanya admin yang bisa mengakses CRUD.         |
| Skalabilitas | Bisa ditambah modul pembayaran, notifikasi email, dan dashboard statistik di masa depan.   |
| Platform     | Browser desktop modern (Chrome, Firefox, Edge).                                            |
| Antarmuka    | Menggunakan Tailwind CSS untuk tampilan responsif dan user-friendly.                       |
| Database     | MySQL, terstruktur dengan tabel users, rooms, bookings.                                    |

5. Struktur Database (High Level)

Tabel admins
| Kolom      | Tipe Data    | Keterangan                  |
| ---------- | ------------ | --------------------------- |
| id (PK)    | INT          | Primary key, auto increment |
| name       | VARCHAR(100) | Nama admin                  |
| email      | VARCHAR(100) | Email unik admin            |
| password   | VARCHAR(255) | Password terenkripsi (hash) |
| created_at | TIMESTAMP    | Waktu dibuat                |
| updated_at | TIMESTAMP    | Waktu diperbarui            |


   Tabel users
| Field      | Tipe     | Keterangan              |
| ---------- | -------- | ----------------------- |
| id         | int      | Primary key             |
| name       | varchar  | Nama pengguna           |
| email      | varchar  | Email login             |
| password   | varchar  | Password terenkripsi    |
| role       | varchar  | admin / user            |
| timestamps | datetime | created_at & updated_at |

Tabel rooms
| Field      | Tipe     | Keterangan              |
| ---------- | -------- | ----------------------- |
| id         | int      | Primary key             |
| nama       | varchar  | Nama kamar              |
| deskripsi  | text     | Deskripsi kamar         |
| harga      | int      | Harga per malam         |
| gambar     | varchar  | URL gambar              |
| timestamps | datetime | created_at & updated_at |

Tabel bookings
| Field             | Tipe     | Keterangan                                         |
| ----------        | -------- | -----------------------                            |
| id                | int      | Primary key                                        |
| nama              | varchar  | Nama tamu                                          |
| email             | varchar  | Email tamu                                         |
| room_id           | int      | Foreign key ke rooms                               |
| check_in          | date     | Tanggal check-in                                   |
| check_out         | date     | Tanggal check-out                                  |
| payment_status    | ENUM     | Status Pembayaran(pending, paid, failed)           |
| payment_method    | ENUM     | Metode Pembayaran (cash,bank_transfer, E-wallet)   |
| timestamps        | datetime | created_at & updated_at                            |

*Alur Proses High-Level*

1. User / Tamu
- Registrasi / login → Akses halaman daftar kamar → Pilih kamar → Isi form booking → Submit → Booking tersimpan di database.

2. Admin
- Login → Dashboard → Kelola kamar → Pantau booking → Filter / sort → Ekspor laporan.

3. Database
- Semua data CRUD dan booking disimpan di MySQL, dengan relasi antar tabel (admins, users, rooms, bookings).


*Gambar ERD*

![GAMBAR ERD](<foto erd/Untitled diagram-2025-10-08-081113.png>)

6. Antarmuka Pengguna (UI)

- Halaman Home: menampilkan daftar kamar untuk tamu.

- Halaman Booking: form booking kamar.

- Dashboard Admin: navigasi ke CRUD Kamar dan Booking.

- Halaman CRUD Kamar: tambah, edit, hapus kamar.

- Halaman Booking Admin: daftar booking, filter, sort, export PDF/Excel.

7. Alur Penggunaan Sistem

1.Admin:

- Login → masuk dashboard.

- Pilih menu Kamar → tambah/edit/hapus kamar.

- Pilih menu Booking → filter, sort, ekspor laporan.

2.Tamu / User:

- Register / login → akses halaman home.

- Pilih kamar → isi form booking → submit.

- Booking tersimpan di database → dapat dilihat oleh admin.

8. Reaksi Umum
- Admin: mudah mengelola data kamar & booking, laporan otomatis siap diunduh.

- Tamu: proses booking sederhana, user-friendly.

- Developer: kode modular & mudah dikembangkan (CRUD, export, filter, sort).






*ARSITEKTUR*
 
--- Frontend ---
- HTML
- TAILWIND CSS
- JavaScript
- Blade

--- Backend ---
- PHP
- MySQL

--- FRAMEWORK ---
- LARAVEL
![Gambar Arsitektur Diagram](<foto erd/Untitled diagram-2025-10-09-003652.png>)