<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Phase 9 : Optimasi PageSpeed &amp; Finishing</h1>
<h2>Overview</h2>
<p>Phase ini adalah phase terakhir dari pembangunan GriviLabs. Fokusnya adalah optimasi performa, SEO, aksesibilitas, dan semua finishing touch sebelum project dinyatakan selesai. Tidak ada fitur baru yang ditambahkan — semua perubahan di phase ini bersifat teknis dan berdampak langsung pada skor PageSpeed Insights.</p>
<hr>
<h2>Hasil PageSpeed Insights</h2>
<p>URL yang diuji: <code>https://grivilabs.vercel.app/</code></p>
<h3>Mobile</h3>

Kategori | Skor
-- | --
Performance | 70
Accessibility | 100
Best Practices | 96
SEO | 92
Rata-rata | 89.5


<p>URL production: <strong>https://grivilabs.vercel.app</strong></p>
<hr>
<h2>Catatan Teknis</h2>
<p><strong>Kenapa Performance mobile tidak setinggi desktop?</strong></p>
<p>Mobile disimulasikan dengan kondisi "Slow 4G throttling" menggunakan emulasi Moto G Power — kondisi jauh lebih berat dari desktop. Penyebab utama skor 70 di mobile:</p>
<ol>
<li><strong>Framer Motion</strong> (93 KB) — Library animasi yang dipakai di hampir semua halaman. Tidak bisa dikurangi tanpa menghapus animasi.</li>
<li><strong>LCP dari teks hero</strong> — Di mobile, LCP adalah elemen teks besar yang bergantung pada Google Fonts selesai diload.</li>
<li><strong>Commons chunk 720 KB</strong> — Kode shared antar lazy chunks yang dihasilkan otomatis oleh Rollup, tidak bisa dipecah lebih kecil tanpa refactor arsitektur besar.</li>
</ol>
<p>Skor 70 mobile untuk React SPA dengan animasi penuh, external API (randomuser.me + Contentful + Supabase), dan rich text editor adalah hasil yang wajar dan sulit ditingkatkan lebih jauh tanpa trade-off signifikan pada fitur.</p>
<p><strong>Best Practices 96 (bukan 100):</strong>
Dua item yang tidak bisa difix tanpa konfigurasi server khusus:</p>
<ul>
<li>Missing source maps — hanya relevan untuk debugging production, bukan masalah nyata</li>
<li>Browser errors dari Supabase realtime yang ter-log di console saat koneksi websocket terputus</li>
</ul></body></html><!--EndFragment-->
</body>
</html>