# VYROX WATCH — Blueprint Layout & Konten (Section-by-Section)

Dokumen ini memetakan seluruh struktur dari `Vyrox.docx` ke dalam tata letak (*layout*) web modern yang unik dan terstruktur.

---

## 00. HEADER / NAVIGATION BAR
- **Posisi:** Fixed Top (`height: 72px`), transparan di awal, berubah menjadi `#08080A/85` + *backdrop blur* saat di-scroll.
- **Kiri:** Logo teks `VYROX` (Serif, tracking lebar `0.25em`, ukuran `1.25rem`).
- **Tengah (Desktop):** `HOME` | `OUR STORY` | `COLLECTION` | `BEST SELLERS` | `OUR DETAILS` | `CONTACT` (Font `JetBrains Mono`, `11px`, uppercase).
- **Kanan:** Tombol kecil `SHOP NOW` (border hairline gold) + tombol Hamburger Menu (khusus Mobile).

---

## 01. HOME / HERO SECTION (`#home`)
- **Layout:** Asymmetric Split / Editorial Full-Bleed (`min-height: 100vh`).
- **Visual:** Foto `j7.jpeg` (All-black chronograph di atas batu gelap) ditempatkan dominan di sisi kanan/latar dengan efek *vignette* gelap yang menyatu ke sisi kiri.
- **Konten (Kiri):**
  - *Eyebrow tag:* `01 — EST. MODERN HOROLOGY` (Mono, Champagne Gold)
  - *Headline (H1):* **TIME DEFINES YOUR STYLE.**
  - *Subheadline:* *"More than just a watch. A statement of your style."*
  - *Deskripsi:* Temukan jam tangan yang melengkapi setiap aktivitas dan penampilan Anda.
  - *CTA Group:*
    1. Primary Button: `EXPLORE COLLECTION` (scroll ke `#collection`)
    2. Secondary Button: `SHOP NOW` (scroll ke `#best-sellers`)

---

## 02. OUR STORY / BRAND STORY (`#our-story`)
- **Layout:** Editorial 2-Kolom (5 kolom teks di kiri, 7 kolom foto di kanan dengan garis pemisah vertikal tipis).
- **Visual:** Foto `j6.jpeg` (jam silver minimalis di atas bidang arsitektural putih) untuk menciptakan kontras visual yang segar.
- **Konten:**
  - *Section Index:* `02 / OUR STORY`
  - *Judul:* **MORE THAN JUST A WATCH.**
  - *Paragraf:* VYROX hadir untuk menghadirkan jam tangan dengan desain modern, nyaman digunakan, dan mudah dipadukan dengan berbagai gaya. Setiap koleksi dirancang untuk menemani aktivitas sehari-hari sekaligus menjadi bagian dari identitas pemakainya.
  - *Highlight Angka Kecil (Bottom Strip):* `18–35 TARGET AUDIENCE` | `4 SIGNATURE SERIES` | `ACCESSIBLE LUXURY`

---

## 03. OUR COLLECTION (`#collection`)
- **Layout:** Grid Editorial 4 Kolom (Desktop) / Horizontal Scroll atau 2x2 (Mobile) dengan rasio kartu tinggi (`aspect-[3/4]`). Saat di-*hover*, gambar melakukan *zoom* halus dan muncul garis bawah warna emas.
- **Section Header:** `03 / OUR COLLECTION` — *"Curated for every facet of your day."*
- **4 Kartu Koleksi:**
  1. **CLASSIC COLLECTION** — Desain formal dan timeless. *(Foto: `j2.jpeg`)*
  2. **SPORT COLLECTION** — Tampilan sporty untuk aktivitas dinamis. *(Foto: `j7.jpeg`)*
  3. **ELEGANCE COLLECTION** — Desain ramping dan elegan. *(Foto: `j3.jpeg`)*
  4. **MINIMAL COLLECTION** — Desain sederhana untuk penggunaan sehari-hari. *(Foto: `j4.jpeg`)*

---

## 04. BEST SELLERS (`#best-sellers`)
- **Layout:** Grid 4 Kolom presisi dengan *hairline border* di sekeliling kartu.
- **Section Header:** `04 / BEST SELLERS` — *"Most Coveted Timepieces."*
- **4 Produk Unggulan:**
  1. **CLASSIC V01** — `Rp249.000` *(Foto: `j2.jpeg`)* — Tombol: `VIEW PRODUCT`
  2. **SPORT X02** — `Rp279.000` *(Foto: `j1.jpeg` dalam frame `#F4F3EF`)* — Tombol: `VIEW PRODUCT`
  3. **ELEGANCE W03** — `Rp229.000` *(Foto: `j3.jpeg` dalam frame `#F4F3EF`)* — Tombol: `VIEW PRODUCT`
  4. **MINIMAL V04** — `Rp239.000` *(Foto: `j4.jpeg` dalam frame `#F4F3EF`)* — Tombol: `VIEW PRODUCT`
