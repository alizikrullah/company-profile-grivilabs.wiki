<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Phase 7 : Integrasi Contentful + Halaman Blog List &amp; Detail</h1>
<h2>Overview</h2>
<p>Phase ini membangun sistem blog dengan arsitektur hybrid: Contentful sebagai CMS untuk artikel editorial, dan Supabase untuk artikel yang dibuat langsung dari website. Halaman Blog List di-redesign dengan featured card dan grid layout. Halaman Blog Detail dilengkapi admin actions (Edit &amp; Hapus) dengan modal konfirmasi delete.</p>
<hr>
<h2>Library Baru</h2>
<ul>
<li><strong>contentful</strong> — Contentful Delivery API client untuk fetch artikel editorial</li>
</ul>
<p>Install via terminal:</p>
<pre><code>npm install contentful
</code></pre>
<hr>
<h2>Struktur File Baru</h2>
<pre><code>src/
├── lib/
│   └── contentful.ts
├── store/
│   └── BlogContext.tsx
└── pages/
    ├── BlogList.tsx
    └── BlogDetail.tsx
</code></pre>
<hr>
<h2>Contentful Setup</h2>
<h3>Content Model: <code>blogPost</code></h3>

Field | Type | Keterangan
-- | -- | --
title | Short text | Judul artikel
slug | Short text | URL-friendly identifier
excerpt | Long text | Ringkasan singkat
content | Long text | Isi artikel (HTML string)
coverImage | Short text | URL gambar cover
author | Short text | Nama penulis
publishDate | Date & time | Tanggal publikasi
tags | Short text | Koma-separated tags


