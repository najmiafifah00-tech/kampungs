# 📚 UIN — Perpustakaan Digital

Aplikasi web perpustakaan digital sederhana berbasis HTML, CSS, dan JavaScript murni (vanilla). Menampilkan koleksi buku dengan fitur pencarian, filter kategori, dan toggle mode gelap/terang.

---

## ✨ Fitur

- **Tampilan Grid Buku** — Kartu buku responsif dengan efek hover animasi
- **Pencarian Real-time** — Filter buku berdasarkan judul atau penulis secara langsung
- **Filter Kategori** — Tampilkan buku berdasarkan genre (Fiksi, Fantasi, Romantis)
- **Rating Interaktif** — Klik pada rating bintang untuk memberikan penilaian
- **Mode Gelap / Terang** — Toggle antara dark mode dan light mode
- **Desain Responsif** — Layout menyesuaikan berbagai ukuran layar

---

## 🗂️ Struktur Proyek

```
uin/
└── index.html   # Satu file utama berisi HTML, CSS, dan JavaScript
```

---

## 🚀 Cara Menjalankan

Tidak diperlukan instalasi atau server khusus. Cukup buka file langsung di browser:

```bash
# Klik dua kali pada file, atau buka via browser
open index.html
```

Atau drag-and-drop file `index.html` ke jendela browser.

---

## 📖 Koleksi Buku (Default)

| Judul | Penulis | Kategori | Rating |
|---|---|---|---|
| Laskar Pelangi | Andrea Hirata | Fiksi | ⭐⭐⭐⭐⭐ |
| Bumi | Tere Liye | Fantasi | ⭐⭐⭐⭐ |
| Dilan 1990 | Pidi Baiq | Romantis | ⭐⭐⭐ |
| Negeri 5 Menara | Ahmad Fuadi | Fiksi | ⭐⭐⭐⭐⭐ |

---

## 🛠️ Teknologi

- **HTML5** — Struktur halaman
- **CSS3** — Styling, animasi, dan layout grid
- **JavaScript (Vanilla)** — Logika pencarian, filter, dan toggle mode
- **Unsplash** — Background image (via URL eksternal)

---

## ➕ Menambah Buku Baru

Tambahkan blok HTML berikut di dalam elemen `<div class="grid" id="grid">` pada `index.html`:

```html
<div class="card" data-cat="Kategori">
  <div class="cover">Judul Buku</div>
  <div class="info">
    <h4>Judul Buku</h4>
    <p>Nama Penulis</p>
    <div class="rating">⭐⭐⭐⭐</div>
  </div>
</div>
```

Ganti nilai `data-cat` dengan salah satu kategori yang tersedia: `Fiksi`, `Fantasi`, atau `Romantis`.

---

## ➕ Menambah Kategori Baru

1. Tambahkan tombol filter baru di sidebar:
   ```html
   <button onclick="filter('KategoriBaru')">KategoriBaru</button>
   ```
2. Gunakan `data-cat="KategoriBaru"` pada kartu buku yang sesuai.

---

## 📄 Lisensi

Proyek ini bersifat open dan bebas digunakan untuk keperluan edukasi.
