# TeknoKita – Blog Niche Teknologi Android

Blog statis berbasis HTML/CSS siap deploy di GitHub Pages dan monetisasi dengan Advertica atau ad network lain.

## Struktur
```
├── index.html       ← Halaman utama
├── artikel.html     ← Daftar artikel
├── tentang.html     ← Halaman tentang
├── privacy.html     ← Privacy policy (wajib untuk ad network)
├── ads.txt          ← Isi dengan baris dari Advertica publisher dashboard
└── assets/
    ├── style.css    ← Design system + styling
    └── main.js      ← Dark mode toggle + scroll reveal
```

## Deploy ke GitHub Pages
1. Buka repo ini di GitHub
2. Settings → Pages → Source: **Deploy from branch** → pilih branch `main`, folder `/ (root)`
3. Save → tunggu beberapa menit → web aktif di `https://hengkerzero.github.io/blog-niche`

## Pasang Advertica
1. Daftar publisher di https://publisher.advertica.com/signup/
2. Di dashboard, generate ad unit (Banner, Popunder, Native, dll.)
3. Copy kode tag yang diberikan
4. Tempel ke komentar `<!-- PASTE ADVERTICA AD TAG DI SINI -->` di file HTML
5. Isi `ads.txt` dengan baris yang diberikan Advertica
6. Commit & push → iklan tampil otomatis

## Niche
Tips Android, aplikasi, gadget, custom ROM, GPS, dan teknologi digital untuk pengguna Indonesia.
