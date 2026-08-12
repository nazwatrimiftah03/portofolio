# Portofolio — Nazwa Tri Miftah Siregar

Website portofolio statis (HTML/CSS/JS polos, tanpa framework) — siap di-deploy ke Vercel.

## Struktur folder

```
nazwa-portfolio/
├── index.html          # seluruh isi/teks website
├── style.css           # tampilan & warna
├── script.js           # animasi kecil (menu mobile, scroll reveal)
└── assets/
    ├── hero.jpg         # foto besar di halaman awal
    ├── about.jpg        # foto di bagian "Tentang Saya"
    ├── org-1.jpg .. org-3.jpg   # foto 3 pengalaman organisasi
    └── certificates/
        └── cert-1.jpg .. cert-6.jpg   # foto-foto sertifikat
```

Semua gambar di atas masih **placeholder** — ganti dengan fotomu sendiri
(nama file harus sama persis, atau ubah juga path-nya di `index.html`).

## Cara edit isi website

- **Ganti teks**: buka `index.html`, cari teksnya (mis. cari kata "Tentang Saya"), edit langsung.
- **Ganti foto**: masukkan file JPG/PNG ke folder `assets/`, samakan nama filenya dengan yang lama (atau ubah `src="assets/....jpg"` di `index.html`).
- **Tambah sertifikat baru**: copy satu blok berikut di dalam `<div class="cert__grid">` lalu ganti nomor & nama filenya:
  ```html
  <div class="cert-card"><img src="assets/certificates/cert-7.jpg" alt="Sertifikat 7" loading="lazy"></div>
  ```
- **Tambah pengalaman organisasi baru**: copy satu blok `<article class="org-card">...</article>` di dalam `<div class="org__grid">`.
- **Ganti warna**: buka `style.css`, ubah nilai di bagian paling atas (`:root { ... }`), misalnya `--teal-deep`, `--blush`, dll.

## Menjalankan di komputer sendiri (opsional, sebelum di-deploy)

Karena ini web statis, cukup buka `index.html` langsung di browser.
Atau, kalau punya Python:
```
python3 -m http.server 8000
```
lalu buka `http://localhost:8000` di browser.

## Deploy ke Vercel

Lihat langkah lengkap di pesan chat / panduan yang menyertai proyek ini.
