# Phase 4: Halaman Home

## Overview

Phase ini membangun halaman Home secara lengkap sebagai landing page utama GriviLabs. Semua section dirancang dengan animasi scroll reveal menggunakan Motion.dev, carousel testimonials menggunakan Embla Carousel, dan logo strip dengan marquee otomatis.

---

## Library Baru

- **motion** — Animasi scroll reveal, fade-in, count-up, dan stagger effect
- **embla-carousel-react** — Carousel testimonials dengan navigasi panah

Install via terminal:

    npm install motion
    npm install embla-carousel-react

---

## Struktur File Baru

    src/
    ├── data/
    │   └── homeData.ts
    ├── assets/
    │   └── logo/
    │       ├── logo-agro.webp
    │       ├── logo-beautybar.webp
    │       ├── logo-butik.webp
    │       ├── logo-catering.webp
    │       ├── logo-coffee.webp
    │       ├── logo-florist.webp
    │       ├── logo-klinik.webp
    │       ├── logo-padang.webp
    │       ├── logo-padimas.webp
    │       └── logo-techgear.webp
    ├── components/
    │   └── sections/
    │       ├── HeroSection.tsx
    │       ├── ClientLogoStrip.tsx
    │       ├── LogoStrip.tsx
    │       ├── ProblemSolutionSection.tsx
    │       ├── ServicesHighlight.tsx
    │       ├── KeyAdvantages.tsx
    │       ├── TestimonialsSection.tsx
    │       └── CTASection.tsx
    └── pages/
        └── Home.tsx

---

## Urutan Section di Halaman Home

| Urutan | Komponen | Deskripsi |
|--------|----------|-----------|
| 1 | HeroSection | Headline, code mockup, 2 CTA button |
| 2 | StatsSection (ClientLogoStrip.tsx) | 4 angka statistik dengan animasi count-up |
| 3 | LogoStrip | Marquee logo 10 klien dummy |
| 4 | ProblemSolutionSection | 3 masalah vs 3 solusi GriviLabs |
| 5 | ServicesHighlight | 3 kartu paket layanan dengan harga |
| 6 | KeyAdvantages | 4 keunggulan GriviLabs |
| 7 | TestimonialsSection | Carousel 10 testimoni klien |
| 8 | CTASection | Banner ajakan konsultasi + tombol WA |

---

## HeroSection

Komponen hero utama dengan dua kolom: teks di kiri, browser mockup di kanan.

**Fitur:**
- Dot grid background dengan radial fade overlay
- Badge animasi pulse "Tech Studio · Jakarta"
- Headline besar dengan stagger animation menggunakan `containerVariants` dan `itemVariants`
- Browser mockup SVG dengan animasi baris kode muncul satu per satu
- Blinking cursor di akhir baris kode
- 2 tombol CTA: Lihat Layanan dan Konsultasi via WhatsApp

**Catatan penting:**
- Import `type Variants` dari `motion/react` untuk menghindari TypeScript error pada variabel variants
- Nomor WA: `https://wa.me/628993157370`
- Email: `hello@grivilabs.com`

---

## StatsSection

File: `src/components/sections/ClientLogoStrip.tsx`

Menampilkan 4 angka statistik dengan animasi count-up yang trigger saat section masuk viewport.

**Data statistik:**

| Nilai | Label | Sublabel |
|-------|-------|----------|
| 97 | PageSpeed Score | rata-rata semua project |
| < 2 detik | Loading Speed | target setiap project |
| 100% | Custom Code | zero template, zero WordPress |
| 0 | Template Dipakai | dijahit dari nol semua |

**Cara kerja animasi count-up:**
1. Komponen `Counter` menerima prop `value`, `prefix`, dan `suffix`
2. Menggunakan `useInView` dari `motion/react` dengan opsi `once: true`
3. Saat section masuk viewport, `useEffect` menjalankan `setInterval`
4. Interval menambahkan nilai secara bertahap selama 1800ms dalam 60 langkah
5. Setelah nilai mencapai target, interval dibersihkan dengan `clearInterval`

---

## LogoStrip

File: `src/components/sections/LogoStrip.tsx`

Marquee otomatis berisi 10 logo klien dummy. Data logo di-double agar animasi seamless tanpa jeda.

**Cara kerja marquee:**
- Array logo di-double menjadi 20 item dengan spread operator `[...logos, ...logos]`
- Animasi CSS keyframe `marquee` dari `translateX(0)` ke `translateX(-50%)`
- Durasi 40 detik, linear, infinite
- Keyframe ditambahkan di `src/index.css`:

        @keyframes marquee {
          from { transform: translateX(0); }
          to   { transform: translateX(-50%); }
        }

