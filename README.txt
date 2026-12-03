muda group - situs HTML statis (tanpa Node.js / build)

Cara pakai
- Lokal (disarankan): buka terminal di folder ini lalu jalankan  python -m http.server 8000
  kemudian buka http://localhost:8000  (membuka index.html langsung juga bisa, tetapi
  pembacaan PDF paling stabil lewat server lokal).
- Hosting: unggah seluruh isi folder (index.html, css/, js/, images/, templates/) ke hosting.

Struktur
- index.html        kerangka halaman
- css/style.css     CSS hasil kompilasi Tailwind (siap pakai)
- js/data.js        teks, harga, daftar, kontak, URL Google Sheets, akun dummy PIC
- js/ui.js, pages.js, widgets.js, icons.js   tampilan dan interaksi situs
- js/pic.js         PORTAL PIC: skema data, pembaca Excel/PDF, perhitungan peningkatan, tampilan
- js/pic-data.js    PORTAL PIC: lihat & edit data, telusur perhitungan, riwayat perubahan, ekspor Excel
- js/vendor/        pustaka pembaca file (SheetJS (build lengkap, mendukung .xlsx dan .xls) untuk Excel, pdf.js untuk PDF). Dimuat HANYA
                    saat ada file diunggah, jadi tidak membebani halaman biasa.
- templates/        template Excel dan contoh PDF untuk 3 analisis PIC
- images/           semua gambar

Portal PIC / Pimpinan
- Masuk lewat  #/masuk/pic  (atau tab "PIC / Pimpinan" di halaman Masuk / Daftar).
- PIC hanya melihat 3 menu: Cakupan Data Portofolio, Peningkatan Performa Brand, Analisis LIVE Talent.
- Setiap menu punya unggah PDF / Excel; peningkatan dihitung otomatis. Tanpa unggahan, tampil data contoh.
- Peningkatan (%) = (nilai periode terakhir - nilai periode pertama) / nilai periode pertama x 100.
- Format kolom tiap analisis ada di dalam halaman ("Format data yang dibutuhkan") dan di templates/.
- Akun dummy ada di js/data.js (PIC_ACCOUNTS, berupa hash). Ganti/tambah dengan cara membuat
  hash SHA-256 dari kata sandi baru.
- Data & Transparansi (di bagian bawah tiap menu analisis):
    * Data      : tabel semua baris yang dipakai analisis. "Mode Edit" untuk ubah sel, tambah/hapus baris,
                  urungkan, dan pulihkan ke file sumber. Setiap perubahan langsung menghitung ulang analisis.
    * Perhitungan: angka awal, angka akhir, dan rumus dengan angka sebenarnya; kolom pembanding "data asli"
                  muncul bila data sudah diedit.
    * Riwayat   : catatan tambah-saja (siapa, kapan, nilai sebelum/sesudah). Mengurungkan atau memulihkan
                  tidak menghapus catatan.
    * Unduh Excel: sheet Data (bisa diunggah ulang), Perhitungan, Riwayat, Ringkasan.
  Label "Data diedit" muncul di hasil analisis bila data berbeda dari file sumber.
- PENTING: login ini hanya penyaringan tampilan di browser (data akun & hasil unggahan disimpan
  di localStorage). Untuk data perusahaan yang sungguhan, otentikasi dan penyimpanan harus
  dipindah ke server/back-end.

Mengompilasi ulang CSS (hanya jika menambah class Tailwind baru)
  npm i -D @tailwindcss/cli
  npx tailwindcss -i css/input.css -o css/style.css --minify

Jika ada file tidak terbaca / gagal dibagikan
- Cocokkan isi folder dengan DAFTAR-FILE.txt (nama, ukuran, SHA-256). File yang hilang atau ukurannya
  berbeda berarti proses ekstrak/kirim tidak lengkap: ekstrak ulang zip ke folder baru.
- Gmail dan beberapa aplikasi menolak/ memotong zip yang berisi file .js. Kirim lewat Google Drive,
  WeTransfer, atau unggah ke hosting statis (Netlify Drop, GitHub Pages) lalu bagikan tautannya.
