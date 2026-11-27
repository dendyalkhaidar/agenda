# Notepad Agenda Penting

Notepad agenda satu file (`index.html`), tanpa instalasi. Data tersimpan otomatis di browser, bisa di-backup menjadi file (.json), dikirim lewat WhatsApp, dan disimpan ke GitHub.

## Pasang di GitHub Pages
1. Buat repo baru di GitHub (misal `notepad-agenda`), lalu unggah `index.html` dan `README.md`.
2. Buka **Settings → Pages**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
3. Tunggu sekitar 1 menit. Alamatnya: `https://USERNAME.github.io/notepad-agenda/`

## Backup & muat kembali
- **💾 Simpan file backup**: menyimpan file `backup-agenda-….json` ke memori perangkat.
- **🟢 Kirim file ke WhatsApp**: membuka menu bagikan HP, pilih WhatsApp (file ikut terkirim sebagai lampiran).
- **📥 Muat backup dari file**: pilih file backup tadi, data digabung tanpa menimpa agenda yang lebih baru.

## Backup data ke GitHub
Siapkan repo **privat** terpisah khusus data (misal `agenda-data`), jangan pakai repo aplikasi yang publik.

1. Buka **GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Pilih hanya repo `agenda-data`, beri izin **Contents: Read and write**.
3. Di notepad, buka **🐙 Backup ke GitHub**, isi `username/agenda-data`, nama file, branch (`main`), dan token.
4. Tekan **Kirim ke GitHub** untuk backup, **Ambil dari GitHub** untuk memasukkan kembali ke notepad (data digabung, tidak menimpa).

Catatan keamanan: token disimpan di browser perangkat itu saja. Jangan isi token di perangkat umum, dan jangan bagikan token.

## Pasang sebagai aplikasi (ikon logo di layar utama)
Unggah **semua file** di folder ini ke repo (`index.html`, `manifest.json`, `sw.js`, `logo.svg`, dan semua `.png`), lalu buka alamat GitHub Pages lewat HTTPS.

- **Chrome Android:** menu ⋮ → **Instal aplikasi** (atau **Tambahkan ke layar utama**).
- **Chrome desktop:** klik ikon instal di kanan bilah alamat, atau menu ⋮ → **Transmisikan, simpan, dan bagikan → Instal halaman sebagai aplikasi**.
- **iPhone (Safari):** tombol Bagikan → **Tambah ke Layar Utama**.

Setelah terpasang, aplikasi tampil dengan logo sendiri, terbuka tanpa bilah alamat, dan tetap bisa dibuka tanpa internet.
