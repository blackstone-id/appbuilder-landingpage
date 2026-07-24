# Appbuilder.id — Landing Page

Landing page profesional bertema **biru–putih**, sepenuhnya **responsive**, untuk
Appbuilder.id — sebuah gerakan digital untuk UMKM Indonesia.

Dibangun sebagai situs statis tanpa dependensi build (HTML + CSS + JavaScript murni),
sehingga bisa langsung dibuka atau di-hosting di mana saja (GitHub Pages, Netlify, dll).

## Struktur

```
.
├── index.html        # Markup seluruh halaman (semantic + accessible)
├── styles.css        # Tema biru–putih, design tokens, layout responsive
├── script.js         # Navbar, menu mobile, scroll reveal, scroll-spy
└── copywritting.md    # Sumber naskah/copywriting
```

## Bagian Halaman

1. **Navbar** — sticky, blur, dengan menu hamburger di mobile
2. **Hero** — headline, subheadline, CTA "Kenali Gerakan Kami", visual kartu
3. **Stats bar** — ringkasan angka di atas latar navy
4. **Tentang / Executive Summary**
5. **Keyakinan Kami** — tiga kartu prinsip
6. **Layanan** — Aplikasi & Website, Toko Online, Pendampingan Menuju Investor
7. **Talenta Kami** — Blackstone Academy (seksi gelap)
8. **Fondasi Kami** — IBX Daya Nusantara, Aegis Parabellum Group, Blackstone
9. **Penutup / CTA** — ajakan memulai percakapan
10. **Footer** — navigasi, kolaborasi, kontak

## Fitur

- 100% responsive (desktop, tablet, mobile) dengan breakpoint 980px / 760px / 460px
- Palet biru–putih profesional dengan design tokens (CSS custom properties)
- Menu mobile beraksesibilitas (`aria-expanded`, tutup via Escape/klik link)
- Animasi *scroll reveal* via `IntersectionObserver` + *scroll-spy* nav aktif
- Menghormati `prefers-reduced-motion`
- Skip-link, fokus terlihat, dan markup semantik untuk aksesibilitas
- SEO dasar: meta description, Open Graph, `lang="id"`, favicon inline

## Menjalankan Secara Lokal

Cukup buka `index.html` di browser, atau jalankan server statis:

```bash
npx http-server .
# lalu buka http://localhost:8080
```

## Menyunting Konten

Seluruh teks berada langsung di `index.html`. Naskah aslinya ada di `copywritting.md`.
Warna dan gaya dapat diubah lewat variabel di bagian `:root` pada `styles.css`.
