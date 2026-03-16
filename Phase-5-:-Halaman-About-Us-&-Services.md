# Phase 5: Halaman About Us & Services

## Overview

Phase ini membangun dua halaman utama GriviLabs: About Us dan Services. Semua section menggunakan pattern desain yang konsisten dengan Phase 4 — background alternating, animasi scroll reveal dengan Motion.dev, dan struktur container yang seragam.

---

## Library Baru

Tidak ada library baru di phase ini. Semua dependensi sudah tersedia dari phase sebelumnya:

- **motion** — Animasi scroll reveal dan fade-in
- **react-icons** — Ikon untuk nilai perusahaan dan tab paket layanan

---

## Struktur File Baru

    src/
    └── pages/
        ├── About.tsx
        └── Services.tsx

---

## Design Pattern

Seluruh section di kedua halaman mengikuti pattern yang sama dengan halaman Home:

| Aturan | Nilai |
|--------|-------|
| Container | `max-w-7xl mx-auto px-6 lg:px-8` |
| Section padding | `py-24` |
| Background section ganjil | `bg-[#0d1117]` |
| Background section genap | `bg-[#161b22]` |
| Card style | `rounded-xl border border-white/10` |
| Card bg di atas #0d1117 | `bg-[#161b22]` |
| Card bg di atas #161b22 | `bg-[#0d1117]` |
| Animasi | `initial/whileInView` inline, `viewport={{ once: true }}` |

---

## Halaman About Us

### Urutan Section

| Urutan | Section | Background |
|--------|---------|------------|
| 1 | Hero | `#0d1117` |
| 2 | Our Story + Timeline | `#161b22` |
| 3 | Misi & Visi | `#0d1117` |
| 4 | Nilai Perusahaan | `#161b22` |
| 5 | Tim Founders | `#0d1117` |
| 6 | CTA | `#161b22` |

### Hero

- Headline: "Kami Bukan / Sekedar Vendor."
- Subheadline: Kami adalah mitra bisnis yang tidak datang untuk sekadar menyelesaikan pesanan. Setiap project yang kami pegang adalah tanggung jawab penuh dari arsitektur kode sampai pertumbuhan bisnis kamu jangka panjang.
- Glow background effect: div bulat `blur(140px)` opacity 5%

### Our Story + Timeline

Layout dua kolom: judul di kiri, tiga paragraf founding story di kanan.

Timeline di bawahnya berisi 3 milestone dalam grid:

| Tahun | Judul | Keterangan |
|-------|-------|------------|
| Feb 2026 | Studio Didirikan | GriviLabs resmi berdiri sebagai independent tech studio |
| Mar 2026 | Portofolio Pertama | Project company profile pertama raih PageSpeed 95+ |
| 2026+ | Tujuan Akhir | Membangun sistem perusahaan mandiri dengan tim sendiri |

### Misi & Visi

Dua kartu berdampingan:
- **Misi** — border dan background hijau muted: "Demokratisasi Aset Digital"
- **Visi** — border dan background putih muted: "Studio Mandiri Kelas Dunia"

### Nilai Perusahaan

Grid 2x2, menggunakan ikon yang sama dengan `KeyAdvantages` di halaman Home:

| Tag | Judul | Ikon | Package |
|-----|-------|------|---------|
| Prinsip #01 | Anti-WordPress | `VscCode` | react-icons/vsc |
| Prinsip #02 | Speed is Money | `MdOutlineSpeed` | react-icons/md |
| Prinsip #03 | Scalable Architecture | `TbStack2` | react-icons/tb |
| Prinsip #04 | Transparansi & Edukasi | `MdHandshake` | react-icons/md |

### Tim Founders

Grid 2 kolom, masing-masing kartu berisi avatar inisial + nama + role + bio singkat.

| Inisial | Nama | Role |
|---------|------|------|
| AZ | Aliyu Zikrullah | Tech Lead & Fullstack Developer |
| BP | Bagus Pratama | Creative Lead & UI/UX Designer |

