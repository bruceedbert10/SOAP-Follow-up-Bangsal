SOAP BANGSAL — aplikasi follow-up SOAP rawat inap (PWA)

A. PASANG DI GITHUB PAGES (sekali saja)
1. github.com -> New repository -> nama: SOAP-Bangsal -> Public -> Create.
2. Add file -> Upload files -> pilih SEMUA berkas di folder ini sekaligus (jangan dalam subfolder) -> Commit changes.
3. Settings -> Pages -> Source: Deploy from a branch -> Branch: main / (root) -> Save.
4. Tunggu 1-2 menit. Alamat aplikasi: https://bruceedbert10.github.io/SOAP-Bangsal/

B. INSTAL
- Android (Chrome): buka alamat di atas -> menu titik tiga -> Instal aplikasi / Tambahkan ke layar utama.
- Windows (Edge): ... -> Aplikasi -> Instal situs ini sebagai aplikasi -> centang pintasan desktop.
- Windows (Chrome): ikon instal di address bar, atau tombol "Pasang aplikasi" di aplikasi.

C. PERBARUI APLIKASI
Upload ulang SEMUA berkas di folder ini (timpa yang lama) -> Commit. Buka aplikasi 1-2 kali saat online.
Versi ini menambah berkas pembaca gambar: tesseract*.js, worker.min.js, eng.traineddata.gz, ind.traineddata.gz, qrcode.js, jsQR.js - wajib ikut diupload.

D. DATA
Data pasien dan gambar tersimpan HANYA di perangkat itu (tidak di GitHub, tidak di server).
Artifact Claude, aplikasi di HP, dan aplikasi di laptop punya data masing-masing.
Pindah/ganti perangkat: Atur -> Ekspor cadangan, lalu Atur -> Impor cadangan di perangkat baru.
Jangan pernah upload berkas cadangan (.json) ke GitHub.

E. IMPOR DARI SIMRS (di PC)
Win+Shift+S -> snip layar Khanza (hasil lab / pemeriksaan / obat) -> di aplikasi: Impor dari SIMRS -> Ctrl+V -> Baca & periksa -> cek kotak kuning -> Masukkan ke catatan.
Gambar dibaca di PC itu sendiri. Pertama kali butuh internet untuk mengunduh pembaca (~11 MB), setelah itu bisa offline.

F. PINDAH PC -> HP
PC: Kirim ke HP (QR berputar). HP (aplikasi terpasang): Terima -> izinkan kamera -> arahkan ke layar PC sampai 100%.
