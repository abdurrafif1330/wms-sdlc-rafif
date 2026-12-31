# Warehouse Management System (WMS) — ZestHUB

Repositori dokumentasi dan praktik Git/GitHub individu untuk tugas kelompok **SDLC (Software Development Life Cycle)** pada kegiatan **Praktik Kerja Lapangan (PKL) / Magang**.

## Deskripsi Proyek
**Warehouse Management System (WMS)** adalah sistem berbasis web yang dirancang untuk membantu perusahaan mengelola persediaan barang di gudang secara terstruktur dan terintegrasi. Fitur utamanya meliputi:
- Pencatatan barang masuk (*stock in*) dan barang keluar (*stock out*)
- Pemantauan jumlah persediaan secara terpusat
- Peringatan otomatis untuk barang menipis (*Low Stock Alert*) dan habis (*Out of Stock Alert*)
- Rekomendasi pengadaan ulang (*restock*) dan pelaporan (PDF & XLSX)

*(Catatan: Sistem pada v1.0 dirancang untuk satu gudang dan tidak melakukan pembelian otomatis/PO.)*

## Anggota Kelompok & Pembagian Tugas
- **Fifi Wardhani** — Planning & Requirement Analysis (BAB I & II)
- **Diajeng Putri Imaya** — System Design & Development (BAB III & IV)
- **Abdurrahman Rafif** — Testing, Deployment, Maintenance, & Model SDLC (BAB V & VI)

## Rancangan Teknologi (Stack)
- **Front-end:** HTML, CSS, JavaScript, Blade, Bootstrap
- **Back-end:** PHP, Laravel (pola MVC, arsitektur monolith)
- **Basis Data:** MySQL (InnoDB) dengan *database transaction* & `lockForUpdate`
- **Server:** Ubuntu, Nginx, PHP-FPM, HTTPS
- **Ekspor Laporan:** `laravel-dompdf` (PDF) & Laravel Excel (XLSX)
- **Version Control:** Git & GitHub

## Ringkasan Bagian Rafif (BAB V & VI)

### 1. Strategi & Metode Pengujian (Minggu 11–12)
Pengujian berjalan bertahap dari level komponen hingga validasi pengguna:
- **Unit Testing:** Logika terisolasi di `app/Services` (perhitungan stok BR-04, rumus restock BR-07, status Aman/Menipis/Habis).
- **Integration Testing:** Transaksi multi-baris atomik (BR-17), `DB::transaction` + `lockForUpdate` (NFR-06), Laravel Scheduler, dan `audit_logs`.
- **System & Regression Testing:** 28 skenario fungsional & *business rules* (`TC-01` s.d. `TC-28`).
- **Non-Functional Testing:** 10 skenario performa, keamanan, ketersediaan, *backup/recovery*, *usability*, kompatibilitas, dan auditabilitas (`TC-29` s.d. `TC-38`).
- **User Acceptance Testing (UAT):** Validasi alur kerja bersama SPV, STF, dan PGD di lingkungan Sandbox.

### 2. Deployment, Environment, & Release Management
Alur promosi kode dipisahkan dari *version control*:
- **GitHub (Private):** `feature/*` / `fix/*` → Pull Request → Review → Merge ke `main` (dilarang *direct push*).
- **Development:** Pengembangan lokal/Ubuntu (`php artisan serve`).
- **Staging:** Pengujian QA (`TC-01` s.d. `TC-38`) dengan data dummy.
- **Demo:** Review fitur bersama PM/PO/Manajemen.
- **Sandbox:** Validasi UAT bersama pengguna akhir.
- **Production:** Server Ubuntu *live* (Nginx + PHP-FPM, HTTPS, `APP_DEBUG=false`), dirilis di luar jam operasional (08.00–17.00).

### 3. Pre-Release Checklist
Sebelum rilis ke *production*, tim memverifikasi:
- 100% test case prioritas lulus & tidak ada bug **Kritis** terbuka.
- Seluruh Pull Request sudah di-review dan di-merge ke `main`.
- UAT selesai & backup database (`mysqldump`) sudah teruji pulih.
- Konfigurasi `.env` terisolasi, HTTPS aktif, Nginx + PHP-FPM & cron Scheduler berjalan.
- Rencana *rollback*, PIC rilis, dan persetujuan QA Lead / IT Head tersedia.

### 4. Maintenance & Respons Bug
- **Pemantauan Rutin:** Status layanan, error log, cron Scheduler, performa ($\le 3$ detik), serta rekonsiliasi stok vs riwayat (`BR-04`).
- **Target Pemulihan:** Backup harian ($RPO \le 24$ jam) dan uji pemulihan ($RTO \le 4$ jam).
- **Klasifikasi Bug (GitHub Issues):**
  - **Kritis** (stok salah/terpotong ganda, sistem down, kebocoran akses) → Tindakan segera / *rollback*.
  - **Sedang** (ekspor PDF/XLSX gagal, filter meleset) → Maksimal 3 hari kerja.
  - **Rendah** (tata letak/teks minor) → Iterasi berikutnya.

### 5. Pemilihan Model SDLC
Proyek WMS v1.0 menggunakan **Waterfall Incremental** (jadwal 13 minggu):
- Fase utama berjalan berurutan karena ruang lingkup (*in/out scope*) tegas dan dokumentasi tiap tahap dibutuhkan untuk PKL.
- Fase *Development* (Minggu 7–10) dibangun bertahap per modul agar progres bisa diverifikasi lebih awal.
- Untuk pengembangan jangka panjang di luar cakupan v1.0 (multi-gudang, ERP, barcode/RFID), pendekatan **Agile (Scrum)** dapat dipertimbangkan.

## Bukti Praktik Git & GitHub Individu
Seluruh 9 target praktik dasar telah diselesaikan pada repository ini:
1. Pembuatan akun GitHub (`abdurrafif1330`) dan repository (`wms-sdlc-rafif`)
2. `git clone` ke komputer lokal
3. Pembuatan & pengeditan file (`README.md`, `catatan.txt`)
4. `git add`, `git commit`, dan `git push origin main`
5. Pembuatan branch & penggabungan (`git checkout -b feature/latihan-branch` → `git merge`)
6. Sinkronisasi perubahan dari remote (`git pull origin main`)
