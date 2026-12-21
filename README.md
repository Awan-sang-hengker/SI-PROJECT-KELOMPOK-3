# Kantin Naura's Kitchen – Sistem Saldo Deposit & Transaksi Makanan (SI PROJECT KELOMPOK 3)

Aplikasi web berbasis **PHP** dan **MySQL** (dihosting menggunakan **InfinityFree**) untuk mengelola saldo deposit dan pencatatan transaksi makanan harian di **Kantin Naura's Kitchen**. Aplikasi ini menyediakan dua antarmuka terpisah untuk **Pengelola (Admin)** dan **Penghuni Kos**.

> **Live Demo:** `https://naura-kitchen.infinityfree.me/index.php`

---

## Fitur Utama

### Panel Pengelola (Admin)
- **Ringkasan Dashboard**: Menampilkan statistik jumlah penghuni aktif, total deposit masuk, total transaksi hari ini, jumlah penghuni dengan saldo minus (kasbon), serta daftar aktivitas transaksi terbaru.
- **Manajemen Data Penghuni (CRUD)**: Tambah, ubah, nonaktifkan, dan hapus data penghuni (nama lengkap, nomor kamar, kontak, akun login, serta saldo awal), dilengkapi modal **Lihat Riwayat** per penghuni dan proteksi agar penghuni yang masih memiliki kasbon tidak dapat dihapus sebelum melunasi saldonya.
- **Tambah Saldo / Deposit**: Pencatatan setoran deposit penghuni yang terpisah dari transaksi makanan, lengkap dengan catatan dan riwayat setoran.
- **Daftar Menu (CRUD)**: Pengelolaan daftar menu makanan beserta harganya.
- **Transaksi Makanan**: Pencatatan konsumsi harian dengan pratinjau sisa saldo secara *real-time*, perhitungan total harga otomatis berdasarkan jumlah porsi, pemotongan saldo otomatis, serta opsi **Izinkan kasbon jika saldo kurang**.
- **Laporan & Rekapitulasi**: Filter laporan berdasarkan rentang tanggal dan penghuni, menampilkan tabel rekapitulasi saldo akhir serta riwayat transaksi terfilter dengan tampilan siap cetak (*print-ready*).

### Portal Penghuni
- **Kartu Saldo Terkini**: Menampilkan informasi profil (nama dan nomor kamar) serta sisa saldo dengan indikator status otomatis (**Aman**, **Saldo Menipis**, atau **Kasbon**).
- **Riwayat Pribadi & Filter Tanggal**: Menampilkan riwayat setoran deposit dan riwayat transaksi makanan pribadi yang dapat difilter berdasarkan rentang tanggal.

---

## Teknologi yang Digunakan

- **Frontend**: HTML5, CSS, Vanilla JavaScript
- **Backend**: PHP
- **Database**: MySQL / MariaDB
- **Hosting & Database**: InfinityFree

---

## Akun Demo

| Peran | Nama Pengguna | Kata Sandi |
| :--- | :--- | :--- |
| **Pengelola (Admin)** | `admin` | `admin123` |

---

## Lisensi

Proyek ini adalah proyek mata kuliah Sistem Informasi sehingga bebas digunakan dan dikembangkan untuk kebutuhan pembelajaran maupun operasional kantin.
