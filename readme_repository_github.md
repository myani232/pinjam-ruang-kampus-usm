# Pinjam Ruang Kampus — Universitas Sapta Mandiri

Aplikasi web berbasis antarmuka *mobile-first* untuk memudahkan mahasiswa dan civitas akademika **Universitas Sapta Mandiri** dalam mengecek ketersediaan ruang kelas, laboratorium, maupun aula serta mengajukan peminjaman ruangan secara mandiri.

---

## Fitur Utama

- **Autentikasi & Akun Demo:** Masuk menggunakan NIM atau email kampus, dilengkapi fitur isi cepat akun demo, pendaftaran akun baru, dan simulasi lupa kata sandi.
- **Daftar & Pencarian Ruangan Real-time:** Menampilkan status ketersediaan ruangan (*Tersedia* / *Terpakai*), jadwal, kapasitas, dan lokasi gedung beserta pencarian cepat.
- **Form Peminjaman Interaktif:** Pengajuan peminjaman ruangan dengan pemilihan jadwal, alasan kegiatan, serta simulasi status pengajuan (*Menunggu* / *Disetujui*).
- **Riwayat & Simulasi Persetujuan:** Memantau daftar pengajuan lengkap dengan simulasi persetujuan (*Setujui* / *Tolak*) yang otomatis memperbarui status ketersediaan ruangan.
- **Profil Mahasiswa & Penyimpanan Lokal:** Menampilkan informasi akademik mahasiswa serta menyimpan seluruh perubahan data di `localStorage` browser (dilengkapi tombol *Reset Data Demo*).

---

## Struktur Proyek

```text
pinjam-ruang-kampus-usm/
├── index.html          # File utama aplikasi (HTML, Tailwind CSS CDN, dan JavaScript)
├── image_09e611.png    # (Opsional) File logo Universitas Sapta Mandiri (otomatis fallback ke SVG jika tidak ada)
└── README.md           # Dokumentasi repository
```

---

## Cara Menjalankan Secara Lokal

1. Unduh atau *clone* repository ini ke komputer Anda:
   ```bash
   git clone https://github.com/USERNAME_ANDA/pinjam-ruang-kampus-usm.git
   ```
2. Masuk ke folder proyek:
   ```bash
   cd pinjam-ruang-kampus-usm
   ```
3. Buka file `index.html` langsung menggunakan browser modern (Chrome, Edge, Firefox, atau Safari). Tidak memerlukan instalasi *backend* atau *build tools* tambahan.

---

## Cara Hosting di GitHub Pages

1. Pastikan file utama HTML sudah diberi nama **`index.html`** di dalam repository.
2. Buka menu **Settings** pada repository GitHub Anda, lalu pilih tab **Pages**.
3. Pada bagian **Build and deployment > Branch**, pilih **`main`** dan folder **`/ (root)`**, kemudian klik **Save**.
4. Tunggu 1–2 menit hingga tautan situs aktif muncul di bagian atas halaman **Pages**.

---

## Teknologi yang Digunakan

- **HTML5**
- **Tailwind CSS (via CDN)**
- **JavaScript (Vanilla ES6+ & Web Storage API / `localStorage`)**
- **Google Fonts (`Plus Jakarta Sans` & `Inter`)**

---

© 2025 **Universitas Sapta Mandiri** · Versi 1.2.0