# Website dan Sistem Informasi FKPK (Forum Komunikasi Pemuda Kukap)

Paket ini terdiri dari **3 file**:

| File | Isi | Dipasang di |
|---|---|---|
| `github-pages/index.html` | Website publik: beranda, tentang, visi misi, program kerja, kegiatan & agenda, galeri, berita, formulir Gabung Anggota, kontak | GitHub Pages |
| `github-pages/dashboard.html` | Dashboard pengurus: anggota, pendaftaran, presensi, kas, kegiatan, keuangan, laporan, galeri, berita, pengaturan, pengguna, log, backup | GitHub Pages (satu folder dengan `index.html`) |
| `apps-script/Code.gs` | *Backend* (API) dan basis data Google Sheets | Google Apps Script |

Website dan dashboard sengaja dipisah agar perbaikan satu bagian tidak menyentuh bagian lain. Tombol **Login Pengurus** di website membuka `dashboard.html`, dan tautan **Kembali ke website** di halaman login membuka `index.html`.

Tampilan seluruhnya ada di GitHub Pages. Apps Script hanya menyimpan dan mengolah data di Google Sheets. Tidak memakai *iframe*, sehingga tidak muncul tulisan "Aplikasi ini dibuat oleh pengguna Google Apps Script".

---

## Bagian A. Memasang *backend* di Google Apps Script

Gunakan akun Google milik organisasi, karena seluruh data, foto, dan backup tersimpan di Google Drive akun tersebut.

