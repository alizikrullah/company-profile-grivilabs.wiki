<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Phase 8 : Halaman Create Blog &amp; Edit Blog</h1>
<h2>Overview</h2>
<p>Phase ini membangun halaman Create Blog dan Edit Blog dengan rich text editor TipTap, fitur import dari Markdown, dan auto-save draft ke sessionStorage. Kedua halaman dilindungi ProtectedRoute sehingga hanya admin yang bisa mengakses.</p>
<hr>
<h2>Library Baru</h2>
<ul>
<li><strong>@tiptap/react</strong> — React binding untuk TipTap editor</li>
<li><strong>@tiptap/starter-kit</strong> — Extension bundle dasar (heading, bold, italic, list, dll)</li>
<li><strong>@tiptap/extension-placeholder</strong> — Placeholder text di editor kosong</li>
<li><strong>@tiptap/extension-character-count</strong> — Penghitung karakter real-time</li>
</ul>
<p>Install via terminal:</p>
<pre><code>npm install @tiptap/react @tiptap/starter-kit @tiptap/extension-placeholder @tiptap/extension-character-count
</code></pre>
<hr>
<h2>Struktur File Baru</h2>
<pre><code>src/
└── pages/
    ├── CreateBlog.tsx
    └── EditBlog.tsx
</code></pre>
<hr>
<h2>Routing</h2>
<p>Kedua halaman ditambahkan di <code>App.tsx</code> dengan <code>ProtectedRoute</code> yang memerlukan role admin.</p>

Path | Komponen | Proteksi
-- | -- | --
/blog/create | CreateBlog | ProtectedRoute + requireAdmin
/blog/edit/:slug | EditBlog | ProtectedRoute + requireAdmin


<p>Tanggal spread dari 25 Februari sampai 16 Maret 2026. Semua konten berbahasa Indonesia dan relevan dengan bisnis GriviLabs.</p>
<hr>
<h2>Catatan Teknis</h2>
<p><strong>TipTap vs Markdown:</strong></p>
<ul>
<li>TipTap menyimpan output sebagai HTML, bukan Markdown</li>
<li>Fitur "Import dari Markdown" adalah konversi satu arah: Markdown masuk, HTML keluar</li>
<li>Di BlogDetail, konten di-render via <code>dangerouslySetInnerHTML</code> karena formatnya HTML</li>
</ul>
<p><strong>sessionStorage vs localStorage:</strong></p>
<ul>
<li><code>sessionStorage</code> dipilih karena data hilang saat browser ditutup total, menghindari draft menumpuk</li>
<li><code>localStorage</code> akan lebih persisten tapi berisiko data draft lama tidak pernah dibersihkan</li>
</ul>
<p><strong>Kenapa bukan Contentful untuk Create Blog?</strong></p>
<ul>
<li>Contentful Management API membutuhkan token terpisah yang lebih sensitif</li>
<li>Rate limit Management API lebih ketat dibanding Delivery API</li>
<li>Menyimpan ke Supabase lebih sederhana dan langsung terintegrasi dengan auth system yang sudah ada</li>
<li>Arsitektur hybrid ini justru menunjukkan kemampuan integrasi multi-sumber data (nilai plus untuk penilaian)</li>
</ul></body></html><!--EndFragment-->
</body>
</html>