- **Interaksi:** Klik `VIEW PRODUCT` membuka **Product Detail Modal** berisi spesifikasi, status stok, dan tombol `ORDER VIA WHATSAPP`.

---

## 05. THE DETAILS (`#our-details`)
- **Layout:** Bento / Specification Sheet ala katalog jam tangan Swiss (kiri: judul besar & foto makro; kanan: daftar spesifikasi dalam format *accordion* atau tabel berbaris tipis).
- **Section Header:** `05 / THE DETAILS` — **THE ART OF TIMEPIECES.**
- **Daftar Detail (Transparan & Informatif):**
  - **Material Casing & Strap:** Alloy / Stainless Steel pilihan dengan strap Mesh, Steel Link, atau Silicone Sport.
  - **Jenis Mesin:** Presisi Quartz Movement (hemat daya & akurat).
  - **Ukuran Diameter:** Proporsional (36mm – 44mm) menyesuaikan pergelangan pria & wanita.
  - **Jenis Kaca:** Mineral Glass jernih tahan goresan ringan.
  - **Pilihan Warna:** Obsidian Black, Brushed Silver, Rose Gold, & Classic White Dial.
  - **Cara Perawatan & Garansi:** Hindari paparan bahan kimia langsung; dilengkapi garansi mesin (sesuai ketentuan pemasok).
  - *Catatan Kecil:* Informasi spesifikasi akhir, ketersediaan stok, metode pembayaran, pengiriman, dan kebijakan retur disesuaikan secara transparan pada saat pemesanan.

---

## 06. BEHIND THE COLLECTION
- **Layout:** 4 Langkah Horizontal (Timeline berangka besar `01`, `02`, `03`, `04` dengan font Serif warna emas pudar).
- **Section Header:** `06 / BEHIND THE COLLECTION` — *"Our Commitment to Quality."*
- **4 Tahapan Pelayanan:**
  1. `01` **Product Selection** — Memilih produk terbaik secara selektif dari pemasok terpercaya.
  2. `02` **Quality Check** — Memeriksa kondisi fisik, ketepatan jarum, dan fungsi produk secara menyeluruh.
  3. `03` **Packaging** — Mengemas produk dengan rapi dan aman agar siap dijadikan koleksi maupun hadiah.
  4. `04` **Shipping** — Mengirim pesanan kepada pelanggan dengan cepat dan terpantau.

---

## 07. SPECIAL OFFER (`#special-offer`)
- **Layout:** Full-width Banner kontras tinggi (latar `#121215` dengan border atas & bawah warna emas tipis). Sisi kiri menampilkan komposisi dua jam tangan (`j4.jpeg` & `j5.jpeg` berdampingan), sisi kanan menampilkan penawaran.
- **Konten:**
  - *Tag:* `07 / SPECIAL OFFER — LIMITED BUNDLE`
  - *Judul:* **MAKE TIME TOGETHER.**
  - *Deskripsi:* Dapatkan **Couple Watch Bundle** untuk dua jam tangan pilihan Anda. Tersedia pilihan *exclusive gift packaging* untuk momen spesial bersama pasangan.
  - *Harga:* **`Rp449.000`** *(untuk 2 jam tangan — harga & isi paket menyesuaikan ketersediaan stok)*
  - *Tombol:* `CLAIM YOUR OFFER`

---

## 08. CONTACT VYROX & FOOTER (`#contact`)
- **Layout:** Clean Minimalist Footer 2-Baris.
- **Baris Atas (Kontak):**
  - *Judul:* `08 / CONTACT VYROX` — *"Start a conversation with our team."*
  - **Instagram:** `@vyrox.watch`
  - **WhatsApp:** `[Masukkan Nomor Bisnis]`
  - **Email:** `[Masukkan Email Bisnis]`
  - **Lokasi:** `[Masukkan Alamat Toko / Titik Operasional]`
- **Baris Bawah (Copyright & Disclaimer):**
  - Kiri: `© 2026 VYROX WATCH. TIME DEFINES YOUR STYLE.`
  - Kanan: `Metode Pembayaran • Pengiriman • Kebijakan Retur` (teks informatif singkat).