1. Buka [sheets.new](https://sheets.new), beri nama misalnya **Data FKPK**.
2. Menu **Ekstensi > Apps Script**. Beri nama proyek, misalnya **Sistem FKPK**.
3. File `Code.gs` sudah ada. Hapus seluruh isinya, tempel isi `apps-script/Code.gs`, lalu **Simpan**.
4. Kembali ke spreadsheet dan **muat ulang halaman**. Menu **FKPK** muncul di kanan menu Bantuan.
5. Pilih **FKPK > 1. Siapkan / Perbaiki Struktur Sheet**. Saat diminta izin: pilih akun, **Lanjutan > Buka (tidak aman) > Izinkan**. Jalankan menu itu sekali lagi, lalu ikuti dialog untuk membuat **akun administrator pertama**.
6. Di editor Apps Script: **Terapkan > Deployment baru > Aplikasi web**, isi **Jalankan sebagai: Saya** dan **Yang memiliki akses: Siapa saja**, lalu **Terapkan**. Salin **URL aplikasi web** yang berakhiran `/exec`.

"Siapa saja" diperlukan agar website di GitHub bisa mengambil data publik dan menerima pendaftaran. Data internal tetap terlindungi: setiap fungsi dashboard memeriksa sesi login dan hak akses.

## Bagian B. Memasang website dan dashboard di GitHub Pages

1. Buat repositori baru, misalnya `fkpk-kukap` (Public).
2. **Add file > Upload files**, unggah `index.html` dan `dashboard.html` sekaligus (keduanya di folder utama, bukan di dalam folder lain), lalu **Commit changes**. Bila masih ada folder `dashboard` dari versi lama, hapus folder itu.
3. `API_URL` sudah terisi URL *deployment* FKPK (berakhiran `.../AKfycbwDCQGI...jpdQL/exec`) di `dashboard.html` dan `index.html`, jadi tidak perlu disunting. Bila suatu saat membuat *deployment* baru dengan URL berbeda (bukan sekadar versi baru), ganti `API_URL` di bagian **KONFIGURASI** `dashboard.html` dan `apiUrl` di bagian KONFIGURASI `index.html`.
4. **Settings > Pages**: Source **Deploy from a branch**, Branch **main**, folder **/ (root)**, **Save**.
5. Setelah 1 sampai 2 menit:
   - Website: `https://NAMA-AKUN.github.io/fkpk-kukap/`
   - Dashboard: `https://NAMA-AKUN.github.io/fkpk-kukap/dashboard.html`

## Penggunaan pertama

1. Buka dashboard (tombol **Login Pengurus**), masuk dengan akun administrator, ganti kata sandi sementara.
2. **Pengaturan Organisasi > Kas & Pembukuan**: isi saldo awal kas, tanggal saldo awal, dan nominal kas wajib per pertemuan.
3. **Pengaturan Organisasi > Profil & Website**: lengkapi sejarah, latar belakang, tujuan, **visi, misi**, kontak, media sosial, serta nama ketua, sekretaris, dan bendahara untuk tanda tangan laporan. Bagian Visi & Misi di website baru tampil setelah diisi.
4. **Pengaturan Organisasi > Struktur Pengurus**: isi jabatan dan nama pengurus.
5. **Pengguna & Hak Akses**: buat akun operator, bendahara, dan viewer.
6. **Data Anggota**: masukkan anggota. Isi **tanggal bergabung** dengan benar, karena dipakai untuk menghitung tunggakan kas.
7. **Kegiatan & Agenda**, **Galeri**, **Berita**: isi konten website.

Ingin mencoba dulu? Menu spreadsheet **FKPK > Isi Data Contoh** menambahkan data uji ber-ID `CTH-`, dan **Hapus Data Contoh** membersihkannya.

## Alur kerja harian

Halaman Dashboard menyediakan **Aksi Cepat**: Tambah Anggota, Catat Presensi, Catat Pembayaran Kas, Tambah Kegiatan, Catat Pengeluaran, dan Cetak Laporan (tombol yang tampil menyesuaikan hak akses). Pilihan **Tahun** di kanan atas mengganti tahun yang dirangkum di Dashboard. Tombol **Hubungi** pada daftar belum bayar membuka WhatsApp anggota dengan pesan pengingat.

- **Pertemuan:** buat pertemuan di menu **Presensi > Buat Pertemuan** (judul, tanggal, jenis, lokasi, kas wajib). Jenisnya: Pertemuan Rutin, Rapat Pengurus, Rapat Panitia, atau Kegiatan. Untuk jenis selain Pertemuan Rutin, kas wajib otomatis diisi 0 agar tidak menimbulkan tunggakan. Pada rapat terbatas, tandai hanya peserta yang diundang dan biarkan kosong anggota yang tidak diundang; status kosong tidak dihitung dalam persentase kehadiran, dan rekap cetaknya hanya memuat peserta yang tercatat.
- **Presensi:** buka pertemuan, tandai Hadir / Izin / Sakit / Tidak Hadir (ada tombol "Tandai semua Hadir"), lalu **Simpan Presensi**. Bisa disimpan ulang untuk koreksi.
- **Kas:** dari pertemuan yang sama, klik **Kas**, pilih anggota yang membayar (tombol "Pilih yang hadir"), lalu **Simpan Pembayaran**. Daftar **Belum Membayar** dihitung otomatis.
- **Keuangan:** donasi, sponsor, dan pengeluaran dicatat di menu **Keuangan** (khusus bendahara dan administrator).
- **Hapus anggota:** hanya untuk anggota yang belum punya riwayat presensi atau kas (misalnya salah input). Anggota yang sudah punya riwayat cukup dijadikan **Nonaktif** agar laporan lama tidak berubah; dashboard menawarkannya otomatis.
- **Pendaftaran online:** pendaftar dari website masuk ke **Data Anggota > Pendaftaran Online** dengan status menunggu. Klik **Terima** untuk menjadikannya anggota aktif.
- **Surat pernyataan anggota:** setelah pendaftar diterima, dashboard menawarkan cetak **Surat Pernyataan Kesediaan Menjadi Anggota** (data diri, sembilan poin pernyataan, tanda tangan anggota, orang tua/wali, dan Ketua). Surat ini juga bisa dicetak kapan saja dari tombol **Cetak Surat Pernyataan** di detail anggota. Tempat lahir, nama orang tua/wali, dan nomor HP orang tua ditulis tangan; tempelkan pas foto 3×4 di kotak yang tersedia. Teks poin pernyataan ada di `dashboard.html`, cari `POIN_PERNYATAAN`.
- **Notulen:** menu **Notulen** di dashboard (atau tombol **Notulen** pada detail presensi). Pilih pertemuan terkait agar tanggal, judul, tempat, dan jumlah hadir terisi otomatis. Isi agenda, pembahasan, keputusan (satu butir per baris), dan tindak lanjut beserta penanggung jawab dan tenggatnya. Simpan sebagai **Draf** selama masih diperbaiki, lalu **Finalkan** setelah disepakati; notulen final hanya bisa diubah administrator. Tombol **Cetak / PDF** menghasilkan notulen berkop dengan tanda tangan pimpinan rapat dan notulis. Lampiran (foto daftar hadir bertanda tangan atau PDF) disimpan privat di folder Drive **FKPK - Lampiran Notulen** dan tidak tampil di website.
- **Rekap presensi per pertemuan:** di detail presensi, tombol **Cetak** menghasilkan rekap berkop berisi ringkasan Hadir/Izin/Sakit/Tidak Hadir, tabel anggota (Nama, Dusun, RT, Kehadiran), serta tanda tangan Ketua dan Sekretaris. Dokumen ini bisa dilampirkan pada notulen.
- **Laporan:** keuangan bulanan, rekap presensi, rekap kas, dan daftar anggota. Semua bisa dicetak/PDF dan diekspor ke Excel.

## Hak akses

Setiap pengurus punya akun sendiri; perannya menentukan menu yang bisa dipakai. Disarankan: ketua, wakil ketua, dan sekretaris memakai peran **Operator**; Koordinator Seksi Kewirausahaan dan Aset memakai **Seksi Aset**; seksi media memakai **Seksi Media**.

| Fitur | Administrator | Operator | Bendahara | Seksi Aset | Seksi Media | Viewer |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| Dashboard, laporan, melihat data umum | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Data pribadi anggota (HP, alamat, tgl lahir) | ✓ | ✓ | | | | |
| Tambah/ubah anggota, verifikasi pendaftaran | ✓ | ✓ | | | | |
| Pertemuan, presensi, notulen (draf) | ✓ | ✓ | | | | |
| Mengubah atau menghapus notulen yang sudah final | ✓ | | | | | |
| Pembayaran kas anggota | ✓ | | ✓ | | | |
| Pemasukan lain, pengeluaran, pembatalan transaksi | ✓ | | ✓ | | | |
| Kegiatan, galeri, berita, pengumuman, prestasi | ✓ | ✓ | | | ✓ | |
| Kotak Saran | ✓ | ✓ | | | | |
| Inventaris, catat sewa, serahkan, pengembalian | ✓ | | | ✓ | | |
| Menerima uang sewa dan mengajukan setoran | ✓ | | | ✓ | | |
| Menerima uang sewa langsung ke kas, menerima setoran | ✓ | | ✓ | | | |
| Tabungan anggota: melihat saldo, setor, tarik | ✓ | | ✓ | | | |
| Pengaturan, pengguna, log, backup | ✓ | | | | | |

## Pembukuan

- Semua transaksi masuk satu jurnal. Saldo selalu dihitung: Saldo Akhir = Saldo Awal + Pemasukan − Pengeluaran.
- Transaksi tidak bisa diedit atau dihapus. Kesalahan dikoreksi dengan **membatalkan** (alasan wajib, tercatat siapa dan kapan) lalu mencatat ulang.
- Pengaturan **Kas wajib hanya untuk yang hadir** (Ya/Tidak) menentukan apakah anggota yang izin/sakit/tidak hadir tetap dihitung menunggak.
- **Ringkasan kas di website** (Ya/Tidak) menampilkan saldo serta pemasukan dan pengeluaran bulan berjalan untuk transparansi. Bawaannya Tidak.

## Keamanan, privasi, backup

- Jangan bagikan spreadsheet ke pengurus. Cukup lewat dashboard agar setiap perubahan tercatat di **Log Aktivitas**.
- Kata sandi disimpan dalam bentuk *hash* bersalt. Akun terkunci 15 menit setelah 5 kali gagal login.
- Formulir pendaftaran dilindungi isian jebakan untuk bot, batas waktu pengisian minimal, batas 30 pendaftaran per jam, dan cek nomor ganda. Data pendaftar tidak pernah tampil di website.
- Foto bukti transaksi disimpan privat. Foto kegiatan, galeri, dan berita dibagikan publik agar tampil di website.
- **Backup:** tombol **Backup Sekarang** di Pengaturan Organisasi menyalin spreadsheet ke folder Drive **FKPK - Backup Data**. Untuk backup otomatis tiap Minggu malam, pilih menu spreadsheet **FKPK > Aktifkan Backup Otomatis Mingguan** (menyimpan 12 salinan terakhir). Tersedia juga **Unduh Semua Data (Excel)**.
- Lupa kata sandi: administrator mereset di **Pengguna & Hak Akses**. Bila administrator sendiri lupa, pemilik spreadsheet memakai menu **FKPK > Reset Kata Sandi Pengguna**.

## Mengganti foto banner

`index.html` sudah diatur memakai `banner.jpg` (`heroImage: 'banner.jpg'` di bagian KONFIGURASI). Unggah foto bernama persis `banner.jpg` (huruf kecil, posisi memanjang, sekitar 1800×600 px, orang/objek utama di tengah-kanan) ke folder utama repositori, sejajar dengan `index.html`. Selama berkas itu belum ada, website otomatis memakai foto bawaan yang tertanam di `index.html`. Untuk mengganti banner kapan saja, cukup unggah ulang `banner.jpg` tanpa menyunting kode.

## Visi misi, kontak, peta, dan struktur organisasi

- **Visi misi** sudah terisi draf bawaan. Ganti dengan rumusan resmi di **Pengaturan Organisasi > Profil & Website**.
- **Kontak** (WhatsApp 08985494998, Instagram fkpk_kukap, TikTok fkpk.kukap_, email forkom.pemudakukap@gmail.com) sudah menjadi isi bawaan. Website tetap memakainya selama kolom di Pengaturan kosong.
- **Peta** di bagian Hubungi Kami diatur di kolom **Lokasi peta**. Isi dengan koordinat (paling tepat; di Google Maps tekan lama titik sekretariat lalu salin angka seperti `-7.95,110.25`), nama tempat, atau tautan Google Maps.
- **Struktur Organisasi** dibaca dari **Pengaturan Organisasi > Struktur Pengurus** (satu baris per orang). Penulisan jabatan menentukan letaknya di bagan:
  - **Penasehat** / Pembina / Pelindung: paling atas, dihubungkan garis putus-putus (garis koordinasi). Dukuh dicatat sebagai Penasehat, misalnya nama "Bapak ... (Dukuh Kukap)".
  - **Ketua**, lalu **Wakil Ketua** (bila ada), lalu **Sekretaris 1, Sekretaris 2, Bendahara 1, Bendahara 2**.
  - Seksi: tulis **Koordinator Seksi Olahraga** dan **Anggota Seksi Olahraga**; semua yang nama seksinya sama digabung dalam satu kotak. Seksi tanpa koordinator cukup ditulis **Seksi Konsumsi** atau **Seksi Keputrian**. **Ketua Sinom** tampil sebagai kotak Sinom.
  - Kolom **Urutan** mengatur urutan tampil di dalam baris dan urutan kotak seksi.
  - Selama data belum diisi, bagan menampilkan kerangka Penasehat, Ketua, Sekretaris 1–2, Bendahara 1–2, Sinom, Seksi Konsumsi, dan Seksi Keputrian bertuliskan "Segera diumumkan".
- Bila `Code.gs` sudah terpasang sebelumnya, tempel `Code.gs` yang baru, buat versi deployment baru, lalu jalankan sekali menu **FKPK > 1. Siapkan / Perbaiki Struktur Sheet** agar kolom **Lokasi peta**, **WhatsApp Ketua Sinom**, dan **WhatsApp Koord. Kewirausahaan & Aset** muncul di Pengaturan.

## Pratinjau tautan dan tampilan di Google

Alamat website sudah diisi `https://alghifariroi.github.io/fkpk-kukap/` di `index.html` (tag pratinjau tautan, alamat kanonis, dan data terstruktur untuk Google). Unggah juga lima berkas ini ke folder utama repositori, sejajar dengan `index.html`: `og-image.jpg` (gambar pratinjau tautan), `favicon.ico`, `favicon.png`, `apple-touch-icon.png` (logo kecil untuk tab peramban, ponsel, dan Google), serta `banner.jpg` bila ada.

WhatsApp dan Facebook menyimpan pratinjau lama untuk tautan yang pernah dibagikan, jadi pratinjau baru kadang baru tampil setelah beberapa waktu. Di Google, logo kecil (favicon) dan nama situs diambil dari halaman utama nama host (`alghifariroi.github.io`), bukan dari folder `/fkpk-kukap/`; selama website berada di subfolder, Google bisa tetap menampilkan ikon bola dunia dan nama situs yang tidak sesuai. Perubahannya juga butuh beberapa hari sampai beberapa minggu setelah Google merayapi ulang.

## Pengumuman

Menu **Pengumuman** di dashboard memasang pita di paling atas website. Isi judul singkat, isi (maksimal 160 karakter), gaya (**Info** biru untuk kabar rutin, **Penting** merah untuk hal mendesak), tautan "Selengkapnya" (opsional, ke bagian website atau alamat https://), serta tanggal mulai dan berakhir (paling lama 3 bulan). Pita hilang sendiri setelah tanggal berakhir. Bila beberapa pengumuman aktif bersamaan, yang tampil hanya satu: Penting didahulukan, lalu yang terbaru. Pengunjung bisa menutup pita; pita muncul lagi bila isi pengumumannya diubah. Pengumuman tampil untuk umum, jadi jangan memuat data pribadi. Gunakan untuk hal yang perlu menonjol saja; agenda rutin cukup di bagian Kegiatan.

## Prestasi

Menu **Prestasi** di dashboard mengisi bagian Prestasi FKPK di website (setelah Kegiatan). Isi nama lomba atau penghargaan, peringkat (Juara 1 sampai Harapan 3, atau Penghargaan), tingkat (Padukuhan sampai Nasional), penyelenggara, tahun, keterangan singkat, dan foto (opsional). Centang **Tampil** agar muncul di website. Bagian ini baru muncul setelah ada prestasi yang ditampilkan. Website menampilkan 3 prestasi terbaru beserta tombol **Lihat semua prestasi**; kotak ringkasan (jumlah prestasi, jumlah Juara 1, tingkat tertinggi) baru muncul bila ada minimal 3 prestasi. Warna kartu mengikuti peringkat: biru untuk Juara 1, merah untuk Juara 2, emas untuk Juara 3 dan Penghargaan. Bila foto diunggah, foto menggantikan ikon piala. Setelah memperbarui `Code.gs`, jalankan sekali menu **FKPK > 1. Siapkan / Perbaiki Struktur Sheet** agar sheet **Prestasi** terbentuk.

## Layanan Sinom dan Persewaan Alat Prasmanan

Teks kedua bagian ini ada di `index.html` (setelah Program Kerja). **Harga paket** di bagian Persewaan diambil otomatis dari **Pengaturan Organisasi > Kas & Pembukuan > Persewaan alat prasmanan**, jadi bila harga naik cukup diubah di sana; website menyesuaikan paling lambat 10 menit kemudian, dan harga yang sama dipakai saat mencatat penyewaan baru. Perubahan teks lain dilakukan dengan menyunting `index.html` di GitHub. Nama **Ketua Sinom** diambil otomatis dari pengurus berjabatan persis "Ketua Sinom"; bila tidak ada, kotak namanya disembunyikan. Tombol WhatsApp Layanan Sinom mengarah ke Ketua Sinom (kolom **WhatsApp Ketua Sinom**), sedangkan tombol Persewaan Alat Prasmanan mengarah ke Koordinator Seksi Kewirausahaan dan Aset (kolom **WhatsApp Koord. Kewirausahaan & Aset**). Keduanya ada di **Pengaturan Organisasi > Profil & Website**. Tombol membuka pesan berisi format isian (nama, alamat, tanggal acara, dan seterusnya). Selama kolomnya kosong, tombol memakai nomor **WhatsApp pengurus**. Saat pengurus berganti, perbarui kolom ini bersama jabatan di Struktur Pengurus. Nomor ini tampil untuk umum, jadi pastikan yang bersangkutan bersedia. Gambar alat prasmanan masih ilustrasi dan tertanam di dalam `index.html`; bila sudah ada foto asli, foto itu bisa dipasang menggantikannya.

Hal yang perlu dipastikan bersama pengurus sebelum dipublikasikan: batas pengajuan Sinom (tertulis paling lambat 2 minggu sebelum acara), batas pengembalian alat (tertulis paling lambat 1 hari setelah acara), serta kalimat "Ketentuan lain disepakati bersama keluarga".

## Kotak Saran

Bagian **Kotak Saran** di website (sebelum Hubungi Kami) menerima saran, usulan kegiatan, keluhan, dan apresiasi. Pengirim boleh tanpa nama; nomor WhatsApp hanya diisi bila ingin dibalas. Saran tidak pernah tampil di website. Perlindungannya sama dengan formulir pendaftaran (isian jebakan bot, batas waktu pengisian), ditambah batas 20 saran per jam.

Di dashboard, menu **Kotak Saran** (khusus administrator dan operator) menampilkan saran beserta jumlah yang belum ditangani. Klik ikon pensil untuk mengganti status (Baru, Dibahas, Ditindaklanjuti, Diarsipkan) dan menulis catatan tindak lanjut; catatan ini hanya untuk pengurus. Bila pengirim mencantumkan nomor, tombol WhatsApp membuka pesan balasan berisi nomor saran dan catatan tindak lanjutnya. Saran bisa diekspor ke Excel untuk bahan rapat. Kotak Saran bisa ditutup sementara lewat **Pengaturan Organisasi > Profil & Website > Kotak Saran di website**.

## Inventaris & Sewa

Menu **Inventaris & Sewa** punya tiga tab.

**Daftar Inventaris** mencatat semua barang FKPK: nama, kode, kategori, jumlah baik dan rusak, lokasi simpan, dan apakah barang itu **disewakan**. Seragam, almari, alat tulis, dan barang lain yang tidak disewakan tetap dicatat di sini tetapi tidak muncul saat mencatat penyewaan. Untuk barang yang disewakan, isi juga:
- **Jumlah dalam 1 paket**: berapa unit barang ini dalam satu set paket prasmanan (0 bila bukan isi paket).
- **Harga sewa satuan**: dipakai untuk sewa satuan dan tambahan di luar paket.
- **Nilai ganti**: harga per unit bila rusak atau hilang, untuk menghitung ganti rugi.

Jumlah paket yang bisa disewa pada satu tanggal dihitung otomatis dari isi paket yang paling sedikit tersisa. Contohnya, bila meja bundar hanya satu, paket lengkap hanya bisa disewa satu per hari.

**Persewaan** mencatat setiap penyewaan: nama, WhatsApp, alamat, asal (warga Kukap atau luar), acara, tanggal ambil dan kembali, jumlah paket, barang satuan atau tambahan, dan biaya lain (misalnya ongkos kirim). Aturan biaya:
- Harga paket mengikuti asal penyewa (diatur di **Pengaturan Organisasi > Kas & Pembukuan > Persewaan alat prasmanan**).
- Warga Kukap yang menyewa **satuan tanpa paket** mendapat diskon (bawaan 20%). Diskon tidak berlaku untuk tambahan di samping paket.
- Total dibulatkan ke Rp1.000 terdekat.
- Stok diperiksa per tanggal; pesanan yang melebihi barang yang baik dan belum dipesan orang lain ditolak dengan keterangan siapa yang memakainya.

Alurnya: **Catat Penyewaan** (status Dipesan), **Serahkan Alat** saat diambil (status Dipinjam), lalu **Catat Pengembalian** (status Selesai). Saat pengembalian, isi jumlah yang rusak atau hilang; pilih penggantian dengan uang (stok baik berkurang) atau dengan barang yang sama (stok tetap). Penyewa yang terlambat mengembalikan ditandai merah dan angkanya muncul di menu. Pesanan yang tanggal ambilnya sudah lewat tetapi alatnya belum diserahkan diberi peringatan, karena pesanan itu tetap menahan stok sampai diserahkan atau dibatalkan. Setelah dibayar atau alat diserahkan, barang, tanggal, dan biaya terkunci.

**Pembayaran sewa dua tahap.** Tombol **Uang Diterima** mencatat bahwa penyewa sudah membayar; nota langsung bercap LUNAS.
- Bila yang menerima **Seksi Aset** (tunai atau transfer ke rekeningnya), uang tercatat **di tangan petugas** dan belum masuk kas. Uang ganti rugi yang diterima Seksi Aset saat pengembalian juga begitu.
- Bila yang menerima **bendahara atau administrator**, uang langsung tercatat sebagai pemasukan kas.

Uang di tangan petugas disetor lewat tombol **Setor ke Bendahara** (tab Persewaan atau tab Setoran). Petugas mencentang pembayaran yang disetor dan, bila ada, mengisi **biaya yang dibayar dari uang itu**: Upah Antar & Pasang Alat, Kebersihan Alat, Perawatan & Perbaikan Alat, atau Lainnya, masing-masing dengan keterangan dan foto nota (opsional). Bila tidak ada biaya, bagian itu dibiarkan kosong. Bendahara membuka tab **Setoran**, menghitung uang fisik, lalu menekan **Terima Setoran** atau **Kembalikan untuk Diperbaiki**. Saat diterima, setiap uang sewa dan ganti rugi dicatat sebagai pemasukan, dan setiap biaya sebagai pengeluaran sesuai jenisnya, sehingga saldo kas bertambah sebesar setoran bersih. Selama belum diterima bendahara, tidak ada yang masuk menu Keuangan.

Bila pembayaran di tangan petugas salah catat, penerimanya atau bendahara bisa membatalkannya (ikon riwayat) selama belum diajukan setor. Bila pembayaran yang sudah masuk kas salah, bendahara membatalkan transaksinya di menu Keuangan; status sewa otomatis kembali belum bayar.

Ikon cetak menghasilkan **Nota Sewa Alat Prasmanan** berkop dengan nomor nota, rincian biaya, terbilang, cap LUNAS atau BELUM LUNAS, kolom centang Diambil dan Kembali untuk serah terima, ketentuan sewa, serta tanda tangan penyewa dan Koordinator Seksi Kewirausahaan dan Aset. Nama koordinator diambil dari Struktur Pengurus bila jabatannya diawali "Koordinator Seksi Kewirausahaan". Tombol WhatsApp mengirim ringkasan nota ke penyewa; untuk mengirim berkas notanya, simpan dulu sebagai PDF lewat Cetak.

**Jadwal Sewa** menampilkan kalender bulanan pesanan dan peminjaman. Klik nama penyewa untuk membuka notanya.

Setelah memperbarui `Code.gs`, jalankan sekali **FKPK > 1. Siapkan / Perbaiki Struktur Sheet** agar sheet **Kotak_Saran**, **Inventaris**, **Persewaan**, **Setoran_Sewa**, dan **Tabungan** terbentuk, serta kategori *Sewa Alat Prasmanan*, *Ganti Rugi Alat*, *Upah Antar & Pasang Alat*, *Kebersihan Alat*, dan *Perawatan & Perbaikan Alat* ditambahkan.

## Tabungan Anggota

Menu **Tabungan** (khusus bendahara dan administrator) mencatat tabungan milik anggota. Tabungan adalah **uang titipan**, jadi dicatat di sheet **Tabungan** tersendiri dan **tidak ikut** saldo kas, laporan keuangan, maupun ringkasan kas di website. Simpan juga uang fisiknya terpisah dari uang kas.

- **Setoran Pertemuan**: pilih pertemuan (anggota yang hadir tampil paling atas) atau "Tanpa pertemuan", lalu isi nominal untuk anggota yang menabung saja. Setoran satu anggota bisa juga lewat tombol **Setor** di barisnya. Jumlah setoran bebas.
- **Tarik**: pilih tujuan penarikan (diatur di **Pengaturan Organisasi > Kas & Pembukuan > Tujuan penarikan tabungan**, satu per baris; tujuan "Lainnya" wajib diberi keterangan), isi nominal yang tidak melebihi saldo, lalu cetak **Bukti Penarikan** untuk ditandatangani anggota dan bendahara. Untuk anggota yang keluar dari FKPK tersedia tujuan **Pengembalian saldo (keluar dari FKPK)** yang otomatis sebesar seluruh saldo. Anggota nonaktif yang masih punya saldo ditandai merah.
- **Buku tabungan** (ikon cetak) berisi riwayat setor, tarik, saldo, dan kode cek saldo, dengan kolom paraf.
- **Riwayat** menampilkan semua catatan per bulan. Catatan yang salah dibatalkan dengan alasan (tidak dihapus); setoran yang saldonya sudah terpakai untuk penarikan baru bisa dibatalkan setelah penarikannya dibatalkan.

**Cek Tabungan di website.** Anggota memasukkan kode **TB-DDMMYY** dari tanggal lahirnya (lahir 7 Desember 2001 menjadi TB-071201) dan melihat nama yang disamarkan, saldo, serta tiga transaksi terakhir. Anggota dengan tanggal lahir persis sama diberi akhiran (TB-071201-2) sesuai urutan nomor anggota; dashboard menampilkan siapa saja yang mendapat akhiran. Anggota yang tanggal lahirnya kosong belum punya kode sampai datanya dilengkapi. Percobaan kode yang salah dibatasi 30 kali per jam untuk seluruh website. Karena kode berasal dari tanggal lahir, siapa pun yang mengetahui tanggal lahir seorang anggota bisa melihat saldonya; bagian ini bisa ditutup lewat **Pengaturan Organisasi > Profil & Website > Cek Tabungan di website**.

## Ketua dari Masa ke Masa

Bagian ini tampil di website setelah Struktur Organisasi, dan baru muncul setelah ada data. Isi di **Pengaturan Organisasi > Ketua Terdahulu**: nama, tahun mulai, tahun selesai, keterangan singkat (opsional), dan foto (opsional). Urutan otomatis mengikuti tahun mulai. Kosongkan **tahun selesai** untuk ketua yang sedang menjabat; hanya satu ketua yang boleh berstatus menjabat, jadi saat pergantian ketua, isi dulu tahun selesai ketua lama. Foto otomatis dipotong persegi (wajah sebaiknya di tengah) dan disimpan di folder Drive **FKPK - Foto Website**. Mintalah persetujuan para mantan ketua sebelum foto dan namanya ditampilkan.

## Kop laporan

Semua dokumen cetak (laporan keuangan, rekap presensi, rekap kas, daftar anggota, notulen) memakai kop: logo FKPK di kiri, logo Karang Taruna di kanan, lalu nama organisasi, wilayah, alamat sekretariat, nomor HP, dan email. Teksnya diambil dari **Pengaturan Organisasi > Profil & Website** (Nama Organisasi, Wilayah, Alamat Sekretariat, WhatsApp, Email), jadi cukup diubah di sana.

## Mengubah teks Filosofi Nama & Logo

Bagian **Filosofi** (makna nama, lambang, dan warna) berada di dalam bagian Tentang dan ditulis langsung di `index.html`, bukan diambil dari spreadsheet, karena isinya jarang berubah. Untuk mengubahnya, sunting `index.html` di GitHub dan cari tulisan `id="filosofi"`. Logo FKPK tertanam di kedua file (`index.html` dan `dashboard.html`).

## Memperbarui kode

- **`Code.gs`:** **Terapkan > Kelola deployment > ikon pensil > Versi: Versi baru > Terapkan**. URL `/exec` tetap sama.
- **Website publik:** cukup ganti `index.html`. Tidak ada pengaturan yang hilang.
- **Dashboard:** cukup ganti `dashboard.html`; `API_URL` sudah terisi.

## Batasan

- Setiap simpan atau pindah menu menunggu Google, biasanya 1 sampai 3 detik.
- Perubahan konten muncul di website paling lambat 10 menit kemudian.
- Bila dashboard menampilkan "Tidak dapat terhubung ke server", periksa `API_URL` (harus diakhiri `/exec`) dan akses *deployment* **Siapa saja**.
