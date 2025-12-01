
LostSword - Art Batch / Team Editor (Enhanced) - README

Isi paket:
- index.html : file utama. Buka di browser untuk menjalankan editor.
- README.txt : file ini.

Fitur:
- Library karakter: upload gambar karakter atau tambahkan placeholder.
- Drag & drop karakter dari Library ke slot.
- Klik slot untuk mengedit gear, upload image khusus slot, atau menghapus karakter.
- Export PNG (kanvas) dan export strip (clone slot area dan export).
- Save / Download konfigurasi sebagai JSON.
- Load konfigurasi JSON untuk memulihkan session.
- Support paste image dari clipboard (paste ke halaman) -> otomatis menambahkan ke library.

Cara pakai lokal:
1. Ekstrak zip, buka index.html di browser modern (Chrome / Edge / Firefox).
2. Upload gambar karakter, drag ke slot, edit gear.
3. Klik Export PNG untuk mendownload hasil.

Cara deploy (GitHub Pages / Netlify):
- GitHub Pages:
  1. Buat repository baru di GitHub.
  2. Commit index.html (dan README) ke repo.
  3. Buka Settings -> Pages -> pilih branch main (root) -> Save.
  4. Tunggu beberapa menit, situs akan tersedia di https://<username>.github.io/<repo>/

- Netlify:
  1. Buka netlify.com dan login.
  2. Drag & drop folder berisi index.html ke area deploy (atau hubungkan repo).
  3. Publish.

Catatan:
- File ini adalah prototype sederhana (client-side). Semua gambar disimpan di memory/browser (data URL). Untuk penyimpanan permanen, perlu backend.
- Jika ingin fitur tambahan (multi-page export, cetak 4-up, simpan cloud, share link), beri tahu saya agar saya tambahkan.
