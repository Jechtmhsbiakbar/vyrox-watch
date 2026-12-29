# VYROX WATCH — Design System & Visual Direction

## 1. Filosofi Visual: "Editorial Horology" (Anti-Generic AI)
Untuk menghindari kesan website *template* atau hasil *generate* AI yang umum (seperti gradasi neon, kartu *glassmorphism* berlebihan, atau layout 3 kolom yang kaku), **VYROX WATCH** mengusung pendekatan **Modern Swiss Editorial & Quiet Luxury**.

- **Prinsip Utama:** Biarkan ruang kosong (*negative space*), tipografi kontras tinggi, dan garis tipis (*hairline borders*) yang berbicara.
- **Atmosfer:** Gelap, maskulin namun tetap inklusif (unisex), presisi seperti mekanisme jam tangan, dan terasa mahal meski harga produk terjangkau (Rp229.000 – Rp279.000).
- **Tekstur:** Gunakan *subtle noise/film grain* (opacity `0.03`) pada latar belakang gelap agar tidak terasa datar (*flat*).

---

## 2. Palet Warna (Color Tokens)
Gunakan warna emas secara **sangat terbatas** (hanya untuk aksen, garis tipis, atau status *hover*). Hindari warna kuning emas yang terlalu mencolok (`#FFD700`).

| Token | Hex | Kegunaan |
| :--- | :--- | :--- |
| `--bg-obsidian` | `#08080A` | Latar belakang utama (lebih dalam dan elegan dari hitam murni `#000`) |
| `--bg-charcoal` | `#121215` | Latar belakang *section* sekunder, kartu produk gelap, dan modal |
| `--bg-surface` | `#1A1A1F` | Permukaan elemen interaktif / *hover state* |
| `--bg-studio-light` | `#F4F3EF` | Latar belakang khusus untuk produk berlatar putih agar menyatu secara arsitektural |
| `--text-primary` | `#F4F3EF` | Teks utama (putih gading/alabaster agar nyaman di mata) |
| `--text-muted` | `#8E8E93` | Deskripsi, label sekunder, dan metadata |
| `--accent-champagne` | `#C8A97E` | Aksen emas sampanye (*muted gold*) untuk CTA utama, angka indeks, dan *border* aktif |
| `--border-hairline` | `rgba(244, 243, 239, 0.10)` | Garis pemisah antar *grid* dan *section* (1px solid) |

---

## 3. Tipografi (Typography System)
Perpaduan antara *Editorial Serif* yang berkelas, *Clean Sans-Serif* yang modern, dan *Monospace* untuk detail teknis jam tangan (harga, diameter, kode seri).

- **Display / Headline:** `Cormorant Garamond` atau `Instrument Serif` (Weight: 400, 500, Italic untuk penekanan kata tertentu).
  - *Hero H1:* `clamp(3.2rem, 8vw, 7.5rem)`, Line-height `0.95`, Letter-spacing `-0.03em`.
- **Body / UI:** `Plus Jakarta Sans` atau `Inter` (Weight: 300, 400, 500).
  - *Body:* `1rem` (16px), Line-height `1.65`.
- **Technical / Specs / Price:** `JetBrains Mono` atau `Space Mono` (Weight: 400).
  - *Usage:* `CLASSIC V01`, `RP 249.000`, `01 / 08`, `40MM CASE`. Letter-spacing `0.1em`, Uppercase.

---

## 4. Strategi Pengolahan Aset Foto Produk (`j1.jpeg` – `j7.jpeg`)
Berdasarkan 7 foto yang dilampirkan, terdapat dua jenis karakter foto: **Editorial Gelap** (`j2`, `j7`), **Editorial Terang** (`j6`), dan **Katalog Latar Putih** (`j1`, `j3`, `j4`, `j5`).

> **PENTING:** Semua foto saat ini memiliki *black letterbox bars* (garis hitam atas-bawah hasil *screenshot*). Wajib dilakukan **cropping (rasio 4:5 atau 1:1)** sebelum dimasukkan ke website.

### Pemetaan Foto ke Koleksi & Penanganan Visual:
1. **`j7.jpeg` (All-Black Chronograph di atas batu gelap):**
   - **Peran:** Foto utama **Hero Section** (sangat dramatis) & **Sport Collection**.
   - **Treatment:** Beri *radial gradient vignette* di pinggir foto agar menyatu sempurna (*seamless*) dengan `--bg-obsidian` (`#08080A`).
2. **`j2.jpeg` (Silver Steel Octagonal/Cushion, dial hitam di atas batu slate):**
   - **Peran:** **Classic Collection** & **Best Seller: CLASSIC V01 (Rp249.000)**.
   - **Treatment:** Cocok untuk kartu berlatar gelap dengan *border hairline* tipis.
3. **`j1.jpeg` (Black Sporty Chronograph, strap karet berlubang, latar putih):**
   - **Peran:** **Best Seller: SPORT X02 (Rp279.000)**.
   - **Treatment:** Jangan tempel mentah-mentah di atas hitam! Bungkus dalam *Editorial Frame* berwarna `--bg-studio-light` (`#F4F3EF`) dengan *padding* luas dan sudut tajam (`border-radius: 0px`), sehingga terlihat seperti pameran galeri.
4. **`j3.jpeg` & `j5.jpeg` (Rose Gold Mesh Strap, dial putih):**
   - **Peran:** **Elegance Collection**, **Best Seller: ELEGANCE W03 (Rp229.000)**, dan pasangan **Couple Watch Bundle**.
   - **Treatment:** Gunakan bingkai `--bg-studio-light` atau tambahkan efek *hover* zoom halus (`scale(1.04)`).
5. **`j4.jpeg` & `j6.jpeg` (Silver Mesh Strap, dial putih):**
   - **Peran:** `j6.jpeg` (flatlay arsitektural) sangat cocok untuk **Our Story** atau **Minimal Collection**. `j4.jpeg` untuk **Best Seller: MINIMAL V04 (Rp239.000)** dan pasangan **Couple Watch Bundle**.

---

## 5. Komponen UI & Micro-Interactions
- **Tombol (Buttons):**
  - *Primary:* Latar `--accent-champagne`, teks `#08080A`, sudut tajam (`0px`), *uppercase*, `JetBrains Mono`, *hover* bergeser menjadi warna `#F4F3EF`.
  - *Secondary (Ghost):* Transparan, *border* `1px solid rgba(244,243,239,0.3)`, teks putih, *hover* mengisi latar secara perlahan dari bawah ke atas.
- **Animasi Scroll:** Gunakan transisi lambat dan berat (*cinematic easing*: `cubic-bezier(0.16, 1, 0.3, 1)`), durasi `0.8s`. Hindari animasi *bounce* yang terkesan murahan.
- **Detail Unik:** Tambahkan garis indikator progres baca (*scroll progress bar*) setipis `2px` berwarna `--accent-champagne` di bagian paling atas layar.