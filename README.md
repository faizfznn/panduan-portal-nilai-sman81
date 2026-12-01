# Panduan Portal Pengumuman Nilai Sekolah (SMAN 81 Jakarta)

Panduan langkah demi langkah untuk mengelola portal pengumuman nilai universal SMAN 81 Jakarta (https://hasil-asas-pkwu.vercel.app/) langsung dari laptop pribadi menggunakan **Antigravity Chat** (tanpa perlu membuka IDE).

Website ini sudah mendukung **banyak card ujian sekaligus** (misal Kelas XI, Kelas XII, dan ulangan berikutnya) serta dilengkapi halaman **Panel Admin (`/admin`)** untuk upload file Excel secara langsung saat dijalankan di laptop.

- **Repository Kode Utama:** https://github.com/faizfznn/hasil-asas-pkwu
- **Website Aktif (Vercel Faiz):** https://hasil-asas-pkwu.vercel.app/

---

## 1. Persiapan di Laptop (Cukup Dilakukan 1 Kali Saja)

Instal 3 aplikasi gratis berikut di Windows dan buat 1 akun GitHub:

1. **Node.js (pilih versi LTS)**  
   Unduh di https://nodejs.org → pilih tombol **LTS** → instal dengan klik **Next** terus sampai selesai.
2. **Git for Windows**  
   Unduh di https://git-scm.com/download/win → pilih **64-bit Git for Windows Setup** → instal dengan klik **Next** terus sampai selesai.
3. **Google Antigravity (Aplikasi Chat AI — Tidak Perlu Pakai IDE)**  
   Unduh di https://antigravity.google → pilih unduh **Antigravity** versi Windows. Instal lalu buka dan login menggunakan akun Google (Gmail).  
   *(Cukup pakai tampilan chat utamanya saja, tidak perlu klik `Open IDE` di pojok kanan atas.)*
4. **Buat Akun GitHub**  
   Daftar gratis di https://github.com/signup.  
   *(Tidak perlu membuat akun Vercel, karena website sudah otomatis terhubung ke GitHub dan Vercel milik Faiz.)*

> **Penting:** Setelah menginstal Node.js dan Git, tutup lalu buka ulang aplikasi **Antigravity** agar mengenali perintah `node`, `npm`, dan `git`.

---

## 2. Kirim Username GitHub ke Faiz & *Clone* Repository

Karena repository `hasil-asas-pkwu` bersifat **Private** (untuk menjaga kerahasiaan data nilai siswa):

1. **Kirim username GitHub Ayah ke Faiz** lewat WhatsApp agar Faiz mengundang Ayah sebagai *Collaborator*.
2. Setelah Faiz mengirim undangan, buka email atau https://github.com/notifications lalu klik **Accept invitation**.
3. Buka aplikasi **Antigravity**, klik **+ New Conversation**, lalu kirim pesan ini di kotak chat:

   > *"Tolong buatkan folder `portal-nilai` di `Documents`, lalu clone repository `https://github.com/faizfznn/hasil-asas-pkwu.git` ke dalamnya dan jalankan `npm install`."*

   *(Jika Windows memunculkan jendela login GitHub saat proses clone, klik **Sign in with your browser** dan masuk dengan akun GitHub Ayah.)*

4. Setelah selesai, tambahkan folder `portal-nilai` ke daftar **Projects** di sidebar kiri Antigravity (lewat menu **Workspace** di kiri atas atau ikon folder di sebelah **Projects**).

> Jika muncul pesan `Repository not found`, pastikan undangan *Collaborator* di Langkah 2 sudah diklik **Accept invitation**.

---

## 3. Taruh File Excel di `excel-input/` & Ubah Jadi Data Web

Di dalam folder proyek sudah tersedia folder **`excel-input/`** khusus untuk menampung file `.xlsx` mentah. File `.xlsx` di folder tersebut **otomatis diabaikan Git (`.gitignore`)** sehingga aman dan tidak ikut ter-upload ke GitHub.

### Syarat Format Excel
Pastikan file `.xlsx` hasil ujian memiliki kolom berikut pada baris header:
`NISN`, `Nama`, `Kelas`, `Status` (`Selesai` / `Belum`), dan `Nilai`.

### Cara A — Taruh Excel di `excel-input/` lalu Chat Antigravity (Paling Ringkas)
1. Salin file `.xlsx` baru (misal `Hasil-ASAS-PKWU-12.xlsx`) ke dalam folder **`excel-input/`**.
2. Di chat Antigravity, kirim pesan:
   > *"Tolong ubah file `excel-input/Hasil-ASAS-PKWU-12.xlsx` menjadi card ujian baru untuk Kelas XII PKWU dengan KKM 80, cek build-nya, lalu commit dan push ke `origin/main`."*
   *(Script konversi Excel → JSON ada di `scripts/sync-excel.mjs` dan dijalankan via `npm run sync-data -- Hasil-ASAS-PKWU-12.xlsx asas-pkwu-12`.)*

### Cara B — Pakai Panel Admin Lokal (`/admin`)
1. Minta di chat Antigravity: *"Tolong jalankan `npm run dev` supaya ayah bisa buka Panel Admin."*
2. Buka di browser: `http://localhost:5173/admin`
3. Login dengan akun admin:
   - **Username:** `admin81`
   - **Password:** `sman81pkwu`
   *(atau sesuai password yang disetel Faiz di `.env` / Vercel)*
4. Pilih file `.xlsx` dari folder `excel-input/` → sistem mengecek kolomnya dan menampilkan preview data siswa.
5. Isi **Judul Pengumuman**, **Kelas / Tingkat** (misal `Kelas XII`), **Mata Pelajaran**, **Semester**, dan **Batas KKM** (misal `80`), lalu klik **Simpan & Buat Card Ujian Baru**.
   - Untuk nilai susulan pada ujian yang sudah ada, klik **Update Excel** di daftar *Ujian Tersimpan* sebelah kanan lalu pilih file Excel terbaru.

> **Penting:** Penyimpanan permanen lewat `/admin` hanya aktif saat dijalankan di laptop (`npm run dev`). Jika membuka `/admin` lewat alamat `.vercel.app`, statusnya adalah *Mode Baca Saja*.

---

## 4. Uji Coba & Publish ke Website Resmi (`origin/main`)

1. Buka `http://localhost:5173` di browser → pilih card ujian yang baru dibuat → coba masukkan salah satu **NISN** untuk memastikan Nama, Kelas, Nilai Akhir, dan Status sudah tepat.
2. Jika sudah oke, kirim pesan ini di chat Antigravity:

   > *"Tolong cek `npm run typecheck` dan `npm run build`, lalu commit semua perubahan dengan pesan 'tambah data ujian baru' dan push ke `origin/main`."*

   *(Jika pertama kali push muncul jendela login GitHub di Windows, klik **Sign in with your browser**.)*

3. Dalam ~1 menit, Vercel otomatis memperbarui website **https://hasil-asas-pkwu.vercel.app/** dan siswa bisa langsung memilih card ujian masing-masing!

---

## 5. Cara Alternatif Jika Tidak Ingin Membuka `/admin`

Ayah juga bisa langsung kirim file Excel ke kotak chat Antigravity lewat tombol **`+`** lalu tulis:

> *"Tolong tambahkan data dari file Excel ini sebagai card ujian baru untuk Kelas XII PKWU dengan KKM 80, cek build-nya, lalu commit dan push ke `origin/main`."*
