# Roadmap Belajar Tailwind CSS

Roadmap ini disusun dari tahap paling dasar sampai bisa membuat proyek nyata. Estimasi waktu bersifat fleksibel, sesuaikan dengan kecepatan belajarmu sendiri.

**Prasyarat:** HTML dasar dan CSS dasar (selector, box model, flexbox, grid).

---

## Tahap 1: Persiapan (1–2 hari)

- [ ] Pahami apa itu utility-first CSS dan bedanya dengan CSS tradisional
- [ ] Siapkan environment: install Node.js, lalu buat proyek baru
- [ ] Install Tailwind CSS (bisa lewat CLI, PostCSS, atau Vite plugin)
- [ ] Coba pakai Play CDN untuk belajar cepat tanpa setup
- [ ] Pastikan IntelliSense aktif di VS Code (extension "Tailwind CSS IntelliSense")

**Target:** Berhasil menampilkan satu halaman HTML yang memakai class Tailwind.

---

## Tahap 2: Konsep Dasar (3–5 hari)

- [ ] Typography: `text-*`, `font-*`, `leading-*`, `tracking-*`, `text-align`
- [ ] Warna: `bg-*`, `text-*`, `border-*`, dan skala warna (50–950)
- [ ] Spacing: `p-*`, `m-*`, `gap-*`, `space-x-*`, `space-y-*`
- [ ] Sizing: `w-*`, `h-*`, `max-w-*`, `min-h-*`
- [ ] Border dan radius: `border`, `rounded-*`, `ring-*`, `shadow-*`
- [ ] Memahami sistem skala angka (`p-4` = 1rem, dan seterusnya)

**Target:** Membuat kartu (card) sederhana hanya dengan utility class.

---

## Tahap 3: Layout (4–6 hari)

- [ ] Flexbox: `flex`, `justify-*`, `items-*`, `flex-col`, `flex-wrap`
- [ ] Grid: `grid`, `grid-cols-*`, `col-span-*`, `place-*`
- [ ] Positioning: `relative`, `absolute`, `fixed`, `sticky`, `inset-*`, `z-*`
- [ ] Display dan visibility: `hidden`, `block`, `inline-flex`
- [ ] Overflow dan aspect ratio

**Target:** Membuat navbar, hero section, dan grid galeri produk.

---

## Tahap 4: Responsive Design (3–4 hari)

- [ ] Memahami breakpoint: `sm`, `md`, `lg`, `xl`, `2xl`
- [ ] Pendekatan mobile-first
- [ ] Mengatur layout berbeda per ukuran layar (contoh: `grid-cols-1 md:grid-cols-3`)
- [ ] Menyembunyikan atau menampilkan elemen per breakpoint
- [ ] Mengatur container dan padding responsif

**Target:** Membuat landing page yang rapi di HP, tablet, dan desktop.

---

## Tahap 5: State dan Interaksi (3–5 hari)

- [ ] Pseudo-class: `hover:`, `focus:`, `active:`, `disabled:`
- [ ] Group dan peer: `group-hover:`, `peer-checked:`
- [ ] Transisi dan animasi: `transition`, `duration-*`, `ease-*`, `animate-*`
- [ ] Dark mode: `dark:` dan konfigurasi strategi dark mode
- [ ] Mengatur state dengan atribut: `aria-*:` dan `data-*:`

**Target:** Membuat tombol, menu dropdown, dan toggle dengan efek interaktif.

---

## Tahap 6: Konfigurasi dan Kustomisasi (4–6 hari)

- [ ] Memahami file `tailwind.config.js` (v3) atau `@theme` di CSS (v4)
- [ ] Menambahkan warna, font, dan spacing custom
- [ ] Menggunakan `@layer components` dan `@layer utilities`
- [ ] Membuat plugin atau utility custom sederhana
- [ ] Mengelola arbitrary values: `w-[320px]`, `bg-[#1a1a1a]`
- [ ] Memahami perbedaan Tailwind v3 dan v4

**Target:** Membuat design token sendiri (warna brand, font, spacing) untuk sebuah proyek.

---

## Tahap 7: Pola Komponen dan Best Practice (1–2 minggu)

- [ ] Mengelola class panjang dengan komponen (React, Vue, atau Svelte)
- [ ] Menggunakan `clsx` atau `tailwind-merge` untuk class kondisional
- [ ] Menghindari duplikasi dengan `@apply` secukupnya
- [ ] Memahami prinsip accessibility (kontras warna, `sr-only`, focus state)
- [ ] Mengoptimalkan performa: purge otomatis dan ukuran CSS final

**Target:** Membuat komponen reusable seperti button, input, dan card dengan variant.

---

## Tahap 8: Proyek Praktis (2–4 minggu)

Kerjakan proyek berikut secara berurutan, dari yang paling sederhana:

1. **Landing page** statis untuk produk fiktif
2. **Halaman portofolio** pribadi dengan dark mode
3. **Dashboard admin** sederhana dengan sidebar dan tabel
4. **Clone sebagian UI** dari website favoritmu (untuk latihan, bukan untuk dipublikasikan)
5. **Aplikasi nyata** (todo app, blog, atau e-commerce kecil) dengan Tailwind sebagai styling utama

---

## Sumber Belajar

- Dokumentasi resmi: [tailwindcss.com/docs](https://tailwindcss.com/docs)
- Playground interaktif: [play.tailwindcss.com](https://play.tailwindcss.com)
- Tailwind UI dan Headless UI (komponen siap pakai sebagai referensi)
- Cari tutorial Tailwind di YouTube dengan bahasa Indonesia untuk penjelasan visual

---

## Tips Belajar

- Jangan menghafal semua class. Cukup pahami pola penamaannya, lalu cari di dokumentasi saat dibutuhkan.
- Gunakan cheat sheet atau extension IntelliSense untuk mempercepat penulisan.
- Bandingkan kode Tailwind dengan CSS biasa untuk memahami apa yang sebenarnya terjadi.
- Bangun sesuatu setiap minggu. Proyek nyata jauh lebih efektif daripada hanya membaca.