- js/vendor/*.js adalah pustaka pihak ketiga yang di-minify (satu baris sangat panjang, sampai 1 MB). Itu
  normal dan hanya dipakai untuk membaca file Excel/PDF. Jika alat Anda tidak bisa membacanya, itu tidak
  mempengaruhi cara kerja situs; gunakan paket "kode-saja" untuk keperluan review kode.
- Windows: klik kanan zip > Extract All (jangan jalankan dari dalam pratinjau zip). Setelah diekstrak,
  index.html dapat dibuka dengan klik dua kali.

=== VERSI 5 — DASBOARD PIC & KLIEN (PORTAL TRANSPARANSI v2) ===

Yang baru
- Dasbor PIC Agensi  : #/pic      (masuk sebagai PIC / Pimpinan)
- Dasbor Klien       : #/klien    (masuk sebagai Klien / User; setelah daftar/masuk diarahkan otomatis)
- Berkas baru        : js/tp-data.js  (dataset awal PRD + penyimpanan localStorage 'muda_tp_v2')
                       js/tp.js       (seluruh logika & tampilan dasbor)
                       css/portal.css (gaya dasbor, memakai palet & font yang sama dengan situs)
                       images/tp/     (bukti tangkapan layar contoh untuk tiket insiden)
- Analisis Excel/PDF lama tetap tersedia: #/pic/portofolio, #/pic/performa, #/pic/live

Fitur dasbor (digabung dari PRD v1.0 dan prototipe portal)
- Ringkasan hari ini: kartu tugas besar (diskusi belum selesai, laporan menunggu persetujuan, jeda platform, siaran terjadwal)
- Live Stream: grafik tren penonton vs klik produk dengan penanda insiden yang bisa diklik, corong penjualan
  (dengan kalimat sederhana "dari 100 penonton ..."), kartu siaran dengan status berbentuk teks + ikon
- Konten Profil: KPI penayangan, komentar, share, interaksi; rincian per jenis konten
- KOL per Produk: filter produk, perbandingan reach tiap kreator, penanda produk prioritas (klien)
- Risiko & Insiden: status kesehatan akun (Aman/Waspada/Kritis), batas klaim produk dengan persetujuan klien,
  wizard 3 langkah untuk mencatat insiden dan mengajukan jeda platform, persetujuan jeda oleh klien
- Riwayat: log audit tidak bisa dihapus, dapat difilter per pihak
- Diskusi kontekstual per baris data (laci samping), tandai selesai, lampiran gambar
- Setujui & kunci laporan (konfirmasi dulu); item terkunci tidak bisa diubah atau dibatalkan
- Batalkan / Ulangi per peran dan per item; tidak mengubah data milik pihak lain
- Peran PIC bisa "Coba tampilan Klien" untuk menguji alur dua arah

Ramah pengguna lanjut usia
- Tombol besar (minimum 48 px), ukuran tulisan Biasa / Besar (disimpan di browser)
- Setiap istilah punya penjelasan "Apa artinya ini?"
- Status selalu berupa teks dan ikon, tidak hanya warna
- Navigasi tab bisa dengan keyboard (panah kiri/kanan), fokus terlihat jelas
- Grafik punya tabel alternatif untuk pembaca layar
- Mengikuti pengaturan "kurangi gerak" di perangkat

Catatan
- Ini MVP front-end: data disimpan di browser (localStorage) dan tidak tersinkron antar perangkat.
  Untuk data sungguhan, pindahkan penyimpanan dan otentikasi ke server.
- Kolom "Penonton terbanyak" dan "Omzet" dsb. diisi manual oleh PIC; integrasi API platform masuk fase berikutnya (lihat PRD bagian 4.2).

=== VERSI 6 — REVISI EVALUASI ATASAN ===

Alur
- Masuk dari halaman Up Society (tombol "Buka Dashboard PIC") atau langsung #/peran.
- Login belum diaktifkan. Peran dipilih di halaman "Pilih peran" (#/peran):
  Direktur, Manajer Operasional, PIC Konten, PIC Live, PIC Desain, PIC KOL (urut jabatan, tanpa nama), dan Klien (pilih brand).
- Sesi peran disimpan di localStorage ('muda_session'). Tombol "Ganti peran" di dasbor untuk berpindah.

Dasbor
- Ringkasan: KPI konten dan live dipisah. Struktur tim PIC (urutan jabatan) dan unduh laporan berkala.
- Laporan Konten: segmen Video, Foto/Feed Instagram, Story. Metrik Views, Like, Comment, Share, Subscribe (Video), Engagement, dan Followers brand.
- Laporan Live: penonton, klik produk, pesanan, corong, dan daftar siaran. Terpisah dari laporan konten.
- Impor dan ekspor Excel untuk kedua laporan. Template Excel tersedia. Ekspor bisa dibaca ulang oleh impor.
- Laporan berkala: satu file Excel dengan sheet Ringkasan, Laporan Konten, Laporan Live, KOL, dan Followers.
- Filter periode: Keseluruhan, 3 bulan terakhir, 6 bulan terakhir. Filter brand untuk PIC.
- KOL per produk, Cakupan Portofolio (analisis unggahan asli tetap dipertahankan), Risiko & Insiden, Riwayat.
- Kalender Posting (hanya Manajer Operasional): tampilan bulan, seret dan lepas (drag and drop), serta kolom tanggal sebagai alternatif tanpa mouse.

Hak akses (lihat TP_CAPS di js/tp-data.js)
- Manajer Operasional: semua input, risiko, kalender, insiden.
- PIC Konten: laporan konten dan followers. PIC Live: laporan live dan insiden. PIC KOL: KOL.
- PIC Desain dan Direktur: hanya melihat.
- Klien: hanya brand sendiri, menulis target dan arahan, menyetujui dan mengunci laporan.

Dihapus
- Omzet dan GMV dihapus dari dasbor dan dari analisis Performa Brand dan Live Talent.
  Pada Live Talent, GMV diganti Pesanan per sesi.
- Templat Excel performa dan live dan contoh PDF sudah diperbarui tanpa kolom omzet/GMV.
- Akun PIC bernama dihapus dari data.js (PIC_ACCOUNTS sekarang kosong).

Catatan teknis
- Ekspor dan impor memakai js/vendor/xlsx.full.min.js (dimuat saat dibutuhkan).
- Data Juni sampai November 2026 dibuat sebagai contoh dan disimpan di browser. Bukan data nyata.
- Laporan berkala terjadwal otomatis (mis. setiap Senin) membutuhkan backend dan belum termasuk prototipe ini.

=== VERSI 7 — TAMPILAN SIDEBAR & ASISTEN BANTUAN ===

Tampilan dasbor (mengikuti referensi screenshot, warna biru)
- Sidebar gelap dengan menu: Menu utama (Dashboard, Laporan Konten, Laporan Live), Analisis (KOL, Cakupan Portofolio, Kalender Posting), Pengawasan (Risiko & Insiden, Riwayat).
- Tiga kartu statistik biru: Laporan Konten, Laporan Live, dan Menunggu persetujuan. Ketuk kartu untuk membuka halamannya.
- Tabel dengan tombol bertulisan: Lihat (detail saja), Ubah, Hapus, Arahan, Setujui & kunci, Diskusi. Ada pagination di bawah.
- Laporan Konten: segmen Video, Foto/Feed Instagram, Story. Grafik followers dan grafik live disembunyikan di "Lihat grafik" agar layar tidak padat.
- Menu seluler: tombol Menu membuka sidebar.
- Tombol Ukuran tulisan (A / A+) dan Batalkan / Ulangi di kanan atas.

Asisten bantuan (tombol Bantuan di kanan bawah)
- Panduan: alur kerja sesuai jabatan + "Mulai panduan interaktif" yang menyorot tombol satu per satu.
- Arti tombol: penjelasan setiap tombol, hanya yang tersedia untuk jabatan itu.
- Tanya: tanya-jawab sederhana berbasis kata kunci.
- Bagikan: cara membagikan situs (hosting), tombol Salin tautan, Kirim via WhatsApp, dan Salin panduan.

Catatan
- File baru: js/tp-ui.js (tampilan & asisten). Logika data tetap di js/tp.js dan js/tp-data.js.
- Data tetap tersimpan di browser masing-masing. Untuk berbagi data sungguhan dibutuhkan backend.

=== VERSI 8 — KOL RINGKAS & SLIDE ===
- Perbandingan reach kreator: tampil 5 teratas (nama asli + @akun). Tombol "Tampilkan semua" untuk melihat sisanya.
- Rincian kampanye dalam slide: satu kampanye per layar, tombol Sebelumnya/Berikutnya.
- Filter rincian: Status (Terkunci / Proses rekap), Prioritas, dan Kreator. Filter produk ada di atas.
- Data KOL punya field "Nama asli kreator" dan "Akun kreator (@)".

=== VERSI 9 — CETAK INVOICE, ASET DESAIN, VIDEO, TEMPLATE, KALKULATOR ===
- Cetak invoice laporan: tombol "Cetak invoice" di setiap dashboard PIC. Pilihan 1, 3, atau 6 bulan terakhir.
  Direktur juga bisa memilih jabatan (satu PIC atau semua PIC) dan periode "Keseluruhan".
- Aset Desain (PIC Desain): daftar reels, post, story, dan carousel dengan gambar dummy dan ikon views, suka, komentar, bagikan.
- Analisis Video (PIC Konten): daftar video dengan engagement dan catatan analisis dibanding rata-rata.
- Template Dokumen (Manajer Operasional): surat perjanjian kerja sama, izin jeda platform,
  berita acara persetujuan laporan, dan permohonan persetujuan klaim produk. Isi kolom, lalu cetak.
- Kalkulator Analisis (Manajer & Direktur): pola langkah 1-3 dan hasil langsung, terinspirasi dari
  kalkulator HPP. Menghitung harga minimum, laba, CPM, CPC, dan batas diskon aman.
- Gambar dummy memakai placeholder dari picsum.photos. Ganti dengan gambar sungguhan bila diperlukan.
- Catatan: kunci data berubah ke muda_tp_v5. Data demo di browser lama akan dibuat ulang.


=== VERSI 10 — REVISI SEJAK EVALUASI (Muda Center, dasbor ringkas) ===
Header
- Nama di header diganti menjadi "Muda Center". Footer tetap "muda group".

Daftar / Masuk (#/peran)
- Halaman pertama berisi 4 anak perusahaan: Upsociety, Econ, Beerdy, Mipomedia (data di TP_SUBS, js/tp-data.js).
- Hanya Upsociety yang aktif (menuju #/peran/upsociety, daftar peran). Tiga lainnya hanya efek hover.
- Deskripsi tiga anak perusahaan lain dan Econ/Beerdy/Mipomedia adalah contoh singkat: ganti di TP_SUBS.
- Pilihan ukuran tulisan (A / A+) dihapus dari halaman peran.

Dasbor
- Beranda hanya berisi kartu ringkasan. Detail laporan ada di halamannya sendiri (menu kiri).
- Bagian "Struktur tim PIC" dihapus.
- Setiap jabatan punya bagian sendiri: "Fokus saya" (daftar tugas pribadi, disimpan di browser),
  ringkasan khusus jabatan, dan pintasan ke halaman terkait.
- Direktur dan Manajer Operasional melihat ringkasan yang sama. Rincian kampanye KOL tampil sebagai
  3 kartu preview yang bergeser dari kanan ke kiri (panah dan titik bisa diklik).
- Manajer Operasional kini melihat semua data (sesuai peran input di versi 6); hak ubah tetap diatur TP_CAPS.
- Jadwal posting sudah menyatu dengan Kalender Posting.
- Kalkulator Analisis dihapus seluruhnya (menu, panel, dan penanganan input).

Tampilan
- Palet diganti ke indigo, teal, dan ungu dengan kartu transparan (efek kaca). Kartu biru lama dihapus.
- Pemisah antarpesan pada diskusi.
- Halaman Risiko & Insiden dirapikan: status akun, batas klaim, lalu tiket insiden.

PIC KOL
- Daftar semua kreator dalam satu panel yang bisa digulir, bukan dropdown panjang.
- Kolom pencarian kreator/produk menggantikan dropdown kreator.

Ikon
- Ikon yang sebelumnya tidak ada di js/icons.js (Clock, ShieldCheck, Check, Lock, dll.) ditambahkan.

=== VERSI 10.1 — CETAK INVOICE ===
- Cetak invoice kini berupa panel dua kolom: pengaturan di kiri, pratinjau A4 di kanan.
  Pratinjau langsung berubah saat jabatan, periode, bagian, nama penandatangan, atau catatan diubah.
- Pilihan bagian yang dicetak (centang), nama penandatangan, dan catatan opsional.
- Dokumen invoice dirapikan: ringkasan angka per bagian, tabel bergaris tipis, dan blok tanda tangan.
- Cetak memakai tombol browser (Simpan sebagai PDF untuk menyimpan berkas).
