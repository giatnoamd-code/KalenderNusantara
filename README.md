# Kalender Nusantara — Data Hari Libur

File `libur.json` berisi data hari libur nasional dan cuti bersama Indonesia
sesuai SKB 3 Menteri, dipakai aplikasi Kalender Nusantara untuk update
otomatis (cek maksimal sebulan sekali, ±beberapa KB).

- `versi`: nomor versi data, naik setiap ada perubahan.
- `diperbarui`: tanggal data terakhir diperbarui (YYYY-MM-DD).
- `sumber`: dasar penetapan data.
- `tahun`: daftar per tahun; tiap entri punya `tanggal` (YYYY-MM-DD),
  `nama`, dan `jenis` (`libur` = libur nasional, `cuti` = cuti bersama).

Saat ini berisi data resmi 2026 (17 libur nasional + 8 cuti bersama) dan
2027 (18 libur nasional + 8 cuti bersama). Tahun berikutnya ditambahkan
setelah SKB resmi terbit, biasanya sekitar September.
