# Daftar uji manual (status: belum diuji)

Impor database terbaru lebih dulu. Password akun ada di README.md.

## Login / password
1. Login tiap akun demo dengan password dari README (harus berhasil); password lama `password` harus gagal.
2. Register akun pemilik baru; cek di phpMyAdmin kolom `password` berisi teks yang diketik.
3. Admin > Data Pengguna dan Data Dokter menampilkan password; ubah password dokter lalu login dengan yang baru.
4. Pemilik > Profil: ganti password dengan password lama yang benar.

## Alur pengajuan dan ACC
5. owner@ (Milo): menu Pemantauan menampilkan "Menunggu persetujuan dokter" dan tombol Batalkan; tombol Mulai Pemantauan tidak ada.
6. dokter@: badge Pengajuan = 1, dashboard menampilkan peringatan; buka Pengajuan, ACC dengan instruksi.
7. owner@: banner "disetujui" di dashboard dan tombol Mulai Pemantauan di menu Pemantauan.
8. Tolak pengajuan tanpa alasan harus gagal; tolak dengan alasan: pemilik melihat alasan dan bisa Ajukan ulang.
9. bima@ (Bolu): tombol Mulai Pemantauan > sesi 7 hari dibuat (tanggal mulai hari ini, selesai +6), diarahkan ke form hari pertama.
10. Tekan Mulai dua kali / refresh: tidak membuat sesi ganda.
11. citra@ (Kiwi): Ajukan pemantauan > dokter sari@ menerima pengajuan.
12. Akun pemilik tanpa pemeriksaan dokter: halaman Pemantauan menjelaskan harus periksa offline dulu.

## Pemantauan harian
13. Isi 5 skala wajib (1-5) + keterangan opsional + foto opsional; simpan; edit di hari yang sama.
14. Hari lain tidak bisa diisi; sesi di luar periode ditolak.
15. Dokter: Catatan harian > Ringkasan sesi menampilkan tabel 7 hari, grafik, persentase.

## Hasil akhir
16. dekabagas199@ (Molly): dashboard menampilkan pemberitahuan periksa ulang ke petshop (persentase > 25%).
17. Detail sesi pemilik menampilkan persentase akhir dan saran sesuai tingkat.
18. Admin > Data Pemantauan: daftar pengajuan, daftar sesi, detail nilai per hari; dashboard admin menampilkan jumlah pengajuan.

## Lainnya
19. Dokter > Pemeriksaan: simpan pemeriksaan baru; kolom Pemantauan menampilkan status pengajuan.
20. Dokter > Pasien: status pengajuan/sesi benar per hewan.
21. Fitur lama (pesan owner ke dokter, evaluasi dokter, laporan mingguan, fasilitas, profil hewan) tetap berfungsi.
