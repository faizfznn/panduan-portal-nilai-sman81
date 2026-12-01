# Panduan Portal Pengumuman Nilai Sekolah (SMAN 81 Jakarta)

Panduan langkah demi langkah untuk memakai ulang dan mengelola website pengumuman nilai perorangan berbasis **NISN** (seperti https://hasil-asas-pkwu.vercel.app/) langsung dari laptop pribadi, mulai dari kondisi laptop masih kosong sampai website siap dibagikan ke siswa.

- **Repository Kode Utama (untuk di-*clone*):** https://github.com/faizfznn/hasil-asas-pkwu
- **Contoh Website Jadi:** https://hasil-asas-pkwu.vercel.app/

---

## 1. Persiapan di Laptop (Cukup Dilakukan 1 Kali Saja)

Sebelum mengambil kode proyek, instal 3 aplikasi gratis berikut di Windows dan siapkan 2 akun web:

1. **Node.js (pilih versi LTS)**  
   Unduh di https://nodejs.org → pilih tombol **LTS** → instal dengan klik **Next** terus sampai selesai.
2. **Git for Windows**  
   Unduh di https://git-scm.com/download/win → pilih **64-bit Git for Windows Setup** → instal dengan klik **Next** terus sampai selesai.
3. **Google Antigravity (IDE + Asisten AI)**  
   Unduh di https://antigravity.google → instal aplikasi desktop untuk Windows → buka dan login menggunakan akun Google (Gmail).
4. **Akun GitHub**  
   Daftar gratis di https://github.com/signup (ingat username dan email yang dipakai).
5. **Akun Vercel**  
   Daftar gratis di https://vercel.com/signup → pilih **Continue with GitHub** agar akun Vercel langsung tersambung ke GitHub.

> **Penting:** Setelah menginstal Node.js dan Git, tutup lalu buka ulang **Antigravity** agar terminal di dalamnya mengenali perintah `node`, `npm`, dan `git`.

---

## 2. Minta Akses & Ambil Kode dari Repository Faiz (*Clone*)

Karena repository kode `hasil-asas-pkwu` bersifat **Private** (untuk menjaga kerahasiaan data nilai siswa), lakukan langkah akses berikut sebelum menjalankan `git clone`:

1. **Kirim username GitHub Ayah ke Faiz** lewat WhatsApp agar Faiz bisa mengundang Ayah sebagai *Collaborator*.
2. Setelah Faiz mengirim undangan, buka email atau https://github.com/notifications lalu klik **Accept invitation**.
3. Setelah undangan diterima, buka aplikasi **Antigravity**.
4. Buka terminal di Antigravity (menu **Terminal → New Terminal**).
5. Jalankan perintah berikut (ganti `portal-nilai-kelas-12` sesuai nama folder yang diinginkan):

```bash
git clone https://github.com/faizfznn/hasil-asas-pkwu.git portal-nilai-kelas-12
cd portal-nilai-kelas-12
npm install
```

> Jika Windows memunculkan jendela login GitHub saat `git clone`, klik **Sign in with your browser** dan masuk menggunakan akun GitHub Ayah yang sudah diundang. Jika muncul pesan `Repository not found`, pastikan undangan *Collaborator* di Langkah 2 sudah diklik **Accept invitation**.

6. Buka folder proyek tersebut di Antigravity melalui menu **File → Open Folder**.

---

## 3. Memasukkan File Excel Baru & Mengubah Info Kelas / KKM

### Syarat Format Excel
Pastikan file `.xlsx` hasil ujian memiliki struktur berikut:
- Sheet bernama `Hasil` (atau diletakkan di sheet pertama).
- **Baris 1:** Judul ujian.
- **Baris 2:** Keterangan tanggal/waktu unduh data.
- **Baris 3 (nama kolom):** Harus ada kolom `NISN`, `Nama`, `Kelas`, `Status`, dan `Nilai`.
- **Baris 4 ke bawah:** Data masing-masing siswa (`Status` berisi `Selesai` atau `Belum`).

### Cara Termudah: Minta Bantuan AI Antigravity
1. Salin file Excel baru (misal `Hasil-ASAS-PKWU-12.xlsx`) ke dalam folder `portal-nilai-kelas-12`.
2. Buka panel chat di Antigravity, lalu kirim instruksi seperti ini:

> *"Tolong update data nilai di proyek ini pakai file `Hasil-ASAS-PKWU-12.xlsx`. Ubah semua keterangan Kelas XI menjadi Kelas XII, pastikan KKM 80, jalankan sync data, lalu cek apakah `npm run typecheck` dan `npm run build` aman."*

### Cara Manual Lewat Terminal
- Sinkronkan data Excel ke server:
  ```bash
  npm run sync-data -- Hasil-ASAS-PKWU-12.xlsx
  ```
- Jika KKM berubah (misal dari `80` ke `75`), ubah di `shared/schemas.ts` (`KKM_STANDAR`) dan `scripts/sync-excel.mjs` (`const KKM`), lalu jalankan ulang `npm run sync-data -- Hasil-ASAS-PKWU-12.xlsx`.
- Jika judul kelas berubah (`Kelas XI` → `Kelas XII`), ubah teksnya di `index.html`, `src/App.tsx`, dan `src/components/ResultCard.tsx`.

---

## 4. Uji Coba di Laptop Sebelum Dibagikan ke Siswa

Jalankan perintah ini di terminal Antigravity:

```bash
npm run dev
```

Klik atau buka link `http://localhost:5173` di browser. Coba masukkan beberapa **NISN** dari file Excel untuk memastikan:
- Nama, Kelas, dan Nilai Akhir sesuai dengan Excel.
- Status **Di Atas KKM** atau **Di Bawah KKM** sudah tepat.
- Siswa yang berstatus `Belum` menampilkan keterangan **Belum Mengikuti Asesmen** (tidak membocorkan nilai kosong).

---

## 5. Publish ke GitHub Pribadi & Vercel (Agar Siswa Bisa Akses Online)

1. **Buat Repository Baru di Akun GitHub Pribadi:**
   - Login ke https://github.com → klik **+** (kanan atas) → **New repository**.
   - Isi nama repository (contoh: `hasil-asas-pkwu-12`), lalu klik **Create repository**.
   - Salin URL repository baru tersebut (contoh: `https://github.com/username-ayah/hasil-asas-pkwu-12.git`).

2. **Arahkan Remote ke GitHub Pribadi & Upload (*Push*):**
   Jalankan di terminal Antigravity (ganti URL dengan URL repo GitHub yang baru dibuat):

   ```bash
   git remote set-url origin https://github.com/username-ayah/hasil-asas-pkwu-12.git
   git add .
   git commit -m "update portal nilai kelas 12"
   git push -u origin main
   ```

   *(Jika muncul jendela login GitHub, pilih **Sign in with your browser** dan izinkan akses.)*

3. **Publish Gratis di Vercel:**
   - Buka https://vercel.com/new (login memakai akun GitHub Anda).
   - Pilih repository `hasil-asas-pkwu-12` → klik **Import** → klik **Deploy**.
   - Tunggu sekitar 1 menit hingga selesai.
   - Salin link hasil deploy (contoh: `https://hasil-asas-pkwu-12.vercel.app`) untuk dibagikan ke siswa.

---

## 6. Contoh Perintah Chat Siap Pakai di Antigravity

Saat mengedit sendiri di kemudian hari, cukup kirim kalimat seperti ini ke chat Antigravity:

- **Update nilai susulan (Excel terbaru):**
  > *"Ini ada file Excel terbaru `Hasil-ASAS-Susulan.xlsx`, tolong sync ulang datanya lalu commit dan push ke GitHub supaya Vercel otomatis update."*
- **Buat untuk ulangan / mata pelajaran lain:**
  > *"Ubah judul ujian jadi Penilaian Harian 1 PKWU Kelas XII dengan KKM 78, pakai file Excel `PH1-PKWU-12.xlsx`, lalu cek build-nya."*
- **Cek jika ada error saat deploy:**
  > *"Saya habis push ke GitHub tapi Vercel error dengan pesan [tempel pesan error], tolong perbaiki lalu push lagi."*
