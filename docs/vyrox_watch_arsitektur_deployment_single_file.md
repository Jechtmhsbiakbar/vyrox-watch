# VYROX WATCH — Arsitektur Teknis Single-File (Wix Embed HTML & GitHub Pages)

## 1. Strategi Single-File Mandiri (Zero External Local Files)
Agar hasil kerja dari **Antigravity** bisa langsung disalin-tempel (*copy-paste*) ke elemen **Embed HTML di Wix.com** tanpa kehilangan styling, script, atau rusak karena *iframe sandbox*, seluruh website dibangun dalam **1 file HTML tunggal (`index.html`)**.

### Tech Stack Single-File:
- **Core:** 100% Semantic HTML5 dalam satu file `index.html`.
- **Styling:** Seluruh CSS ditulis di dalam tag `<style>` (menggunakan CSS Variables untuk palet Obsidian/Charcoal/Champagne Gold, *film grain*, dan layout responsif) + Google Fonts CDN (`Cormorant Garamond`, `Plus Jakarta Sans`, `JetBrains Mono`).
- **Interaktivitas:** Seluruh Vanilla JavaScript (ES6+) ditulis di dalam tag `<script>` sebelum `</body>`. Tanpa *framework* atau *build-step*.
- **Ikon:** Inline SVG langsung di dalam HTML agar tidak bergantung pada *library* ikon eksternal yang bisa diblokir oleh Wix.

---

## 2. Struktur Proyek (Di Antigravity)
Sangat ringkas — hanya satu file kode utama untuk website:

```text
vyrox-watch/
├── index.html          # SATU-SATUNYA file kode website (HTML + CSS + JS)
└── docs/
    ├── design.md
    ├── arsitektur.md
    ├── agent.md
    └── layout.md
```

---

## 3. Konfigurasi Aset Gambar & Kontak Terpusat (`VYROX_CONFIG`)
Karena **Wix Embed HTML** tidak bisa membaca folder gambar lokal (`assets/images/...`), semua jalur gambar dan kontak wajib dikumpulkan di satu objek JavaScript di bagian paling atas tag `<script>`:

```javascript
const VYROX_CONFIG = {
  whatsapp: "628XXXXXXXXXX", // Ganti dengan nomor bisnis
  instagram: "@vyrox.watch",
  email: "hello@vyroxwatch.com",
  location: "[Masukkan Alamat / Titik Operasional]",
  images: {
    heroSport: "https://URL-WIX-MEDIA-ANDA/j7.jpg",    // j7.jpeg (cropped)
    classicV01: "https://URL-WIX-MEDIA-ANDA/j2.jpg",   // j2.jpeg (cropped)
    sportX02: "https://URL-WIX-MEDIA-ANDA/j1.jpg",     // j1.jpeg (cropped)
    eleganceW03: "https://URL-WIX-MEDIA-ANDA/j3.jpg",  // j3.jpeg (cropped)
    minimalV04: "https://URL-WIX-MEDIA-ANDA/j4.jpg",   // j4.jpeg (cropped)
    couplePair: "https://URL-WIX-MEDIA-ANDA/j5.jpg",   // j5.jpeg (cropped)
    storyMinimal: "https://URL-WIX-MEDIA-ANDA/j6.jpg"  // j6.jpeg (cropped)
  }
};
```
*Keuntungan:* Anda cukup mengganti 7 tautan gambar (hasil unggah dari **Wix Media Manager**) di satu tempat saja, dan seluruh tampilan website otomatis terbarui.

---

## 4. Aturan Kompatibilitas Iframe Wix.com
1. **Navigasi Internal:** Gunakan JavaScript `element.scrollIntoView({ behavior: 'smooth' })` untuk tombol menu (`HOME`, `OUR STORY`, dll.) agar tidak memicu *reload* atau lompatan aneh di dalam *iframe* Wix.
2. **Tautan Eksternal:** Semua link ke WhatsApp, Instagram, dan Email wajib memakai `target="_blank" rel="noopener noreferrer"` agar tidak terblokir oleh kebijakan *iframe*.
3. **Tanpa `localStorage`:** Simpan semua state (modal produk, menu mobile) di variabel memori JS agar tidak memunculkan *security error* di *sandbox* Wix.
4. **Fallback GitHub Pages:** File `index.html` yang sama persis ini juga bisa langsung di-push ke repository GitHub dan diaktifkan di **GitHub Pages** tanpa perubahan kode apa pun.