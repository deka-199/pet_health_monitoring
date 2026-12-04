# Pet Health Monitoring (versi privat/lokal)

Website pemantauan kesehatan hewan peliharaan berbasis PHP + MySQL (XAMPP, VS Code).
**Khusus privat/lokal, jangan di-deploy:** password disimpan sebagai teks biasa agar admin bisa melihatnya di database.

## Cara menjalankan
1. Salin folder ini ke `C:\xampp\htdocs\pet_health_monitoring`.
2. Start **Apache** dan **MySQL** di XAMPP.
3. phpMyAdmin > **Import** > pilih `database/pet_health_monitoring_db.sql` > Go.
   File ini **menghapus dan membuat ulang** database `pet_health_monitoring_db` (backup dulu bila perlu).
4. Cek `config/database.php` (default XAMPP: user `root`, password kosong).
5. Buka `http://localhost/pet_health_monitoring/`.

## Akun demo (email / password)
| Peran | Email | Password |
|---|---|---|
| Admin | admin@petmonitor.test | f8as3q |
| Pemilik | owner@petmonitor.test | km27df |
| Pemilik | bima@petmonitor.test | 9gqxmb |
| Pemilik | citra@petmonitor.test | 3wanrq |
| Pemilik | dekabagas199@gmail.com | scnrm5 |
| Dokter | dokter@petmonitor.test | hu7k5z |
| Dokter | rio@petmonitor.test | w6s7qs |
| Dokter | sari@petmonitor.test | qu2dvx |

Password bisa dilihat kapan saja di phpMyAdmin (tabel `users` dan `veterinarian_accounts`, kolom `password`) dan di halaman admin (Data Pengguna / Data Dokter).

## Alur sistem
1. Pemilik datang ke petshop/klinik terakreditasi; dokter memeriksa hewan dan mencatat **pemeriksaan langsung** (menu Pemeriksaan). Ini = registrasi offline yang menghubungkan pemilik, hewan, dan dokter.
2. Di akun pemilik (menu **Pemantauan**), pemilik menekan **Ajukan pemantauan** pada pemeriksaan tersebut. Sebelum ada pemeriksaan dari dokter, pengajuan tidak bisa dibuat.
3. Dokter menerima **notifikasi** (badge menu Pengajuan + peringatan di dashboard), lalu **ACC** atau menolak (alasan wajib). Hanya dokter yang bisa memberi akses.
4. Setelah di-ACC, tombol **Mulai Pemantauan** muncul di UI pemilik. Tanpa ACC, tombol tidak ada.
5. Pemilik memulai pemantauan **7 hari**: tiap hari menjawab 5 pertanyaan skala 1-5 (nafsu makan, aktivitas, minum, pernapasan, kondisi fisik) + keterangan ciri-ciri hewan (opsional). Jadwal obat dari dokter berlangsung di luar aplikasi.
6. Dokter melihat penilaian per hari dan nilai akhir (menu Catatan harian / Sesi pemantauan).
7. Di akhir 7 hari muncul **persentase gangguan** (0% normal, 100% sangat terganggu). Jika di atas 25% (atau ada tanda bahaya), pemilik mendapat pemberitahuan untuk memeriksakan hewannya kembali ke petshop.

Status pengajuan: `pending` (menunggu) > `approved` (di-ACC) > `started` (pemantauan berjalan); atau `rejected` / `cancelled`.

## Data demo untuk mencoba alur
- Milo (owner@petmonitor.test): pengajuan **menunggu** ACC; login `dokter@petmonitor.test` untuk menyetujui.
- Bolu (bima@petmonitor.test): sudah di-ACC, tombol **Mulai Pemantauan** tersedia.
- Kiwi (citra@petmonitor.test): belum diajukan, tombol **Ajukan pemantauan** tersedia.
- Molly (dekabagas199@gmail.com): pemantauan 7 hari selesai dengan persentase tinggi, memunculkan pemberitahuan periksa ulang.

## Struktur singkat
- `auth/` login, register, logout
- `owner/`, `veterinarian/`, `admin/` halaman per peran (dokter: `requests.php` untuk ACC)
- `includes/functions.php` fungsi bersama (ringkasan persentase, notifikasi, dll.)
- `database/pet_health_monitoring_db.sql` skema + data demo (tabel baru `monitoring_requests`)
