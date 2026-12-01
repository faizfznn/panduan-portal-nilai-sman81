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
3. **Google Antigravity (Aplikasi Chat AI — Tidak Perlu Pakai IDE)**  
   Unduh di https://antigravity.google → pilih unduh **Antigravity** versi Windows (tampilan aplikasi chat seperti ChatGPT/Gemini yang bisa langsung mengedit file dan menjalankan perintah). Instal lalu buka dan login menggunakan akun Google (Gmail).  
   *(Catatan: Tidak perlu klik tombol `Open IDE` di pojok kanan atas—cukup pakai tampilan chat utamanya saja.)*
4. **Akun GitHub**  
   Daftar gratis di https://github.com/signup (ingat username dan email yang dipakai).
5. **Akun Vercel**  
   Daftar gratis di https://vercel.com/signup → pilih **Continue with GitHub** agar akun Vercel langsung tersambung ke GitHub.

> **Penting:** Setelah menginstal Node.js dan Git, tutup lalu buka ulang aplikasi **Antigravity** agar mengenali perintah `node`, `npm`, dan `git`.

---

## 2. Minta Akses & Ambil Kode dari Repository Faiz (*Clone*)

Karena repository kode `hasil-asas-pkwu` bersifat **Private** (untuk menjaga kerahasiaan data nilai siswa), lakukan langkah akses berikut sebelum `git clone`:

1. **Kirim username GitHub Ayah ke Faiz** lewat WhatsApp agar Faiz bisa mengundang Ayah sebagai *Collaborator*.
2. Setelah Faiz mengirim undangan, buka email atau https://github.com/notifications lalu klik **Accept invitation**.
3. Setelah undangan diterima, buka aplikasi **Antigravity**.
4. Di tampilan chat Antigravity, klik **+ New Conversation**, lalu ketik perintah ini langsung di kotak chat (**tidak perlu buka IDE**):

   > *"Tolong buatkan folder `portal-nilai-kelas-12` di `Documents`, lalu clone repository `https://github.com/faizfznn/hasil-asas-pkwu.git` ke dalamnya dan jalankan `npm install`."*

   *(Jika Windows memunculkan jendela login GitHub saat proses clone, klik **Sign in with your browser** dan masuk menggunakan akun GitHub Ayah yang sudah diundang.)*

5. Setelah selesai, tambahkan folder `portal-nilai-kelas-12` ke daftar **Projects** di sidebar kiri Antigravity (lewat menu **Workspace** di kiri atas atau ikon folder di sebelah tulisan **Projects**), lalu mulai percakapan baru di project tersebut.

*(Alternatif manual tanpa chat: klik menu titik tiga / panel kanan atas → **Terminal**, lalu jalankan `git clone https://github.com/faizfznn/hasil-asas-pkwu.git portal-nilai-kelas-12`, `cd portal-nilai-kelas-12`, dan `npm install`.)*

> Jika muncul pesan `Repository not found`, pastikan undangan *Collaborator* di Langkah 2 sudah diklik **Accept invitation**.

---

## 3. Memasukkan File Excel Baru & Mengubah Info Kelas / KKM

### Syarat Format Excel
Pastikan file `.xlsx` hasil ujian memiliki struktur berikut:
- Sheet bernama `Hasil` (atau diletakkan di sheet pertama).
- **Baris 1:** Judul ujian.
- **Baris 2:** Keterangan tanggal/waktu unduh data.
- **Baris 3 (nama kolom):** Harus ada kolom `NISN`, `Nama`, `Kelas`, `Status`, dan `Nilai`.
- **Baris 4 ke bawah:** Data masing-masing siswa (`Status` berisi `Selesai` atau `Belum`).

### Cara Paling Mudah: Lewat Chat Antigravity
1. Salin file Excel baru (misal `Hasil-ASAS-PKWU-12.xlsx`) ke dalam folder `portal-nilai-kelas-12` (atau klik tombol **`+`** di kotak chat Antigravity untuk melampirkan filenya).
2. Kirim pesan seperti ini di chat Antigravity:

   > *"Tolong update data nilai di proyek ini pakai file `Hasil-ASAS-PKWU-12.xlsx`. Ubah semua keterangan Kelas XI menjadi Kelas XII, pastikan KKM 80, jalankan sync data, lalu cek apakah `npm run typecheck` dan `npm run build` aman."*

