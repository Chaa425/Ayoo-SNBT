# Ayo SNBT
Situs statis, tanpa backend, tanpa API key.

    index.html          kerangka halaman
    assets/style.css    tampilan
    assets/app.js       kuis, flashcard, rekap, target, mini game, dll.
    assets/konten.js    materi dan soal sulit (tambah konten di sini)
    assets/soal2.js     soal tambahan
    assets/fitur.js     dashboard, jadwal, berita, halaman materi
    berita.json         pengumuman (edit untuk memperbarui)
    vercel.json

## Menjalankan
Klik dua kali index.html. Agar berita tampil, jalankan server lokal: `npx serve .`

## Deploy ke Vercel
1. Unggah isi folder ke repositori GitHub.
2. vercel.com > Add New > Project > Import. Preset: Other, tanpa build command.
3. Deploy.
Atau lewat terminal: `npx vercel --prod`

## Memperbarui
- Berita: tambah entri di berita.json (jenis, tanggal YYYY-MM-DD, judul, isi, sumber, url), lalu commit. Tidak otomatis.
- Jadwal: daftar JADWAL di assets/fitur.js.
- Soal: [subtes, soal, [benar, salah, salah, salah], langkah, trik, 0, "mudah|sedang|sulit"].

Riwayat dan target tersimpan di browser masing-masing perangkat.
