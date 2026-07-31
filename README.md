# Website Kelas IX-G — Esperogu × Spendugu

## Struktur folder
```
index.html
assets/
  video/hero-bg.mp4     -> video background hero (bisa diganti)
  img/hero-poster.jpg   -> gambar fallback selagi video loading (bisa diganti)
  img/logo.jpg          -> logo sekolah (dipakai di navbar, footer, favicon, OG image)
```

## Ganti background hero: video atau foto
Video sekarang jadi default. Kalau mau ganti ke foto saja:

1. Buka `index.html`, cari komentar `<!-- Background: video by default... -->` di bagian `<section class="hero">`.
2. Hapus blok `<div class="hero-bg">...</div>` yang isinya `<video>`.
3. Ganti dengan:
   ```html
   <div class="hero-bg">
     <img class="hero-bg-media" src="assets/img/hero-bg.jpg" alt="">
     <div class="hero-bg-overlay"></div>
   </div>
   ```
4. Taruh file foto di `assets/img/hero-bg.jpg`.

Kalau mau ganti video, cukup timpa file `assets/video/hero-bg.mp4` dengan video baru
(nama file sama), atau ubah path di tag `<source src="...">`.

## Deploy ke Vercel via GitHub
1. Push folder ini (index.html + assets/) ke repo GitHub baru.
2. Buka https://vercel.com -> New Project -> Import repo ini.
3. Framework preset: pilih "Other" (karena ini static HTML biasa, tanpa build step).
4. Deploy. Selesai — Vercel otomatis kasih domain `namaproyek.vercel.app`.

Setiap kali ganti isi `assets/` (foto/video baru) atau edit `index.html`, tinggal
commit + push ke GitHub, Vercel auto-redeploy.

## Kontak admin kelas
WhatsApp admin sudah terpasang di footer (`wa.me/6283151113777`).
