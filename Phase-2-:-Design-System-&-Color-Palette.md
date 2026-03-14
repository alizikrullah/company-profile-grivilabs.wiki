# Phase 2 : Design System & Color Palette

## Yang dikerjakan
- Setup design tokens (CSS variables) di `src/index.css`
- Build Navbar dengan scroll effect, active link indicator, dan mobile hamburger menu
- Build Footer dengan layout multi-kolom

## Design Decisions
- **Color palette**: Dark Navy + Acid Green
- **Accent color**: `#2ad882`
- **Background utama**: `#0d1117`
- **Brand name**: GriviLabs. (Grivi putih, Labs. hijau)

## Design Tokens (src/index.css)
| Variable | Value | Kegunaan |
|---|---|---|
| `--color-bg-primary` | `#0d1117` | Background utama |
| `--color-bg-secondary` | `#161b22` | Background card/footer |
| `--color-bg-tertiary` | `#21262d` | Background hover/subtle |
| `--color-accent` | `#2ad882` | Warna aksen utama |
| `--color-text-primary` | `#e6edf3` | Teks utama |
| `--color-text-secondary` | `#8b949e` | Teks sekunder/subtitle |
| `--color-border` | `#30363d` | Border default |

## Komponen yang dibuat
- `src/components/layout/Navbar.tsx`
- `src/components/layout/Footer.tsx`

## Catatan
- Semua warna menggunakan CSS variables, bukan hardcode. Ganti palette cukup edit `index.css`
- Navbar transparan saat di atas, berubah jadi solid + blur saat scroll

## Next: Phase 3 : Autentikasi