**Catatan:** Avatar menggunakan inisial nama dengan background `bg-[#2ad882]/10` dan border `border-[#2ad882]/30`. Slot ini siap diganti foto asli kapan saja.

---

## Halaman Services

### Urutan Section

| Urutan | Section | Background |
|--------|---------|------------|
| 1 | Hero | `#0d1117` |
| 2 | Pricing Tabs + Cards | `#161b22` |
| 3 | Testimonials | `#0d1117` |
| 4 | CTA | `#161b22` |

### Hero

- Headline: "Investasi, / Bukan Biaya."
- Subheadline: Semua paket sudah mencakup domain dan hosting untuk tahun pertama. Tidak ada biaya tersembunyi. Tidak ada template pasaran.

### Pricing Tabs + Cards

Tab selector berisi 5 paket. Klik tab untuk switch konten pricing cards.

| ID Tab | Label | Short Label | Ikon |
|--------|-------|-------------|------|
| hook | The Hook | Landing Page | `BsLightningCharge` |
| storefront | Digital Storefront | Company Profile | `MdStorefront` |
| engine | The Engine | Web App / E-Commerce | `TbEngine` |
| rescue | Digital Rescue | Rescue & Revamp | `TbLifebuoy` |
| guardian | Digital Guardian | Retainer | `MdOutlineSupport` |

**Detail tiap paket:**

**The Hook** — 3 tier dalam grid 3 kolom:

| Tier | Harga | Badge |
|------|-------|-------|
| Starter | Rp 1.300.000 | — |
| Standard | Rp 1.700.000 | Paling Diminati |
| Pro | Rp 2.300.000 | — |

**Digital Storefront** — 3 tier dalam grid 3 kolom:

| Tier | Harga | Badge |
|------|-------|-------|
| Essential | Rp 3.500.000 | — |
| Growth | Rp 4.500.000 | Best Choice |
| Premium | Rp 6.000.000 | — |

**The Engine** — 3 tier dalam grid 3 kolom:

| Tier | Harga | Badge |
|------|-------|-------|
| Starter | Rp 10.000.000 | — |
| Business | Rp 15.000.000 | Most Popular |
| Enterprise | Custom | — |

**Digital Rescue & Revamp** — single card, harga menyesuaikan scope.

**Digital Guardian** — single card, Rp 500.000 – 1.000.000 / bulan.

**Catatan skema pembayaran** ditampilkan di bawah pricing cards:
> Semua paket menggunakan skema 3 termin (40% – 30% – 30%). Development dimulai setelah DP diterima dan minimal 50% aset dari klien diserahkan. Garansi bug fixing 30 hari setelah Go-Live.

### Testimonials

3 kartu dalam grid 3 kolom. Setiap kartu menampilkan badge nama paket di atas quote.

| Nama | Role | Paket |
|------|------|-------|
| Ahmad Fauzan | Owner, Toko Batik Sejati | Digital Storefront |
| Dewi Anggraini | CEO, Skincare Organik ID | The Engine |
| Rendi Kusuma | Founder, F&B Brand Bandung | Digital Rescue |

---

## Catatan Teknis

**TypeScript error `variants`:**
Error `ts(2322)` pada prop `variants` di Motion muncul karena perbedaan tipe antara object variants custom dan tipe bawaan Motion. Error ini tidak mempengaruhi tampilan atau fungsionalitas, website tetap berjalan normal. Solusi: gunakan inline animation props (`initial`, `whileInView`, `animate`) tanpa custom variants object terpisah.

**Background setelah hapus section:**
Jika ada section yang dihapus di tengah halaman, periksa kembali urutan background alternating agar tidak ada dua section dengan background yang sama bersebelahan. Cukup ganti nilai `bg-[#0d1117]` atau `bg-[#161b22]` di section yang terpengaruh.