**Spesifikasi logo card:**
- Ukuran: `w-36 h-20`
- Background: `bg-white` dengan `rounded-xl`
- Opacity default 60%, naik ke 100% saat hover
- Semua logo dalam format WebP

---

## ProblemSolutionSection

Menampilkan 2 kolom berdampingan: masalah umum di kiri, solusi GriviLabs di kanan.

**Data masalah:**
1. Website Lambat — loading di atas 5 detik membunuh konversi
2. Rawan Diretas — WordPress dan plugin pihak ketiga membuka celah keamanan
3. Mentok Saat Scale — template pasaran tidak bisa berkembang, berujung Error 500

**Data solusi:**
1. Sub-2 Second Load — deploy di Cloudflare Pages atau Vercel, static-first architecture
2. Zero Plugin Vulnerabilities — 100% custom code, tidak ada plugin pihak ketiga
3. Infinite Scalability — arsitektur modular yang bisa dikembangkan kapanpun

**Animasi:**
- Masalah: slide masuk dari kiri (`x: -20`) saat scroll
- Solusi: slide masuk dari kanan (`x: 20`) saat scroll
- Keduanya menggunakan `whileInView` dengan `viewport={{ once: true }}`

---

## ServicesHighlight

Menampilkan 3 kartu paket layanan utama GriviLabs.

**Data paket:**

| Paket | Subtitle | Harga | Durasi |
|-------|----------|-------|--------|
| The Hook | Custom Landing Page | Rp 1.300.000 - Rp 2.300.000 | 1-2 Minggu |
| Digital Storefront | Custom Company Profile | Rp 3.500.000 - Rp 6.000.000 | 3-4 Minggu |
| The Engine | Custom Web App / E-Commerce | Mulai Rp 10.000.000 | 2-3 Bulan |

**Fitur kartu:**
- Digital Storefront ditandai "Paling Populer" dengan badge hijau di atas kartu
- Ikon menggunakan react-icons: `BsLightningCharge`, `MdStorefront`, `TbEngine`
- Tombol "Lihat Detail" di setiap kartu link ke `/services#[id-paket]`
- Kartu featured punya border hijau dan tombol hijau solid
- Kartu non-featured punya tombol border yang berubah warna saat hover

---

## KeyAdvantages

Menampilkan 4 kartu keunggulan GriviLabs dalam grid 2x2.

**Data keunggulan dan ikon:**

| Judul | Ikon | Package |
|-------|------|---------|
| Anti-WordPress | `VscCode` | react-icons/vsc |
| Speed is Money | `MdOutlineSpeed` | react-icons/md |
| Built to Scale | `TbStack2` | react-icons/tb |
| Transparent Partner | `MdHandshake` | react-icons/md |

Semua ikon menggunakan warna aksen `#2ad882` untuk konsistensi brand.

---

## TestimonialsSection

Carousel horizontal berisi 10 testimoni klien dummy menggunakan Embla Carousel.

**Konfigurasi Embla:**

    useEmblaCarousel({ loop: true, align: 'start' })

**Tampilan per breakpoint:**
- Desktop: 3 kartu terlihat sekaligus
- Tablet: 2 kartu
- Mobile: 1 kartu (lebar 85%)

**Navigasi:**
- Tombol panah kiri dan kanan di pojok kanan atas section
- Menggunakan `scrollPrev()` dan `scrollNext()` dari `emblaApi`

---

## CTASection

Banner penutup dengan ajakan konsultasi gratis.

**Elemen:**
- Glow background effect: div bulat dengan `filter: blur(120px)` opacity 6%
- Headline: "Bisnis Anda Layak Website Terbaik."
- Tombol 1: Konsultasi via WhatsApp — `https://wa.me/628993157370`
- Tombol 2: Email — `mailto:hello@grivilabs.com`

---

## Catatan Teknis

**Tanda kuning di VS Code:**
Tailwind menyarankan penggantian arbitrary values seperti `bg-[#0d1117]` ke CSS variable bawaan. Ini hanya saran, tidak mempengaruhi tampilan atau performa. Bisa diabaikan.

**Optimasi PageSpeed:**
- Semua animasi menggunakan `whileInView` dengan `once: true` agar tidak re-trigger
- Logo menggunakan atribut `loading="lazy"` untuk lazy loading
- Semua aset gambar dalam format WebP