<h3>Hero Section</h3>
<ul>
<li>Label hijau "Insight &amp; Artikel"</li>
<li>Headline besar "Blog GriviLabs." dengan gradient text</li>
<li>Deskripsi singkat tentang isi blog</li>
<li>Stats row: jumlah artikel dan jumlah topik (dinamis dari data)</li>
<li>Tombol "Tulis Artikel" di kanan (hanya muncul jika <code>role === 'admin'</code>)</li>
<li>Decorative blur: 2 div bulat hijau dengan <code>filter: blur(160px)</code> dan <code>blur(120px)</code>, opacity rendah</li>
</ul>
<h3>Filter Tags</h3>
<ul>
<li>Tombol "Semua" + semua tag unik dari seluruh artikel</li>
<li>Tag aktif: background hijau solid</li>
<li>Tag non-aktif: border transparan, hover border hijau</li>
<li>Tag list di-generate otomatis dari <code>posts.flatMap(p =&gt; p.tags)</code> lalu di-deduplikasi dengan <code>Set</code></li>
</ul>
<h3>Featured Card</h3>
<ul>
<li>Hanya muncul jika ada 2 atau lebih artikel (<code>filtered.length &gt;= 2</code>)</li>
<li>Layout grid 2 kolom: gambar di kiri, konten di kanan</li>
<li>Badge "Terbaru" hijau di pojok kiri atas gambar</li>
<li>Hover: judul berubah hijau, gambar zoom 105%</li>
<li>Gradient overlay di gambar untuk transisi ke area konten</li>
<li>Meta info: avatar penulis, tanggal, estimasi waktu baca</li>
</ul>
<h3>Blog Card (Grid)</h3>
<ul>
<li>Grid 3 kolom desktop, 2 tablet, 1 mobile</li>
<li>Gambar cover dengan gradient overlay dari bawah</li>
<li>Tags sebagai pill hijau (maksimal 3 ditampilkan)</li>
<li>Judul uppercase bold, excerpt 2 baris (line-clamp)</li>
<li>Meta info di bawah: avatar penulis, tanggal, waktu baca</li>
<li>Hover effect: card naik (<code>-translate-y-1</code>), border glow hijau (<code>border-[#2ad882]/30</code>)</li>
<li>Transisi gambar: zoom 105% dalam 700ms</li>
</ul>
<h3>State Handling</h3>
<ul>
<li>Loading: 6 skeleton card</li>
<li>Error: pesan error + tombol "Coba Lagi" yang memanggil <code>refetch()</code></li>
<li>Empty: ikon dokumen, pesan berbeda tergantung ada filter aktif atau tidak</li>
</ul>
<hr>
<h2>Halaman Blog Detail</h2>
<p>File: <code>src/pages/BlogDetail.tsx</code></p>
<h3>Komponen Utama</h3>
<p><strong>Header:</strong></p>
<ul>
<li>Breadcrumb: Blog / [judul artikel]</li>
<li>Admin actions: tombol Edit + tombol Hapus (hanya muncul jika <code>role === 'admin'</code> dan <code>post.source === 'supabase'</code>)</li>
<li>Judul besar uppercase</li>
<li>Meta info: avatar, nama penulis, tanggal, estimasi waktu baca</li>
<li>Tags sebagai pill badge</li>
</ul>
<p><strong>Cover Image:</strong></p>
<ul>
<li>Max width <code>max-w-4xl</code>, rounded, border</li>
<li>Gambar full width dengan <code>object-cover</code></li>
</ul>
<p><strong>Content:</strong></p>
<ul>
<li>Render HTML via <code>dangerouslySetInnerHTML={{ __html: post.content }}</code></li>
<li>Styling menggunakan class <code>prose-grivilabs</code> yang sudah ada di <code>index.css</code></li>
<li>Max width <code>max-w-3xl</code> untuk readability</li>
</ul>
<p><strong>Back Button:</strong></p>
<ul>
<li>Di bawah konten, setelah border separator</li>
<li>Link kembali ke <code>/blog</code></li>
</ul>
<h3>Delete Modal</h3>
<p>Komponen <code>DeleteModal</code> dengan AnimatePresence dari Motion.</p>
<p><strong>Elemen modal:</strong></p>
<ul>
<li>Overlay: <code>bg-black/70 backdrop-blur-sm</code>, klik di luar untuk cancel</li>
<li>Icon warning: lingkaran merah dengan ikon trash</li>
<li>Judul "Hapus Artikel?" dan nama artikel yang akan dihapus</li>
<li>Warning text: "Tindakan ini tidak bisa dibatalkan."</li>
<li>2 tombol: Batal (border) dan Ya, Hapus (merah solid)</li>
<li>Loading state: spinner saat proses delete</li>
</ul>
<p><strong>Cara kerja delete:</strong></p>
<ol>
<li>Klik tombol Hapus, modal muncul</li>
<li>Klik "Ya, Hapus", panggil <code>supabase.from('posts').delete().eq('id', post.id)</code></li>
<li>Jika berhasil: <code>refetch()</code> dan <code>navigate('/blog')</code></li>
<li>Jika gagal: tutup modal, tampilkan alert error</li>
</ol>
<h3>Helper Functions</h3>
<ul>
<li><code>formatDate(iso)</code> — Format tanggal ke bahasa Indonesia (contoh: "16 Maret 2026")</li>
<li><code>estimateReadTime(content)</code> — Strip HTML tags, hitung kata, bagi 200, bulatkan ke atas</li>
</ul>
<hr>
<h2>Catatan Teknis</h2>
<p><strong>Arsitektur hybrid Contentful + Supabase:</strong></p>
<ul>
<li>Contentful digunakan untuk artikel editorial yang di-manage lewat dashboard Contentful</li>
<li>Supabase digunakan untuk artikel yang dibuat dari form di website</li>
<li>Property <code>source</code> membedakan asal data dan menentukan apakah tombol Edit/Hapus ditampilkan</li>
<li>Artikel Contentful tidak bisa diedit atau dihapus dari website</li>
</ul>
<p><strong>Styling prose-grivilabs:</strong></p>
<ul>
<li>Didefinisikan di <code>src/index.css</code></li>
<li>Mengatur typography untuk elemen HTML di dalam konten artikel: heading, paragraph, list, blockquote, code, dll</li>
<li>Warna teks abu-abu <code>#8b949e</code> untuk paragraph, putih untuk heading</li>
</ul></body></html><!--EndFragment-->
</body>
</html>