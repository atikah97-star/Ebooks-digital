E-BOOK "SISA MAKANANKU, BUMIKU" — PAKET OFFLINE
================================================

CARA MEMBUKA
- Ekstrak zip, lalu buka index.html dengan browser (Chrome/Edge/Firefox, HP atau laptop).
- Tidak perlu internet. Semua teks, gambar (SVG), kuis, kalkulator, dan font sistem sudah ada di index.html.
- Progres baca, penanda, jawaban kuis, dan tulisan murid tersimpan di browser (localStorage).

STRUKTUR FOLDER
index.html
video/   <- taruh file video .mp4 di sini (nama harus sama persis)
img/     <- cadangan untuk foto tambahan (opsional)

DAFTAR FILE VIDEO YANG DIBACA E-BOOK
video/bab1a-jenis-sampah.mp4        Mengenal sampah organik & anorganik
video/bab1b-food-waste.mp4          Food waste: mengapa makanan terbuang
video/bab1c-dekomposisi.mp4         Proses dekomposisi oleh pengurai
video/bab1d-dampak.mp4              Dampak food waste terhadap bumi
video/bab2a-biogas-maggot.mp4       Sisa makanan jadi biogas & pakan maggot
video/bab2c-kompos.mp4              Cara membuat kompos dari sisa makanan
video/bab2f-ramah-lingkungan.mp4    Gaya hidup ramah lingkungan
video/bab4a-dokumenter.mp4          Dokumenter: sampah makanan & pemanasan global

Jika file belum ada, e-book menampilkan kartu pengganti + tombol "Tonton daring di YouTube".
Gunakan video milik sendiri atau yang berizin. Format disarankan: MP4 (H.264), 720p, < 50 MB/video.

MENGUBAH KONTEN
- Teks materi: cari <section class="page" id="..."> di index.html.
- Soal evaluasi: array QZ di bagian <script>.
- Glosarium: array GL di bagian <script>.
- Menambah foto: <img src="img/nama.jpg"> di dalam section mana pun.

DIBUNGKUS JADI APK (opsional): folder ini bisa langsung dipakai di WebView Android,
Capacitor, atau Cordova sebagai asset lokal.
