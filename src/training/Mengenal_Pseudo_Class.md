# Modul Pelatihan: Mengenal Pseudo-class di CSS & Tailwind

Dalam pengembangan antarmuka web (*Frontend*), kita sering kali perlu mengubah gaya visual sebuah elemen ketika elemen tersebut berada dalam kondisi tertentu—misalnya saat ditunjuk mouse, saat diklik, atau berdasarkan urutan posisinya di halaman.

Untuk kebutuhan itulah **Pseudo-class** diciptakan.

---

## 1. Apa itu Pseudo-class?

**Pseudo-class** adalah kata kunci (*keyword*) yang ditambahkan ke selector CSS untuk menentukan **status khusus (special state)** dari elemen yang dipilih.

### Karakteristik Pseudo-class:
* Ditulis menggunakan tanda titik dua satu kali (`:`) setelah nama selector CSS.
* Gaya yang didefinisikan hanya akan aktif ketika kondisi/status elemen tersebut terpenuhi.
* Memungkinkan kita membuat interaksi dinamis tanpa perlu menulis JavaScript.

---

## 2. Cara Kerja Pseudo-class di CSS vs Tailwind CSS

Tailwind CSS memetakan pseudo-class CSS tradisional menjadi **modifier prefix** yang sangat mudah digunakan langsung di dalam kelas HTML.

| Status Elemen | Sintaks CSS Tradisional | Sintaks Tailwind CSS | Penjelasan |
| :--- | :--- | :--- | :--- |
| **Hover** | `button:hover { ... }` | `hover:bg-blue-500` | Aktif saat kursor mouse berada di atas elemen. |
| **Focus** | `input:focus { ... }` | `focus:ring-2` | Aktif saat elemen menerima input/klik keyboard (aktif). |
| **Active** | `button:active { ... }` | `active:scale-95` | Aktif pada milidetik saat elemen sedang diklik. |
| **Disabled** | `input:disabled { ... }` | `disabled:opacity-50` | Aktif saat elemen formulir dalam status dinonaktifkan. |
| **First Child** | `li:first-child { ... }` | `first:border-t-0` | Aktif hanya pada elemen anak pertama di dalam daftar. |
| **Last Child** | `li:last-child { ... }` | `last:border-b-0` | Aktif hanya pada elemen anak terakhir di dalam daftar. |

---

## 3. CSS Pseudo-class vs JavaScript: Mengapa CSS Lebih Unggul untuk Interaksi Tampilan?

Sebagai programmer yang sering fokus pada pengolahan data, wajar jika insting pertama Anda saat membuat efek interaktif adalah menggunakan JavaScript (misal: menambahkan event listener `mouseover` atau `click` untuk mengganti *class*). 

Namun, dalam dunia frontend modern, **menggunakan CSS Pseudo-class untuk interaksi gaya visual jauh lebih direkomendasikan** karena beberapa alasan berikut:

1. **Performa Jauh Lebih Cepat (Zero-lag):**  
   CSS pseudo-class diproses langsung oleh mesin rendering browser (yang ditulis dalam bahasa C++ tingkat rendah), terpisah dari thread JavaScript. JavaScript berjalan pada satu thread tunggal (*Single-threaded Event Loop*). Jika JavaScript Anda sedang sibuk memproses data besar, efek hover tombol yang dibuat dengan JS akan terasa lag/macet. Versi CSS akan selalu mulus (60+ FPS).
   
2. **Kode Lebih Ringkas & Bersih:**  
   Menggunakan JS mengharuskan Anda menulis state penampung (seperti `const isHovered = ref(false)`), menulis event listener (`@mouseenter` dan `@mouseleave`), serta melakukan manipulasi class. Dengan CSS/Tailwind, Anda cukup menambahkan prefix `hover:` tanpa menulis satu baris pun logika JavaScript.

