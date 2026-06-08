# Modul Pelatihan: Mengatur Style & Layout Global (Tailwind CSS v4)

Selamat datang di modul pelatihan pertama! Jika Anda sudah terlalu lama fokus pada pengolahan data (*backend* atau *state logic*) dan terbiasa dengan metode penulisan CSS lama, modul ini akan membantu Anda memahami mengapa format CSS di langkah pertama terlihat berbeda dan jauh lebih modern.

---

## 1. Perubahan Paradigma: Tailwind CSS v3 vs v4

Sebelumnya, di **Tailwind CSS v3**, kita biasa memulai file CSS dengan sintaks seperti ini:
```css
/* FORMAT LAMA (v3) */
@tailwind base;
@tailwind components;
@tailwind utilities;
```
Dan kita terikat pada file konfigurasi JavaScript (`tailwind.config.js`) untuk mengatur kustomisasi tema.

Di **Tailwind CSS v4 (CSS-First)**, semua itu disederhanakan menggunakan standar spesifikasi CSS modern:
```css
/* FORMAT BARU (v4) */
@import "tailwindcss";
```
Sintaks `@import "tailwindcss";` adalah satu-satunya baris yang diperlukan untuk memuat seluruh library Tailwind ke dalam proyek Anda. Semua konfigurasi tambahan sekarang ditulis langsung di file CSS ini menggunakan aturan `@theme`, bukan lagi menggunakan file JavaScript eksternal.

---

## 2. Mengenal Direktif `@apply`

Direktif `@apply` adalah fitur khusus dari Tailwind yang memungkinkan kita untuk menggunakan class-class utilitas Tailwind di dalam deklarasi CSS kustom tradisional.

### Contoh Kasus:
Bayangkan Anda memiliki 10 tombol toolbar di Editor. Jika ditulis dengan class inline biasa, kodenya akan seperti ini:
```html
<button class="w-7 h-7 flex items-center justify-center rounded text-xs text-slate-400 hover:text-slate-200 hover:bg-slate-800 transition-colors cursor-pointer shrink-0">B</button>
<button class="w-7 h-7 flex items-center justify-center rounded text-xs text-slate-400 hover:text-slate-200 hover:bg-slate-800 transition-colors cursor-pointer shrink-0">I</button>
<!-- berulang 10 kali... -->
```
Ini membuat kode HTML Anda sangat panjang dan kotor. 

Untuk mengatasinya, kita buat class CSS kustom bernama `.btn-tool` di file CSS, lalu "menyerap" semua gaya Tailwind tersebut menggunakan `@apply`:
```css
.btn-tool {
  @apply w-7 h-7 flex items-center justify-center rounded text-xs text-slate-400 hover:text-slate-200 hover:bg-slate-800 transition-colors cursor-pointer outline-none shrink-0;
}
```
Sekarang, di file HTML/Vue, Anda cukup menulis:
```html
<button class="btn-tool">B</button>
<button class="btn-tool">I</button>
```

---

## 3. Bedah Kode: Memahami Utilitas yang Di-apply

Mari kita bedah apa saja isi dari class `.btn-tool` yang Anda ketik tadi agar Anda ingat kembali kegunaan masing-masing propertinya:

| Kode Utilitas | Properti CSS Asli | Penjelasan Fungsi |
| :--- | :--- | :--- |
| `w-7 h-7` | `width: 1.75rem; height: 1.75rem;` | Menentukan ukuran lebar dan tinggi tombol sebesar 28px. |
| `flex` | `display: flex;` | Mengaktifkan modul Flexbox pada tombol agar elemen anak (ikon/teks) bisa diatur posisinya dengan mudah. |
| `items-center` | `align-items: center;` | Meratakan elemen anak di dalam tombol secara vertikal tepat di tengah. |
| `justify-content` | `justify-content: center;` | Meratakan elemen anak di dalam tombol secara horizontal tepat di tengah. |
| `rounded` | `border-radius: 0.25rem;` | Membuat sudut tombol sedikit melengkung (4px). |
| `text-xs` | `font-size: 0.75rem;` | Mengatur ukuran teks menjadi ekstra kecil (12px). |
| `text-slate-400` | `color: #94a3b8;` | Mengubah warna teks/ikon bawaan menjadi abu-abu Slate medium. |
| `hover:text-slate-200` | `:hover { color: #e2e8f0; }` | Mengubah warna teks menjadi putih abu-abu saat kursor mouse menunjuk ke tombol. |
| `hover:bg-slate-800` | `:hover { background-color: #1e293b; }` | Memberikan latar belakang abu-abu gelap saat tombol ditunjuk mouse (efek hover). |
| `transition-colors` | `transition-property: color, background...` | Memberikan animasi transisi halus saat terjadi perubahan warna (efek hover tidak kaku). |
| `cursor-pointer` | `cursor: pointer;` | Mengubah bentuk kursor mouse menjadi telunjuk tangan saat berada di atas tombol. |
| `outline-none` | `outline: 2px solid transparent;` | Menghilangkan garis luar biru bawaan browser saat tombol diklik. |
| `shrink-0` | `flex-shrink: 0;` | Mencegah tombol menyusut/gepeng saat ruang toolbar menyempit pada layar kecil. |

---

## 4. Mengapa Kita Menggunakan Pola `.markdown-body ele`?

Pada file `index.css`, kita menulis aturan seperti ini:
```css
.markdown-body h1 {
  @apply text-2xl font-bold border-b border-slate-800 pb-2 mb-4 mt-2 text-slate-100;
}
```

### Kenapa harus dibungkus dalam `.markdown-body h1`? Kenapa tidak langsung menulis `<h1 class="...">`?

1. **HTML Dinamis:**  
   Previewer kita menerima string HTML mentah yang dihasilkan oleh parser `markdown-it`. Kita tidak menulis kode HTML-nya secara manual di template Vue. Parser tersebut menerjemahkan tulisan `# Judul` menjadi `<h1>Judul</h1>` secara otomatis tanpa menyertakan class css apa pun.
   
2. **Selector Keturunan (Descendant Selector):**  
   Dengan menulis `.markdown-body h1`, kita memberi tahu CSS: *"Terapkan gaya `@apply text-2xl...` ini kepada semua tag `<h1>` yang berada DI DALAM elemen yang memiliki class `markdown-body`"*.
   
3. **Isolasi Gaya:**  
   Cara ini mencegah tabrakan gaya. Tag `<h1>` di tempat lain (seperti judul aplikasi di header) tidak akan ikut berubah gayanya karena mereka tidak dibungkus oleh `.markdown-body`.

---

## 🧠 Checkpoint Pelatihan 1

* **Pertanyaan Refleksi:** Mengapa direktif `@apply` sangat penting dalam kasus pembuatan Preview Markdown dinamis ini?
* **Tantangan Mandiri:** Coba lihat properti `.markdown-body blockquote`. Di sana tertulis `border-l-4 border-indigo-500`. Coba tebak properti CSS apa yang direpresentasikan oleh utilitas tersebut! (Petunjuk: properti garis tepi sebelah kiri).
