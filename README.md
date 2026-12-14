# Qibla Diagram Studio

Generator instrumen falak parametrik, berbasis penelitian Muhammad Thoyfur, SH. (2021) dan Qibla Diagram V.3. Versi ini adalah paket situs statis dari Qibla Diagram Studio HTML, dengan kode dipisahkan untuk memudahkan pemeliharaan. Tidak memerlukan npm, server aplikasi, database, API key, atau CDN.

## Struktur

```text
index.html     Antarmuka, input, dan pratinjau
style.css      Tampilan responsif
astronomy.js   Koordinat, azimut, model Matahari, data rashdul harian
vector.js      Geometri mm, kalender, dial, alas azimut, alidade, lembar cetak
app.js         Interaksi, audit harian, GPS, SVG/CSV/JSON/ZIP
.nojekyll      Penanda agar Pages menyajikan file statis tanpa Jekyll
README.md      Panduan ini
```

Jaga nama file dan urutan script pada `index.html`; ketiga script berbagi fungsi dan konstanta. Semua rujukan aset menggunakan path relatif agar berfungsi di root maupun subfolder. Buka `index.html` untuk penggunaan lokal; atau jalankan `python -m http.server 8000` dari folder ini dan buka `http://localhost:8000/`. GPS memerlukan izin browser dan konteks yang didukung (HTTPS/localhost); masukan manual selalu tersedia.

## Publikasi GitHub Pages (repository baru, disarankan)

1. Ekstrak ZIP terlebih dahulu, jangan unggah ZIP sebagai satu file.
2. Buat repository publik bernama `Qibla-Diagram-Studio` di GitHub (atau nama lain).
3. Di tab Code pilih Add file > Upload files. Unggah isi folder hasil ekstrak, termasuk `.nojekyll`, ke root repository (bukan folder pembungkus ZIP). Jika berkas tersembunyi tidak terlihat, aktifkan tampilan hidden files atau buat `.nojekyll` kosong dengan Add file > Create new file. Untuk paket statis sederhana ini, `.nojekyll` bersifat opsional.
4. Commit changes ke `main`.
5. Buka Settings > Pages. Pada Build and deployment, Source pilih Deploy from a branch; Branch pilih `main`, folder `/(root)`, lalu Save.
6. Setelah deploy sukses (lihat tab Actions atau Settings > Pages), buka URL yang ditampilkan GitHub, misalnya `https://acentauri100.github.io/Qibla-Diagram-Studio/` jika repository dibuat dengan akun dan nama tersebut.

Dokumentasi resmi: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Menambahkan ke Qibla Diagram V.3 tanpa menimpa situs lama

Jika situs lama sudah berjalan pada GitHub Pages, gunakan branch dan folder publikasi yang aktif. Buat subfolder `studio/` di dalam folder publikasi tersebut, lalu masukkan `index.html`, `style.css`, `astronomy.js`, `vector.js`, dan `app.js` ke dalamnya. Tidak perlu menimpa file root atau pengaturan Pages lama. `.nojekyll` hanya diperlukan di root publikasi bila ingin menonaktifkan Jekyll; jangan mengubah konfigurasi lama tanpa memeriksa kebutuhannya. Dengan URL V.3 yang sudah ada, alamat baru akan menjadi `https://acentauri100.github.io/Qibla-Diagram-V.3/studio/`. Tambahkan tautan berikut pada halaman lama jika diinginkan:

```html
<a href="./studio/">Buka Qibla Diagram Studio</a>
```

## Penggunaan dan produksi

- Ubah lintang, bujur, lokasi, tahun (2006–2050), koordinat Kakbah, zona UTC, dan ketinggian. Zona waktu manual, tanpa penyesuaian DST otomatis. Default: Semarang, 2027, UTC+7.
- Ubah diameter dial (120–1000 mm), diameter poros, interval waktu dan rentang jam. Grafik dan ukuran vektor dihitung ulang.
- Pilih komponen dial putar, alas azimut, alidade, atau simulasi rakitan. Ekspor SVG individual atau ZIP berisi semua komponen, lembar cetak, data CSV, dan pengaturan JSON.
- Impor SVG di CorelDRAW, periksa ukuran kontur (halaman SVG memiliki margin 1 mm), lalu Save As CDR. Ekspor CDR native tidak tersedia dari browser.
- Cetak pada skala 100% (actual size), ukur dua garis kalibrasi 100 mm pada lembar cetak, dan pastikan sumbu X serta Y konsisten.
- Semua perhitungan dilakukan di browser. Kode ini tidak mengirim koordinat ke server aplikasi. Situs GitHub Pages bersifat publik; jangan unggah informasi pribadi atau dokumen penelitian yang tidak dimaksudkan untuk publikasi.

## Batasan ilmiah

Model Matahari menggunakan pendekatan V.3 dan pencarian numerik. Azimut berdasarkan segitiga bola; terbit/terbenam menggunakan model ufuk terbuka. Tidak ada koreksi DST otomatis, penghalang setempat, atau refraksi untuk waktu rashdul. Validasi ephemeris independen dan uji lapangan tetap diperlukan; ketelitian hitungan tidak sama dengan ketelitian pembacaan alat cetak.

Rujukan aplikasi V.3: https://acentauri100.github.io/Qibla-Diagram-V.3/

Paket ini tidak menetapkan lisensi baru atas penelitian atau kode; pemilik repository dapat menentukan lisensi sesuai hak yang dimiliki.
