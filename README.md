# SIANTER

**Sistem Antrean Servis Komputer dengan Riwayat Perbaikan dan Fitur Undo**
Tugas Akhir Praktikum Pemrograman Dasar 2026, Teknik Komputer Universitas Diponegoro.

Aisar Aulady Albilad (21120126120037)

## Deskripsi

SIANTER membantu tempat servis komputer mengatur antrean pelanggan. Admin mendaftarkan pelanggan beserta perangkat dan keluhannya, teknisi memanggil antrean secara berurutan, lalu servis yang selesai masuk ke riwayat lengkap dengan biayanya. Kesalahan bisa dibatalkan dengan tombol Undo, dan data tetap tersimpan walaupun aplikasi ditutup.

## Fitur

- Pendaftaran servis Hardware (biaya jasa + sparepart) dan Software (biaya jasa, opsi instal ulang +Rp 50.000)
- Antrean FIFO: yang daftar duluan dipanggil duluan
- Satu slot "Sedang Diproses" (satu teknisi), tombol Panggil dan Selesai
- Hapus servis yang dipilih dari antrean (pelanggan batal), dengan konfirmasi
- Undo untuk aksi Panggil dan Selesai (riwayat → sedang diproses → antrean)
- Peringatan pop-up untuk setiap input atau aksi yang tidak valid
- Riwayat servis yang sudah selesai beserta total biayanya
- Validasi input: No HP hanya angka (10–13 digit), biaya otomatis diformat ribuan (100.000)
- Data tersimpan otomatis ke file CSV setiap ada perubahan
- Mode Gelap

## Penerapan Modul

| Modul | Penerapan |
|---|---|
| 1. Variabel, Tipe Data, Array | data pelanggan dan biaya, array pada queue dan stack |
| 2. Pengkondisian | validasi input, status servis, perhitungan biaya |
| 3. Perulangan | menampilkan antrean, membaca dan menulis file |
| 4. Function & Method | method pada tiap class |
| 5. OOP I | class `Pelanggan`, `Servis` |
| 6. OOP II | abstract class `Servis`, turunan `ServisHardware` dan `ServisSoftware` |
| 7. Stack & Queue | `Antrean` (queue), `RiwayatAksi` (stack untuk undo) |
| 8. GUI | antarmuka JavaFX (`MainApp`) |

## Penyimpanan Data

Data disimpan di folder `data/` (dibuat otomatis saat pertama dijalankan):

- `data/antrean.csv`: antrean dan servis yang sedang diproses
- `data/riwayat.csv`: servis yang sudah selesai

Format tiap baris dipisah titik koma: `id;jenis;nama;noHp;perangkat;keluhan;biayaJasa;tambahan;status`
