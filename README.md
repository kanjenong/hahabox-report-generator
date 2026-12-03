<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="HAHA BOX Report Generator: ubah file transaksi photobooth jadi report siap kirim ke mitra, langsung di browser">
</p>

<p align="center">
  <img src="./assets/readme/report.jpg" width="100%" alt="Contoh report: judul mitra, periode, catatan, dan scorecard total pendapatan, jumlah transaksi, kunjungan, hari aktif, dan total print">
</p>

<p align="center"><sub>Semua tangkapan layar di halaman ini memakai data contoh, bukan transaksi mitra sungguhan.</sub></p>

## Apa ini

Web app satu file HTML untuk tim HAHA BOX. Anda memasukkan file export transaksi photobooth (CSV atau Excel), dan aplikasi menyusunnya menjadi report untuk mitra: scorecard, bagi hasil, grafik, insight, dan tabel transaksi, lalu menyimpannya sebagai PDF.

Tidak ada server dan tidak ada instalasi. Aplikasi dibuka di browser dengan satu password bersama, dan data transaksi diproses di browser itu saja.

## Cara pakai

<p align="center">
  <img src="./assets/readme/alur.svg" width="100%" alt="Tiga langkah: pilih file, generate report, export PDF">
</p>

1. Buka `index.html` di browser, lalu masukkan password tim.
2. Tekan **Pilih file** dan ambil file export transaksi. File juga bisa ditarik ke kotak form.
3. Isi **Nama mitra**, **Bagi hasil mitra** (default 20%, sisanya untuk HAHA BOX), dan catatan kalau perlu.
4. Tekan **Generate report**.
5. Tekan **Export PDF**, lalu pilih "Save as PDF" di dialog cetak browser.

Tombol **Reset** mengosongkan form dan report untuk mulai dari file lain.

<p align="center">
  <img src="./assets/readme/aplikasi.jpg" width="100%" alt="Tampilan awal aplikasi: judul Bikin Report dan form berisi pilihan file, nama mitra, bagi hasil, catatan, serta tombol Generate report, Export PDF, dan Reset">
</p>

## Isi report

| Bagian | Isinya |
| --- | --- |
| Scorecard utama | Total pendapatan, jumlah transaksi, kunjungan, hari aktif, transaksi per hari aktif, total print |
| Scorecard status | Pending, Expired, Cashless, Cash |
| Bagi hasil | Bagian mitra dan HAHA BOX, total dan per bulan |
| Grafik | Transaksi per hari, laju kumulatif, per jam, per hari dalam seminggu |
| Insight | Laju antarbulan, kunjungan berkelompok, jam dan hari ramai, hari tanpa transaksi |
| Tabel transaksi | Semua baris, dengan filter di bawah tiap judul kolom |
| Catatan | Keterangan bebas yang Anda tulis di form |

<p align="center">
  <img src="./assets/readme/grafik.jpg" width="100%" alt="Contoh grafik: transaksi per hari sebagai batang dan laju transaksi kumulatif sebagai garis bertingkat">
</p>

Filter pada tabel ikut menghitung ulang scorecard, bagi hasil, grafik, dan insight. Filter yang sedang aktif tertulis di bagian atas report dan ikut tercetak di PDF.

## Format file

Aplikasi hanya memakai kolom yang dikenalnya. Kolom lain diabaikan, urutan kolom bebas, dan judul kolom dicocokkan tanpa membedakan huruf besar, spasi, atau garis bawah.

| Kolom | Wajib | Dipakai untuk |
| --- | :---: | --- |
| `Transaction Code` | Ya | Identitas transaksi, serta tanggal dan jam |
| `Final Amount` atau `Amount` | Ya | Pendapatan |
| `Status` | Tidak | Hanya `Paid` yang dihitung sebagai pendapatan |
| `Discount` | Tidak | Total diskon |
| `Tenant`, `Booth` | Tidak | Nama mitra dan booth |
| `Payment Type` | Tidak | Cashless dan Cash |
| `Payment Gateway` | Tidak | Kolom tabel |
| `Total Print` | Tidak | Total print |

Yang dibersihkan otomatis saat generate:

- baris kosong dan baris pembuka di atas judul kolom;
- baris yang bukan transaksi, misalnya baris total;
- baris dengan kode transaksi yang sama (yang pertama dipertahankan).

Tanggal dan jam diambil dari kode transaksi, yaitu 16 digit terakhirnya (`DDMMYY`, `HHMMSS`, lalu 4 digit nomor urut), dan dibaca sebagai WIB. Kolom `Date` pada export tidak dipakai.

## Akses dengan password

`index.html` adalah aplikasi dalam bentuk terenkripsi (AES-GCM, kunci diturunkan dari password dengan PBKDF2). Tanpa password, isinya tidak bisa dibuka.

- Saat pertama dibuka, muncul halaman "Masukkan password". Selama tab belum ditutup, refresh tidak meminta password lagi.
- Password dibagikan ke tim lewat jalur terpisah, bukan lewat repo ini.
- Versi tanpa password dan alat penguncinya sengaja tidak disimpan di repo ini.

## Isi repo

| File | Fungsi |
| --- | --- |
| `index.html` | Aplikasi terenkripsi, dibuka dengan password |
| `assets/readme/` | Gambar untuk halaman ini |

File data mitra (`*.csv`, `*.xlsx`, `*.pdf`) dikecualikan lewat `.gitignore` dan tidak boleh masuk repo.

## Batasan

- Membaca file Excel dan memuat font butuh koneksi internet. Tanpa internet, CSV tetap bisa diproses.
- Export PDF memakai dialog cetak browser, jadi hasilnya mengikuti pengaturan cetak di browser tersebut.
- Bagi hasil dihitung dari pendapatan kotor, sebelum biaya payment gateway atau potongan lain.
- File tanpa baris judul kolom tidak bisa diproses.
- Password bersama tidak mencatat siapa yang membuka aplikasi dan tidak bisa dicabut per orang.
