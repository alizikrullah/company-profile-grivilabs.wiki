# Phase 3 : Authentication & Auth System

## Overview
Phase ini membangun sistem autentikasi lengkap menggunakan Supabase sebagai backend, termasuk role management, protected routes, dan komponen yang auth-aware.

---

## Tech Stack
- **Supabase** — Auth, database, role management
- **@supabase/supabase-js** — SDK untuk koneksi dari frontend
- **react-icons** — Icon sosial media dan crown icon

---

## Struktur File Baru
```
src/
├── lib/
│   └── supabase.ts          # Koneksi Supabase
├── store/
│   └── AuthContext.tsx      # Global auth state
├── components/layout/
│   ├── ProtectedRoute.tsx   # Guard: cek login + role admin
│   └── GuestRoute.tsx       # Guard: block /login & /register kalau sudah login
└── pages/
    ├── Login.tsx
    └── Register.tsx
```

---

## Supabase Setup

### Konfigurasi
- Region: Southeast Asia (Singapore)
- Email konfirmasi: **dimatikan** untuk development
- RLS: aktif pada tabel `profiles`

### Environment Variables
```
VITE_SUPABASE_URL=https://xxxx.supabase.co
VITE_SUPABASE_ANON_KEY=sb_publishable_xxxx
```

### Tabel: profiles
| Kolom | Tipe | Default |
|---|---|---|
| id | uuid | — |
| full_name | text | — |
| role | text | user |

Foreign key: `profiles.id` → `auth.users.id` (cascade delete)

### Trigger: on_auth_user_created
Otomatis insert baris baru ke `profiles` setiap kali user register. Role default: `user`.

### RLS Policy
User hanya bisa baca profile milik sendiri:
```sql
create policy "Users can read own profile"
on public.profiles for select
using (auth.uid() = id);
```

---

## AuthContext

File: `src/store/AuthContext.tsx`

State yang disimpan:
- `user` — object user Supabase (null kalau belum login)
- `role` — role dari tabel profiles (`user` atau `admin`)
- `loading` — status cek sesi awal
- `roleLoading` — status fetch role dari database
- `signOut` — fungsi logout

Dibungkus di `main.tsx` sebagai `<AuthProvider>`.

---

## Route Guards

### ProtectedRoute
- Cek `loading` dan `roleLoading` selesai dulu sebelum render
- Kalau belum login → redirect ke `/login`
- Kalau login tapi bukan admin (dengan prop `requireAdmin`) → tampil halaman "Akses Ditolak"
- Dipakai di route `/blog/create`

### GuestRoute
- Kalau sudah login → redirect ke `/`
- Kalau belum login → boleh akses
- Dipakai di route `/login` dan `/register`

---

## Alur Auth

### Register
1. User isi form (nama, email, password)
2. `supabase.auth.signUp()` dipanggil
3. Trigger Supabase otomatis insert ke tabel `profiles` dengan role `user`
4. Redirect ke `/login`

### Login
1. User isi form (email, password)
2. `supabase.auth.signInWithPassword()` dipanggil
3. AuthContext fetch role dari tabel `profiles`
4. Redirect ke `/`

### Logout
1. Klik tombol Logout di Navbar
2. `supabase.auth.signOut()` dipanggil
3. `user` dan `role` di AuthContext jadi `null`
4. Navbar kembali tampil tombol Register + Login

---

## Role Management

| Role | Akses Create Blog |
|---|---|
| Belum login | Redirect ke `/login` |
| `user` | Halaman "Akses Ditolak" |
| `admin` | Masuk halaman Create Blog |

Untuk set user jadi admin: buka Supabase Table Editor → tabel `profiles` → ubah kolom `role` jadi `admin` secara manual.

---

## Komponen Auth-Aware

### Navbar
- Belum login: tombol **Register** + **Login**
- Sudah login: nama user + icon mahkota 👑 (khusus admin) + tombol **Logout**

### Footer
- Kolom Blog selalu tampil "Blog List" dan "Tulis Artikel"
- Kolom Hubungi Kami: email, WhatsApp, jam operasional
- Sosmed icons: Instagram, TikTok, Facebook, GitHub