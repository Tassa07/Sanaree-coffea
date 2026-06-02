# ☕ Sanareé Coffee — Website Documentation

## Struktur File

```
sanaree-coffee/
├── index.html          → Homepage (Hero, About, Menu Featured, Video, Testimonial, FAQ, Newsletter)
├── products.html       → Halaman Menu (12+ produk, filter kategori, search)
├── education.html      → Halaman Edukasi (4 artikel lengkap, sidebar, read more)
├── gallery.html        → Galeri (masonry photo, lightbox, video, filter kategori)
├── about.html          → Tentang Kami (timeline, visi misi, nilai, profil tim)
├── contact.html        → Kontak (form, maps, jam operasional, sosial media)
├── style.css           → Semua styling (CSS variables, responsive, dark mode)
├── script.js           → Semua interaksi JS
└── assets/
    └── logo.jpeg       → ⚠️ LETAKKAN LOGO DI SINI!
```

## ⚠️ PENTING: Setup Logo

1. Buat folder `assets/` di direktori yang sama dengan file HTML
2. Copy file logo yang Anda upload (WhatsApp_Image_2026-05-31...) ke folder tersebut
3. Rename menjadi `logo.jpeg`

**Jika logo tidak ditemukan**, website akan otomatis menampilkan placeholder teks "SC".

## 🎨 Kustomisasi Warna

Edit di `style.css` bagian `:root`:
```css
--cream:        #F5F0E8;   /* Background utama */
--coffee-dark:  #3D2B1F;   /* Cokelat tua */
--coffee-mid:   #6B4226;   /* Cokelat medium */
--gold:         #C4A35A;   /* Emas/aksen */
--sage:         #8A9E7E;   /* Hijau sage */
```

## 👥 Cara Edit Profil Tim (about.html)

Cari bagian `<!-- Leader / Ketua -->` di about.html:
```html
<div class="team-avatar-placeholder">A</div>
<div class="team-name">Nama Ketua</div>
<div class="team-role">Ketua Kelompok / CEO</div>
<div class="team-nim">NIM: 00000000001</div>
```
Ganti dengan nama, NIM, dan role anggota kelompok Anda.

**Untuk menambah foto**, ganti `team-avatar-placeholder` dengan:
```html
<img src="assets/nama-foto.jpg" class="team-avatar" alt="Nama" />
```

## 📱 Fitur Website

| Fitur | Keterangan |
|-------|-----------|
| ✅ Dark Mode | Toggle di navbar, tersimpan di localStorage |
| ✅ Loading Screen | Animasi loading saat halaman pertama dibuka |
| ✅ Scroll Reveal | Animasi elemen muncul saat di-scroll |
| ✅ Counter Animasi | Angka statistik animasi saat terlihat |
| ✅ Sticky Navbar | Navbar mengikuti scroll |
| ✅ Back to Top | Tombol scroll ke atas |
| ✅ Product Filter | Filter menu berdasarkan kategori |
| ✅ Search Menu | Pencarian real-time menu |
| ✅ Lightbox Gallery | Tampilan fullscreen foto galeri |
| ✅ Gallery Filter | Filter foto berdasarkan kategori |
| ✅ FAQ Accordion | Accordion pertanyaan & jawaban |
| ✅ Wishlist Toggle | Tombol hati pada produk |
| ✅ Newsletter Form | Form subscription dengan notifikasi |
| ✅ Contact Form | Form kontak dengan validasi |
| ✅ Artikel Detail | Read more dengan back navigation |
| ✅ Read Progress Bar | Progress bar membaca artikel |
| ✅ Responsive | Optimal di desktop, tablet, mobile |
| ✅ Google Maps Embed | Peta lokasi di halaman kontak |

## 🔧 Kustomisasi Kontak

Di semua file HTML, cari dan ganti:
- `+62 812-3456-7890` → nomor WhatsApp Anda
- `hello@sanaree.coffee` → email Anda
- `@sanaree.coffee` → username Instagram/TikTok/Facebook Anda
- `Jl. Kopi Nusantara No. 88, Karawang` → alamat Anda

## 🗺️ Kustomisasi Google Maps

Di `contact.html`, cari tag `<iframe>` dengan `maps.google.com/maps/embed?...` dan ganti koordinat:
```
!3d-6.321700000000004!2d107.31152385820312
```
Dengan koordinat lokasi Anda. Bisa didapat dari Google Maps → Share → Embed a map.

## 📦 CDN yang Digunakan

- **Bootstrap 5.3.3** — UI Framework
- **Bootstrap Icons 1.11.3** — Icon library
- **Google Fonts** — Playfair Display & Poppins
- **Unsplash** — Gambar placeholder (bisa diganti)

## 🚀 Cara Menjalankan

1. Download semua file ke satu folder
2. Letakkan logo di `assets/logo.jpeg`
3. Buka `index.html` dengan browser
4. Untuk deployment, upload semua file ke hosting (cPanel, Netlify, Vercel, dsb.)

---
**© 2025 Sanareé Coffee** | Premium Coffee Experience