3. **Keamanan Memori (No Memory Leaks):**  
   Ketika Anda menggunakan Event Listener JavaScript pada elemen DOM yang sering dibuat dan dihapus dinamis, Anda harus rajin membersihkannya (*remove event listener*) agar tidak terjadi kebocoran memori browser. CSS menangani siklus hidup ini secara otomatis tanpa resiko kebocoran memori.

---

## 4. Daftar Lengkap Kasus Penggunaan Riil (Use Cases)

Berikut adalah daftar lengkap kasus interaktivitas di web yang **wajib menggunakan CSS pseudo-class**, bukan JavaScript:

### 🌟 A. Interaksi Navigasi & Tombol (Buttons & Navigation)
* **Zebra Striping Tabel:** Mewarnai baris tabel selang-seling agar mudah dibaca.
  * *CSS:* `tr:nth-child(even) td` | *Tailwind:* `even:bg-slate-900/40`
* **Efek Tombol Ditekan:** Memberikan umpan balik instan saat diklik agar terasa responsif.
  * *CSS:* `button:active` | *Tailwind:* `active:scale-95`
* **Indikator Keyboard Tab (Aksesibilitas):** Memberikan border khusus saat user menavigasi web menggunakan keyboard.
  * *CSS:* `a:focus-visible` | *Tailwind:* `focus-visible:ring-2`

### 🌟 B. Validasi & Status Formulir (Forms & Inputs)
* **Status Input Tidak Valid:** Mewarnai merah kolom email secara otomatis jika penulisan alamat email salah.
  * *CSS:* `input:invalid` | *Tailwind:* `invalid:border-rose-500`
* **Menandai Kolom Wajib:** Menampilkan tanda bintang merah (`*`) secara otomatis hanya pada input yang bertipe `required`.
  * *CSS:* `input:required` | *Tailwind:* `required:border-amber-500`
* **Efek Floating Label (Label Melayang):** Label yang otomatis mengecil dan naik ke atas saat kolom input diisi, murni menggunakan CSS tanpa JavaScript.
  * *CSS:* `input:placeholder-shown` | *Tailwind:* `placeholder-shown:translate-y-2`

### 🌟 C. Konten Dinamis Tanpa JS (Interaktivitas CSS Murni)
* **Menu Dropdown (Hover):** Menampilkan menu melayang saat folder di-hover.
  * *CSS:* `.parent:hover .child { display: block; }` | *Tailwind:* gunakan grup modifier `group-hover:block`
* **Deteksi Elemen Anak di Dalamnya:** Mewarnai kotak pembungkus secara dinamis jika salah satu input di dalamnya sedang aktif/diklik.
  * *CSS:* `.box:focus-within` | *Tailwind:* `focus-within:border-indigo-500`
* **Teks Tooltip Melayang:** Menampilkan gelembung info penjelasan saat teks didekati mouse.
  * *CSS:* `.tooltip:hover::after { content: attr(data-tip); }`
* **Menyembunyikan Garis Pemisah Terakhir:** Menghapus garis pembatas border bawah hanya untuk list item terakhir agar tampilan tidak rusak.
  * *CSS:* `li:last-child` | *Tailwind:* `last:border-b-0`

---

## 💡 Perbandingan Kode Langsung: Hover Efek

### ❌ Pendekatan Menggunakan JavaScript (Vue 3):
```vue
<script setup>
import { ref } from 'vue'
const isHovered = ref(false)
</script>

<template>
  <button 
    @mouseenter="isHovered = true" 
    @mouseleave="isHovered = false"
    :class="['px-4 py-2 rounded transition-colors', isHovered ? 'bg-indigo-500' : 'bg-indigo-600']"
  >
    Simpan
  </button>
</template>
```

### ✅ Pendekatan CSS Pseudo-class (Murni Tailwind):
```vue
<template>
  <button class="px-4 py-2 rounded bg-indigo-600 hover:bg-indigo-500 transition-colors">
    Simpan
  </button>
</template>
```
*Hasilnya sama persis, tetapi pendekatan CSS jauh lebih performan, bersih, dan bebas dari overhead reactive state Vue.*
