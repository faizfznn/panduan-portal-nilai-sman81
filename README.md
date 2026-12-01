# Panduan Pengelolaan Portal Nilai SMAN 81 Jakarta (Untuk Ayah)

Sekarang Ayah **tidak perlu menginstal aplikasi coding, Node.js, Git, ataupun membuat akun GitHub/Vercel** untuk menambahkan ujian baru (seperti Kelas XII) atau memperbarui nilai susulan. Semua bisa dilakukan langsung lewat browser!

- **Link Portal untuk Siswa:** https://hasil-asas-pkwu.vercel.app/
- **Link Panel Admin untuk Ayah:** https://hasil-asas-pkwu.vercel.app/admin

---

## Cara Utama — Upload & Kelola Ujian Langsung dari Browser (Tanpa Instal Apa Pun)

### 1. Buka Panel Admin & Login
1. Buka browser (Chrome/Edge) di laptop atau HP, lalu kunjungi:  
   **https://hasil-asas-pkwu.vercel.app/admin**
2. Masukkan **Username** dan **Password** admin yang sudah diberikan oleh Faiz, lalu klik **Masuk ke Panel Admin**.
3. Pastikan muncul kotak hijau bertuliskan **Mode Auto-Deploy GitHub Aktif**.

---

### 2. Syarat Format File Excel (`.xlsx`)
Pastikan file Excel yang diunggah memiliki baris header dengan kolom berikut:
- **`NISN`** (angka nomor induk siswa)
- **`Nama`** (nama lengkap siswa)
- **`Kelas`** (misal `XII.1`, `XII.2`, dst.)
- **`Status`** (`Selesai` atau `Belum`)
- **`Nilai`** (angka nilai `0–100`, atau kosong jika status masih `Belum`)

---

### 3. Cara Menambah Ujian / Card Kelas Baru (Misal Kelas XII)
1. Pada bagian **Buat Pengumuman Ujian Baru**, klik **Choose File** lalu pilih file Excel `.xlsx` yang ingin ditayangkan.
2. Sistem otomatis membaca file dan menampilkan ringkasan jumlah siswa (`Selesai` / `Belum`) serta tabel contoh 5 baris pertama untuk memastikan datanya benar.
3. Lengkapi data formulir di bawahnya:
   - **Judul Pengumuman / Ujian:** misalnya `ASAS Semester Ganjil PKWU`
   - **Kelas / Tingkat:** misalnya `Kelas XII`
   - **Batas KKM:** misalnya `80`
   - **Mata Pelajaran:** misalnya `Prakarya dan Kewirausahaan (PKWU)`
   - **Semester / Periode:** misalnya `Semester Ganjil 2026/2027`
   - Pastikan kotak **Langsung tampilkan sebagai card di halaman depan siswa** tercentang (atau hilangkan centangnya jika ingin disimpan sebagai *Draft* dulu).
4. Klik tombol **Simpan & Buat Card Ujian Baru**.
5. Tunggu sekitar **1 menit** sampai website selesai diperbarui otomatis. Setelah itu buka **https://hasil-asas-pkwu.vercel.app/** — card ujian baru sudah langsung tampil dan siap dibagikan ke siswa.

---

### 4. Cara Update Nilai Susulan / Edit / Sembunyikan Ujian
Di kolom sebelah kanan (**Ujian Tersimpan**), setiap ujian memiliki tombol pengaturan:
- **Buka:** langsung membuka halaman cek NISN untuk ujian tersebut (link-nya bisa disalin dan dibagikan ke grup kelas).
- **Update Excel:** klik tombol ini untuk memperbarui nilai ujian yang sudah ada (misal ada siswa susulan), lalu pilih file Excel terbaru dan klik **Simpan Pembaruan Data Ujian**.
- **Sembunyikan / Tampilkan:** menyembunyikan sementara pengumuman dari halaman siswa (*Draft*) tanpa menghapus datanya.
- **Hapus:** menghapus ujian dari portal (klik dua kali untuk konfirmasi **Yakin Hapus?**).

---

## Opsi Lanjutan — Jika Suatu Saat Ingin Mengubah Tampilan/Kode Sendiri

Jika di kemudian hari Ayah ingin mengubah warna, teks, atau desain website sendiri lewat **Google Antigravity**, lakukan persiapan berikut (cukup 1 kali):

1. Instal **Node.js LTS** (https://nodejs.org), **Git for Windows** (https://git-scm.com/download/win), dan **Google Antigravity** (https://antigravity.google).
2. Buat akun **GitHub** (https://github.com/signup) lalu kirim username-nya ke Faiz untuk diundang sebagai *Collaborator* di repo private `faizfznn/hasil-asas-pkwu`.
3. Setelah menerima undangan di https://github.com/notifications, buka **Antigravity Chat** lalu minta:
   > *"Tolong clone `https://github.com/faizfznn/hasil-asas-pkwu.git` ke `Documents/portal-nilai` dan jalankan `npm install`."*
4. Untuk menguji perubahan di laptop, jalankan `npm run dev` (`http://localhost:5173`), lalu commit & push ke `origin/main` agar otomatis tayang di Vercel.