### Cara Manual (Jika Diperlukan)
- Buka **Terminal** di pojok kanan atas Antigravity, lalu jalankan:
  ```bash
  npm run sync-data -- Hasil-ASAS-PKWU-12.xlsx
  ```
- Jika KKM berubah (misal dari `80` ke `75`), ubah di `shared/schemas.ts` (`KKM_STANDAR`) dan `scripts/sync-excel.mjs` (`const KKM`), lalu jalankan ulang `npm run sync-data -- Hasil-ASAS-PKWU-12.xlsx`.
- Jika judul kelas berubah (`Kelas XI` → `Kelas XII`), ubah teksnya di `index.html`, `src/App.tsx`, dan `src/components/ResultCard.tsx`.

---

## 4. Uji Coba di Laptop Sebelum Dibagikan ke Siswa

Cukup minta langsung di chat Antigravity:

> *"Tolong jalankan `npm run dev` supaya ayah bisa cek hasilnya di browser."*

Atau jalankan `npm run dev` lewat menu **Terminal** di kanan atas, lalu buka alamat yang muncul (biasanya `http://localhost:5173`) di browser. Coba masukkan beberapa **NISN** dari file Excel untuk memastikan:
- Nama, Kelas, dan Nilai Akhir sesuai dengan Excel.
- Status **Di Atas KKM** atau **Di Bawah KKM** sudah tepat.
- Siswa yang berstatus `Belum` menampilkan keterangan **Belum Mengikuti Asesmen**.

---

## 5. Publish ke GitHub Pribadi & Vercel (Agar Siswa Bisa Akses Online)

1. **Buat Repository Baru di Akun GitHub Pribadi:**
   - Login ke https://github.com → klik **+** (kanan atas) → **New repository**.
   - Isi nama repository (contoh: `hasil-asas-pkwu-12`), pilih **Private**, lalu klik **Create repository**.
   - Salin URL repository baru tersebut (contoh: `https://github.com/username-ayah/hasil-asas-pkwu-12.git`).

2. **Arahkan ke GitHub Pribadi & Upload (*Push*) Lewat Chat Antigravity:**
   Kirim pesan ini di chat Antigravity (ganti URL dengan URL repo GitHub yang baru dibuat):

   > *"Tolong ubah remote origin proyek ini ke `https://github.com/username-ayah/hasil-asas-pkwu-12.git`, lalu commit semua perubahan dan push ke branch `main`."*

   *(Jika muncul jendela login GitHub di Windows, pilih **Sign in with your browser** dan izinkan akses.)*

3. **Publish Gratis di Vercel:**
   - Buka https://vercel.com/new (login memakai akun GitHub Anda).
   - Pilih repository `hasil-asas-pkwu-12` → klik **Import** → klik **Deploy**.
   - Tunggu sekitar 1 menit hingga selesai.
   - Salin link hasil deploy (contoh: `https://hasil-asas-pkwu-12.vercel.app`) untuk dibagikan ke siswa.

---

## 6. Contoh Perintah Chat Siap Pakai di Antigravity

Saat mengedit sendiri di kemudian hari, cukup kirim kalimat seperti ini di chat Antigravity:

- **Update nilai susulan (Excel terbaru):**
  > *"Ini ada file Excel terbaru `Hasil-ASAS-Susulan.xlsx`, tolong sync ulang datanya lalu commit dan push ke GitHub supaya Vercel otomatis update."*
- **Buat untuk ulangan / mata pelajaran lain:**
  > *"Ubah judul ujian jadi Penilaian Harian 1 PKWU Kelas XII dengan KKM 78, pakai file Excel `PH1-PKWU-12.xlsx`, lalu cek build-nya."*
- **Cek jika ada error saat deploy:**
  > *"Saya habis push ke GitHub tapi Vercel error dengan pesan [tempel pesan error], tolong perbaiki lalu push lagi."*
