# Penerapan Metode Hybrid SAW dan TOPSIS Dalam Menentukan Prioritas Pemerataan Fasilitas Kesehatan Pada Kecamatan Kota Makassar

## Deskripsi
Berisi dan memuat kode eksperimen serta aplikasi web Sistem Pendukung Keputusan (SPK) untuk menentukan prioritas fasilitas kesehatan di kecamatan-kecamatan Kota Makassar menggunakan pendekatan *hybrid* metode **Simple Additive Weighting (SAW)** dan **Technique for Order of Preference by Similarity to Ideal Solution (TOPSIS)**. Sistem ini mengolah data kependudukan dan fasilitas kesehatan per kecamatan serta bobot kriteria penilaian untuk menyusun peringkat prioritas secara objektif dan mendukung pengujian pengguna.

- **Tautan Pengujian Sistem:** https://lydiasasmita.github.io/Sistem_Pemerataan_Fasilitas_Kesehatan_Kota-Makassar/

## Dataset
Dataset yang digunakan bersumber dari publikasi resmi **Badan Pusat Statistik Kota Makassar** mengenai data kependudukan dan fasilitas kesehatan per kecamatan di Kota Makassar, yang kemudian distrukturkan menjadi kriteria penilaian untuk perhitungan *hybrid* SAW-TOPSIS:
- **Nama Data:** Data kependudukan dan fasilitas kesehatan Kota Makassar
- **Sumber Data:** Badan Pusat Statistik Kota Makassar
- **Tautan Sumber:** https://makassarkota.bps.go.id/id/publication/2026/09/28/b02e201b4da767e4fb5a5576/kecamatan-makassar-dalam-angka-2026.html
- **Cakupan Wilayah:** Kecamatan-kecamatan di Kota Makassar, Sulawesi Selatan
- **Isi Dataset BPS:**
  1. Jumlah kelurahan sarana kesehatan
  2. Jumlah tenaga kesehatan tiap kecamatan
  3. Kepadatan penduduk Makassar
- **Kriteria Terstruktur untuk Perhitungan:**
  1. Kepadatan penduduk
  2. Tenaga medis
  3. Kelurahan yang memiliki rumah sakit
  4. Kelurahan yang memiliki rumah sakit bersalin
  5. Kelurahan yang memiliki poliklinik
  6. Kelurahan yang memiliki Puskesmas
  7. Kelurahan yang memiliki Pustu
  8. Kelurahan yang memiliki apotek

## Panduan Menjalankan
1. Siapkan Dataset<br>
   Unduh atau siapkan data kependudukan dan fasilitas kesehatan Kota Makassar dari publikasi BPS di atas, lalu susun ke dalam dataset terstruktur sesuai 8 kriteria di atas (misalnya CSV/JSON atau modul data aplikasi) di dalam direktori proyek.

2. Install Library<br>
   Jika menjalankan skrip atau eksperimen menggunakan Python, pastikan pustaka yang diperlukan sudah terpasang:
   ```bash
   pip install numpy pandas
