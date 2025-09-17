# Reservasi Hotel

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
