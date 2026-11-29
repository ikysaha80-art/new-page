# Tutorial Tailwind CSS dengan npm

Panduan langkah demi langkah memasang dan memakai **Tailwind CSS v4** lewat **npm**, mulai dari proyek HTML sederhana sampai integrasi dengan Vite.

> **Catatan versi:** Tutorial ini memakai Tailwind CSS v4. Cara pemasangan v4 berbeda dari v3 (tidak ada lagi `npx tailwindcss init` dan `tailwind.config.js` tidak wajib). Cek [tailwindcss.com/docs](https://tailwindcss.com/docs) bila ada perubahan terbaru.

---

## Daftar Isi

1. [Prasyarat](#1-prasyarat)
2. [Opsi A: Proyek HTML sederhana (Tailwind CLI)](#2-opsi-a-proyek-html-sederhana-tailwind-cli)
3. [Opsi B: Dengan Vite](#3-opsi-b-dengan-vite)
4. [Opsi C: Dengan PostCSS](#4-opsi-c-dengan-postcss)
5. [Dasar-dasar utility class](#5-dasar-dasar-utility-class)
6. [Kustomisasi tema](#6-kustomisasi-tema)
7. [Menambah CSS sendiri](#7-menambah-css-sendiri)
8. [Build untuk production](#8-build-untuk-production)
9. [Troubleshooting](#9-troubleshooting)
10. [Cheat sheet](#10-cheat-sheet)

---

## 1. Prasyarat

Pastikan **Node.js** dan **npm** sudah terpasang:

```bash
node -v
npm -v
```

Jika belum, unduh dari [nodejs.org](https://nodejs.org) (pilih versi LTS).

---

## 2. Opsi A: Proyek HTML sederhana (Tailwind CLI)

Cocok untuk belajar atau situs statis tanpa framework.

### Langkah 1 — Buat folder proyek

```bash
mkdir belajar-tailwind
cd belajar-tailwind
npm init -y
```

### Langkah 2 — Pasang Tailwind

```bash
npm install tailwindcss @tailwindcss/cli
```

### Langkah 3 — Buat folder dan file CSS input

Buat folder `src` (untuk CSS sumber) dan folder `public` (untuk file yang diakses browser):

```bash
mkdir src public
```

Lalu buat file `src/input.css`:

```css
@import "tailwindcss";
```

### Langkah 4 — Jalankan proses build

```bash
npx @tailwindcss/cli -i ./src/input.css -o ./public/output.css --watch
```

Perintah ini membaca `src/input.css`, memindai file HTML/JS Anda untuk mencari class yang dipakai, lalu menghasilkan `public/output.css`. Opsi `--watch` membuatnya otomatis build ulang saat ada perubahan.

### Langkah 5 — Buat file HTML

Buat `public/index.html`:

```html
<!doctype html>
<html lang="id">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <link href="./output.css" rel="stylesheet" />
    <title>Belajar Tailwind</title>
  </head>
  <body class="bg-slate-100">
    <div class="mx-auto mt-10 max-w-md rounded-xl bg-white p-6 shadow-lg">
      <h1 class="text-2xl font-bold text-sky-600">Halo, Tailwind!</h1>
      <p class="mt-2 text-slate-600">
        Ini kartu pertama saya dengan Tailwind CSS.
      </p>
      <button
        class="mt-4 rounded-lg bg-sky-600 px-4 py-2 font-semibold text-white hover:bg-sky-700"
      >
        Klik Saya
      </button>
    </div>
  </body>
</html>
```

Buka `public/index.html` di browser. Jika tampil kartu putih dengan tombol biru, instalasi berhasil.

### Langkah 6 — Tambahkan script npm (opsional tapi disarankan)

Edit `package.json`:

```json
{
  "scripts": {
    "dev": "npx @tailwindcss/cli -i ./src/input.css -o ./public/output.css --watch",
    "build": "npx @tailwindcss/cli -i ./src/input.css -o ./public/output.css --minify"
  }
}
```

Sekarang cukup jalankan:

```bash
npm run dev     # saat development
npm run build   # untuk production
```

### Struktur akhir

```
belajar-tailwind/
├── node_modules/
├── public/
│   ├── index.html
│   └── output.css
├── src/
│   └── input.css
├── package.json
└── package-lock.json
```

---

## 3. Opsi B: Dengan Vite

Cara paling praktis untuk proyek modern (React, Vue, Svelte, atau vanilla JS).

### Langkah 1 — Buat proyek Vite

```bash
npm create vite@latest proyek-saya
cd proyek-saya
npm install
```

Pilih framework sesuai kebutuhan (misalnya React atau Vanilla).

### Langkah 2 — Pasang Tailwind dan plugin Vite

```bash
npm install tailwindcss @tailwindcss/vite
```

### Langkah 3 — Daftarkan plugin di `vite.config.js`

```js
import { defineConfig } from "vite";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [tailwindcss()],
});
```

> Jika memakai React, tambahkan juga plugin React di dalam array `plugins` seperti bawaan template.

### Langkah 4 — Impor Tailwind di CSS utama

Pada file CSS utama (misalnya `src/index.css` atau `src/style.css`), ganti isinya dengan:

```css
@import "tailwindcss";
```

Pastikan file CSS tersebut diimpor di entry point (`main.js` / `main.jsx`):

```js
import "./index.css";
```

### Langkah 5 — Jalankan dev server

```bash
npm run dev
```

Lalu coba pakai class Tailwind, misalnya di komponen React:

```jsx
export default function App() {
  return (
    <div className="flex min-h-screen items-center justify-center bg-slate-900">
      <h1 className="text-4xl font-bold text-white">
        Vite + Tailwind <span className="text-sky-400">berhasil!</span>
      </h1>
    </div>
  );
}
```

---

## 4. Opsi C: Dengan PostCSS

Untuk proyek yang sudah memakai PostCSS (misalnya webpack atau build tool lain).

```bash
npm install tailwindcss @tailwindcss/postcss postcss
```

Buat `postcss.config.mjs`:

```js
export default {
  plugins: {
    "@tailwindcss/postcss": {},
  },
};
```

Lalu tambahkan `@import "tailwindcss";` pada file CSS utama Anda.

---

## 5. Dasar-dasar utility class

Tailwind bekerja dengan **utility class**: class kecil yang masing-masing mengatur satu hal.

### Spasi (padding & margin)

| Class | Arti |
|-------|------|
| `p-4` | padding semua sisi |
| `px-4` / `py-2` | padding horizontal / vertikal |
| `m-4` | margin semua sisi |
| `mt-2` / `mb-2` | margin atas / bawah |
| `space-x-4` | jarak horizontal antar anak elemen |

### Warna & teks

```html
<p class="text-lg font-semibold text-emerald-600">Teks hijau tebal</p>
<div class="bg-rose-500 text-white">Latar merah muda</div>
```

### Layout dengan Flexbox

```html
<div class="flex items-center justify-between gap-4">
  <span>Kiri</span>
  <span>Kanan</span>
</div>
```

### Layout dengan Grid

```html
<div class="grid grid-cols-3 gap-4">
  <div class="bg-slate-200 p-4">1</div>
  <div class="bg-slate-200 p-4">2</div>
  <div class="bg-slate-200 p-4">3</div>
</div>
```

### Responsive design

Tailwind memakai pendekatan **mobile-first**. Tambahkan prefix breakpoint untuk layar yang lebih besar:

| Prefix | Lebar minimum |
|--------|---------------|
| `sm:` | 640px |
| `md:` | 768px |
| `lg:` | 1024px |
| `xl:` | 1280px |
| `2xl:` | 1536px |

```html
<!-- 1 kolom di HP, 2 kolom di tablet, 4 kolom di desktop -->
<div class="grid grid-cols-1 gap-4 md:grid-cols-2 lg:grid-cols-4">
  ...
</div>
```

### State (hover, focus, dll.)

```html
<button class="bg-sky-600 hover:bg-sky-700 focus:ring-2 focus:ring-sky-300 active:scale-95">
  Tombol
</button>
```

### Dark mode

```html
<div class="bg-white text-slate-900 dark:bg-slate-900 dark:text-white">
  Otomatis mengikuti tema sistem
</div>
```

---

## 6. Kustomisasi tema

Di Tailwind v4, kustomisasi dilakukan langsung di **CSS** memakai direktif `@theme`, bukan di `tailwind.config.js`.

```css
@import "tailwindcss";

@theme {
  --color-brand: #0ea5e9;
  --color-brand-dark: #0369a1;
  --font-display: "Poppins", sans-serif;
  --breakpoint-3xl: 1920px;
}
```

Setelah itu, variabel tersebut otomatis menjadi utility class:

```html
<h1 class="font-display text-brand">Judul</h1>
<button class="bg-brand hover:bg-brand-dark">Tombol</button>
<div class="3xl:max-w-screen-xl">...</div>
```

---

## 7. Menambah CSS sendiri

### Class komponen dengan `@apply`

```css
@import "tailwindcss";

.btn-primary {
  @apply rounded-lg bg-sky-600 px-4 py-2 font-semibold text-white hover:bg-sky-700;
}
```

### Nilai arbitrer

Jika butuh nilai khusus tanpa membuat tema baru, pakai kurung siku:

```html
<div class="w-[350px] bg-[#1da1f2] mt-[13px]">Nilai bebas</div>
```

> **Tips:** Hindari terlalu banyak `@apply`. Lebih baik buat komponen (React/Vue/partial HTML) agar class tidak diulang-ulang.

---

## 8. Build untuk production

Untuk CLI:

```bash
npx @tailwindcss/cli -i ./src/input.css -o ./public/output.css --minify
```

Untuk Vite:

```bash
npm run build
```

Tailwind hanya memasukkan class yang benar-benar dipakai, sehingga file CSS hasil build biasanya sangat kecil.

---

## 9. Troubleshooting

**Style tidak muncul sama sekali**
- Pastikan `@import "tailwindcss";` ada di file CSS input.
- Pastikan HTML memuat file `output.css` (bukan `input.css`) dan keduanya berada di folder `public` yang sama.
- Pastikan proses `--watch` atau `npm run dev` masih berjalan.

**Class baru tidak berpengaruh**
- Tailwind memindai file sumber secara otomatis, tapi pastikan file Anda tidak masuk `.gitignore` atau berada di luar folder proyek.
- Hindari menyusun nama class secara dinamis seperti `` `bg-${warna}-500` ``. Tailwind tidak bisa mendeteksinya. Tulis nama class lengkap:

  ```js
  // Salah
  const kelas = `bg-${warna}-500`;

  // Benar
  const kelas = warna === "merah" ? "bg-red-500" : "bg-blue-500";
  ```

**Error `Cannot find module '@tailwindcss/cli'`**
- Jalankan ulang `npm install tailwindcss @tailwindcss/cli`.

**Muncul perintah `npx tailwindcss init` di tutorial lain**
- Itu cara Tailwind v3. Di v4, perintah tersebut sudah tidak dipakai. Jika perlu v3, pasang dengan `npm install tailwindcss@3`.

**Ekstensi VS Code**
- Pasang **Tailwind CSS IntelliSense** untuk autocomplete class dan preview warna.

---

## 10. Cheat sheet

```bash
# Instalasi (CLI)
npm install tailwindcss @tailwindcss/cli

# Instalasi (Vite)
npm install tailwindcss @tailwindcss/vite

# Instalasi (PostCSS)
npm install tailwindcss @tailwindcss/postcss postcss

# Dev (CLI)
npx @tailwindcss/cli -i ./src/input.css -o ./public/output.css --watch

# Build production (CLI)
npx @tailwindcss/cli -i ./src/input.css -o ./public/output.css --minify
```

```css
/* src/input.css */
@import "tailwindcss";
```

---

## Langkah selanjutnya

- Pelajari [dokumentasi resmi Tailwind](https://tailwindcss.com/docs)
- Coba komponen siap pakai di [Tailwind Plus](https://tailwindcss.com/plus) atau pustaka seperti daisyUI dan shadcn/ui
- Latihan: buat landing page responsif dengan navbar, hero, kartu fitur, dan footer

Selamat belajar! 🚀
