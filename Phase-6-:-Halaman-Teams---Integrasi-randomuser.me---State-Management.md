<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Phase 6 : Halaman Teams + Integrasi randomuser.me + State Management</h1>
<h2>Overview</h2>
<p>Phase ini membangun halaman Teams secara lengkap dengan data dinamis dari API eksternal randomuser.me. State management diimplementasikan menggunakan React Context (<code>TeamsContext</code>) untuk menyimpan dan meng-cache data tim selama satu sesi, sehingga tidak terjadi fetch ulang saat user berpindah halaman lalu kembali ke <code>/teams</code>.</p>
<hr>
<h2>Library yang Digunakan</h2>
<p>Tidak ada library baru. Phase ini memanfaatkan library yang sudah terpasang sebelumnya:</p>
<ul>
<li><strong>motion</strong> — Animasi scroll reveal dan fade-in kartu tim</li>
<li><strong>react-icons</strong> — Ikon pengalaman dan email di kartu member</li>
</ul>
<hr>
<h2>Struktur File Baru / Diubah</h2>
<pre><code>src/
├── store/
│   └── TeamsContext.tsx       ← Baru
├── pages/
│   └── Teams.tsx              ← Diubah (dari placeholder kosong)
└── App.tsx                    ← Diubah (tambah TeamsProvider)
</code></pre>
<hr>
<h2>Arsitektur State Management</h2>
<h3>TeamsContext</h3>
<p>File: <code>src/store/TeamsContext.tsx</code></p>
<p>Context yang bertanggung jawab atas seluruh siklus data tim: fetch, simpan, dan expose ke komponen manapun yang membutuhkan.</p>
<p><strong>Interface yang di-export:</strong></p>
<pre><code class="language-typescript">export interface TeamMember {
  id: string
  name: string
  email: string
  photo: string
  role: string
  bio: string
  experience: string
  department: string
}
</code></pre>
<p><strong>State yang dikelola:</strong></p>

State | Tipe | Fungsi
-- | -- | --
members | TeamMember[] | Menyimpan array data 12 member tim
loading | boolean | Trigger tampilan skeleton loading
error | string \| null | Menyimpan pesan error jika fetch gagal


<p>Warna diterapkan di tiga tempat sekaligus: dot indikator di foto, badge departemen di kartu, dan legenda di strip atas grid.</p>
<hr>
<h2>Tampilan Kartu Member</h2>
<p>Setiap kartu menampilkan informasi berikut:</p>
<ul>
<li><strong>Foto profil</strong> — dari API (<code>picture.large</code>), <code>loading="lazy"</code> untuk performa</li>
<li><strong>Dot indikator</strong> — pojok kanan bawah foto, warna sesuai departemen</li>
<li><strong>Nama lengkap</strong> — dari API (<code>name.first + name.last</code>)</li>
<li><strong>Role</strong> — dari pool statis berdasarkan index</li>
<li><strong>Badge departemen</strong> — warna sesuai departemen</li>
<li><strong>Bio</strong> — dari array statis berdasarkan index</li>
<li><strong>Pengalaman</strong> — dari array statis berdasarkan index</li>
<li><strong>Email</strong> — dari API (<code>email</code>)</li>
</ul>
<hr>
<h2>State UI</h2>
<p>Halaman Teams menangani 3 kondisi state yang berbeda:</p>
<p><strong>Loading State:</strong>
Skeleton card dengan animasi <code>animate-pulse</code> ditampilkan selama fetch berlangsung. Jumlah skeleton card sama dengan jumlah member yang akan ditampilkan (12 buah) agar layout tidak loncat.</p>
<p><strong>Error State:</strong>
Tampil pesan error beserta tombol "Coba Lagi" yang memanggil <code>refetch()</code>. Tombol ini akan clear state <code>members</code> lalu re-fetch dari API.</p>
<p><strong>Success State:</strong>
Grid 12 kartu dengan animasi <code>whileInView</code> stagger 50ms per kartu menggunakan <code>delay: index * 0.05</code>.</p>
<hr>
<h2>Perubahan App.tsx</h2>
<p><code>TeamsProvider</code> di-wrap di level paling luar App agar data tim tersedia di seluruh aplikasi:</p>
<pre><code class="language-tsx">export default function App() {
  return (
    &lt;TeamsProvider&gt;
      &lt;Navbar /&gt;
      &lt;main&gt;
        &lt;Routes&gt;...&lt;/Routes&gt;
      &lt;/main&gt;
      &lt;Footer /&gt;
    &lt;/TeamsProvider&gt;
  )
}
</code></pre>
<hr>
<h2>Catatan PageSpeed</h2>
<ul>
<li>Foto dari randomuser.me di-load dengan <code>loading="lazy"</code> untuk menghindari render-blocking</li>
<li>Semua animasi menggunakan <code>whileInView</code> dengan <code>viewport={{ once: true }}</code> agar tidak re-trigger</li>
<li>Cache di Context mencegah network request berulang selama satu sesi navigasi</li>
</ul></body></html><!--EndFragment-->
</body>
</html>