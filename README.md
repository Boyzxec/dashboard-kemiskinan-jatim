# Dashboard Kemiskinan Jawa Timur 2025

Dashboard interaktif untuk membandingkan kemiskinan di 38 kabupaten/kota Jawa Timur, Maret 2025.

**Lihat dashboard:** https://Boyzxec.github.io/dashboard-kemiskinan-jatim/

## Pertanyaan

- Daerah mana yang persentase penduduk miskinnya paling tinggi dan paling rendah?
- Apakah daerah dengan persentase tertinggi juga punya penduduk miskin terbanyak?
- Apakah daerah dengan garis kemiskinan lebih tinggi juga lebih miskin?

## Temuan utama

1. Persentase tertinggi ada di Kab. Sampang (20,61%), Kab. Bangkalan (18,25%), dan Kab. Sumenep (17,02%), ketiganya di Pulau Madura. Empat kabupaten di Madura menampung 18,3% penduduk miskin Jawa Timur.
2. Penduduk miskin terbanyak ada di Kab. Malang (235.630 orang), padahal persentasenya 8,78%, di bawah angka provinsi (9,50%).
3. Ada 17 daerah di atas angka provinsi, dan semuanya kabupaten. Rata-rata sederhana kabupaten 10,92%, sedangkan kota 4,86%.
4. Korelasi garis kemiskinan dengan persentase penduduk miskin adalah -0,46 untuk semua daerah, tetapi hanya 0,14 di antara kabupaten. Pola keseluruhan terutama mencerminkan perbedaan kota dan kabupaten.

## Data

Isi `kemiskinan_jatim_2025.csv`:

| Kolom | Arti |
|---|---|
| `wilayah` | Nama kabupaten/kota, ditambah satu baris provinsi |
| `jenis` | Kabupaten, Kota, atau Provinsi |
| `jumlah_miskin_ribu` | Jumlah penduduk miskin (ribu orang) |
| `persen_miskin` | Persentase penduduk miskin |
| `garis_kemiskinan` | Rupiah per orang per bulan |

**Sumber:** BPS, "Jumlah dan Persentase Penduduk Miskin, dan Garis Kemiskinan Menurut Kabupaten/Kota di Jawa Timur", 2025, [halaman tabel BPS Kota Malang](https://malangkota.bps.go.id/en/statistics-table/2/NjgjMg==/jumlah-dan-persentase-penduduk-miskin-dan-garis-kemiskinan-menurut-kabupaten-kota-di-jawa-timur.html), diakses 27 Desember 2026.

Pengolahan: nama daerah diterjemahkan ke bahasa Indonesia dan kolom dirapikan. Angkanya tidak diubah. Data yang sama juga ditulis di dalam `index.html`. Kalau CSV diubah, ubah juga bagian `DATA` di file itu.

## Batasan

- Rata-rata kabupaten dan kota tidak ditimbang jumlah penduduk.
- Data hanya satu periode, sehingga tidak menunjukkan tren.
- Korelasi tidak menunjukkan sebab-akibat.

## Teknologi

HTML, CSS, JavaScript, dan D3.js. Dibuat dengan bantuan Claude.
