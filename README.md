# Panduan Portal Pengumuman Nilai Sekolah (SMAN 81 Jakarta)

Panduan langkah demi langkah untuk mengelola dan memperbarui website pengumuman nilai perorangan berbasis **NISN** (https://hasil-asas-pkwu.vercel.app/) langsung dari laptop pribadi menggunakan **Antigravity Chat** (tanpa perlu membuka IDE).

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
   *(Tidak perlu membuat akun Vercel, karena deploy website sudah otomatis terhubung ke akun GitHub dan Vercel milik Faiz.)*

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

*(Alternatif manual: klik menu kanan atas → **Terminal**, lalu jalankan `git clone https://github.com/faizfznn/hasil-asas-pkwu.git portal-nilai`, `cd portal-nilai`, dan `npm install`.)*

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
1. Salin file Excel baru (misal `Hasil-ASAS-PKWU-12.xlsx`) ke dalam folder `portal-nilai` (atau klik tombol **`+`** di kotak chat Antigravity untuk melampirkan filenya).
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

## 4. Uji Coba di Laptop Sebelum Tayang

Minta langsung di chat Antigravity:

> *"Tolong jalankan `npm run dev` supaya ayah bisa cek hasilnya di browser."*

Buka alamat yang muncul (biasanya `http://localhost:5173`) di browser. Coba masukkan beberapa **NISN** dari file Excel untuk memastikan:
- Nama, Kelas, dan Nilai Akhir sesuai dengan Excel.
- Status **Di Atas KKM** atau **Di Bawah KKM** sudah tepat.
- Siswa berstatus `Belum` menampilkan **Belum Mengikuti Asesmen**.

---

## 5. Simpan & Update Langsung ke GitHub + Vercel Faiz

Setiap kali perubahan sudah siap ditayangkan, cukup kirim pesan ini di chat Antigravity:

> *"Tolong commit semua perubahan di proyek ini dengan pesan 'update data nilai' lalu push ke `origin/main`."*

*(Jika pertama kali push muncul jendela login GitHub di Windows, klik **Sign in with your browser**.)*

Begitu berhasil di-push ke repository GitHub Faiz, **Vercel milik Faiz akan otomatis membangun ulang dan memperbarui website `https://hasil-asas-pkwu.vercel.app/` dalam ~1 menit**.

> **Catatan untuk Kelas XII / Ulangan Lain dengan Link Terpisah:**  
> Jika besok ingin link website **terpisah** (supaya link Kelas XI tidak tertimpa), cukup beri tahu Faiz agar dibuatkan repository baru di GitHub & Vercel Faiz lalu Ayah di-invite sebagai Collaborator seperti Tahap 2.

---

## 6. Contoh Perintah Chat Siap Pakai di Antigravity

- **Update nilai susulan (Excel terbaru):**
  > *"Ini ada file Excel terbaru `Hasil-ASAS-Susulan.xlsx`, tolong sync ulang datanya, cek build, lalu commit dan push ke `origin/main`."*
- **Ubah judul ujian atau KKM:**
  > *"Ubah judul ujian jadi ASAS Ganjil PKWU Kelas XII dengan KKM 78, pakai file `Hasil-ASAS-PKWU-12.xlsx`, cek build-nya, lalu push ke `origin/main`."*
