# Panduan Belajar Mandiri: Membangun MarkLearn

Selamat datang di Buku Panduan **MarkLearn**! File ini dibuat khusus sebagai panduan langkah-demi-langkah bagi Anda untuk mengetik kode dan mempelajari cara membangun aplikasi Markdown Workspace interaktif sendiri dari nol menggunakan Vue 3 dan Tailwind CSS.

---

## 🗺️ Peta Jalan Pembuatan Aplikasi

Kita akan membangun aplikasi ini dalam 6 langkah. Silakan ikuti instruksi, ketik kodenya secara manual di editor Anda, dan tanyakan kepada saya via chat jika ada bagian kode yang membingungkan!

- [Langkah 1: Mengatur Style & Layout Global](#step-1)
- [Langkah 2: Menulis Composable Vue 3 (`useMarkdown.js`)](#step-2)
- [Langkah 3: Membuat Komponen Editor (`Editor.vue`)](#step-3)
- [Langkah 4: Membuat Komponen Preview (`Preview.vue`)](#step-4)
- [Langkah 5: Membuat Komponen Sidebar (`Sidebar.vue`)](#step-5)
- [Langkah 6: Integrasi Akhir di `App.vue`](#step-6)

---

<a id="step-1"></a>
## 🚀 Langkah 1: Mengatur Style & Layout Global

Pada langkah pertama, kita akan menulis aturan styling global di file CSS utama proyek kita. Di sinilah kita mendefinisikan tampilan scrollbar kustom, serta cara mempercantik elemen-elemen HTML (seperti h1, blockquote, tabel) hasil render Markdown menggunakan utilitas `@apply` Tailwind CSS.

### ✍️ Tugas Anda:
1. Buka file **`src/src/index.css`**.
2. Hapus isinya, dan tulis kode CSS-first berikut secara manual:

```css
@import "tailwindcss";

/* 1. KUSTOMISASI TOMBOL EDITOR */
.btn-tool {
  @apply w-7 h-7 flex items-center justify-center rounded text-xs text-slate-400 hover:text-slate-200 hover:bg-slate-800 transition-colors cursor-pointer outline-none shrink-0;
}

/* 2. PENATAAN TYPOGRAPHY PREVIEW MARKDOWN (Markdown Body) */
.markdown-body {
  @apply text-sm leading-relaxed text-slate-300;
}
.markdown-body h1 {
  @apply text-2xl font-bold border-b border-slate-800 pb-2 mb-4 mt-2 text-slate-100;
}
.markdown-body h2 {
  @apply text-lg font-semibold border-b border-slate-800 pb-1 mb-3 mt-6 text-slate-200;
}
.markdown-body h3 {
  @apply text-base font-semibold mb-2 mt-4 text-slate-200;
}
.markdown-body p {
  @apply mb-4 text-slate-300;
}
.markdown-body strong {
  @apply font-bold text-white;
}
.markdown-body em {
  @apply italic;
}
.markdown-body a {
  @apply text-indigo-400 underline hover:text-indigo-300 transition-colors;
}
.markdown-body code {
  @apply px-1.5 py-0.5 bg-slate-950/60 rounded text-rose-400 font-mono text-xs;
}
.markdown-body pre {
  @apply p-4 bg-slate-950/40 border border-slate-800 rounded-xl my-4 overflow-x-auto;
}
.markdown-body pre code {
  @apply p-0 bg-transparent text-slate-300 text-xs;
}
.markdown-body blockquote {
  @apply pl-4 border-l-4 border-indigo-500 bg-slate-950/10 py-1 my-4 text-slate-400 italic rounded-r;
}
.markdown-body ul {
  @apply list-disc pl-5 mb-4 space-y-1 text-slate-300;
}
.markdown-body ol {
  @apply list-decimal pl-5 mb-4 space-y-1 text-slate-300;
}
.markdown-body hr {
  @apply border-slate-800 my-6;
}
.markdown-body table {
  @apply w-full border-collapse my-4 text-xs;
}
.markdown-body th {
  @apply font-bold p-2 bg-slate-950/40 border border-slate-800 text-slate-200 text-left;
}
.markdown-body td {
  @apply p-2 border border-slate-800 text-slate-300;
}
.markdown-body tr:nth-child(even) td {
  @apply bg-slate-950/10;
}
.markdown-body img {
  @apply rounded-xl max-w-full h-auto my-4 border border-slate-800 mx-auto shadow-lg;
}

/* 3. DIAGRAM MERMAID */
.mermaid-diagram svg {
  max-width: 100% !important;
  height: auto !important;
}
```

---

<a id="step-2"></a>
## 🚀 Langkah 2: Menulis Composable Vue 3 (`useMarkdown.js`)

Di langkah ini, kita akan membuat modularisasi logika bisnis aplikasi. Kita akan memanfaatkan reaktivitas Vue 3 (`ref`, `computed`, `watch`) agar status data sinkron dan terpusat.

### 💡 Konsep Penting yang Akan Anda Pelajari:
* **`ref`:** Menjaga variabel agar tetap reaktif sehingga ketika nilainya berubah di JavaScript, UI akan mendeteksi perubahan tersebut dan menggambar ulang elemen secara otomatis.
* **`computed`:** Menghitung nilai dinamis secara otomatis berdasarkan state `ref`. Kelebihannya, ia memiliki cache pintar dan tidak akan menghitung ulang jika data dasar tidak berubah.
* **`watch` (Autosave):** Mengamati perubahan variabel secara terus menerus untuk memicu operasi penyimpanan otomatis ke `localStorage` browser.

### ✍️ Tugas Anda:
1. Buat folder baru bernama `composables` di dalam `src/src/` (jika belum ada).
2. Buat file baru bernama **`src/src/composables/useMarkdown.js`**.
3. Ketik baris kode logika berikut:

```javascript
import { ref, computed, watch } from 'vue'
import MarkdownIt from 'markdown-it'
import DOMPurify from 'dompurify'

// Inisialisasi parser Markdown-It dengan opsi dasar
const md = new MarkdownIt({
  html: true,        // Memperbolehkan tag HTML mentah di dalam tulisan
  linkify: true,     // Mengubah alamat web URL menjadi tautan link secara otomatis
  breaks: true       // Mengubah enter (\n) di editor menjadi baris baru (<br>) di preview
})

export function useMarkdown() {
  // 1. STATE REAKTIF UTAMA (Tempat penyimpanan data mentah)
  const markdownText = ref('# Halo dunia!\n\nMulai menulis sesuatu di sini...')
  const documentTitle = ref('Catatan Belajar Markdown')
  const currentDocId = ref('doc_default')

  // 2. COMPUTED STATE (Data yang dihitung otomatis dari State Utama)
  // Konversi teks Markdown ke HTML aman
  const renderedHtml = computed(() => {
    if (!markdownText.value) return ''
    const rawHtml = md.render(markdownText.value) // Terjemahkan ke HTML mentah
    return DOMPurify.sanitize(rawHtml)            // Bersihkan tag XSS berbahaya
  })

  // Perhitungan Statistik
  const wordCount = computed(() => {
    return markdownText.value ? markdownText.value.trim().split(/\s+/).filter(Boolean).length : 0
  })

  const charCount = computed(() => {
    return markdownText.value ? markdownText.value.length : 0
  })

  const readTime = computed(() => {
    const wpm = 200 // Rata-rata kecepatan membaca kata per menit
    const minutes = Math.ceil(wordCount.value / wpm)
    return minutes <= 1 ? '1 menit' : `${minutes} menit`
  })

  // 3. LOGIKA STORAGE (Penyimpanan Lokal Browser)
  const loadSavedNote = () => {
    const saved = localStorage.getItem('marklearn_default_note')
    if (saved) {
      const data = JSON.parse(saved)
      markdownText.value = data.content
      documentTitle.value = data.title
    }
  }

  const saveNote = () => {
    const data = {
      title: documentTitle.value,
      content: markdownText.value,
      updatedAt: new Date().toISOString()
    }
    localStorage.setItem('marklearn_default_note', JSON.stringify(data))
  }

  // Pemicu otomatis simpan setiap kali isi teks atau judul catatan diubah
  watch([markdownText, documentTitle], () => {
    saveNote()
  })

  // Kembalikan objek agar bisa digunakan di file Vue lainnya
  return {
    markdownText,
    documentTitle,
    currentDocId,
    renderedHtml,
    wordCount,
    charCount,
    readTime,
    loadSavedNote,
    saveNote
  }
}
```

---

<a id="step-3"></a>
## 🚀 Langkah 3: Membuat Komponen Editor (`Editor.vue`)

Di langkah ini, Anda akan membangun input workspace editor teks. Di sini Anda akan belajar memanipulasi kursor input (*Cursor Selection*) dan menyelaraskan scroll nomor baris.

### 💡 Konsep Penting yang Akan Anda Pelajari:
* **`selectionStart` & `selectionEnd`:** Properti DOM bawaan untuk mendeteksi di karakter keberapa kursor aktif berada, atau bagian teks mana yang sedang diblok oleh mouse user.
* **`nextTick`:** Fungsi Vue untuk menunda pengeksekusian kode JavaScript berikutnya hingga Vue selesai merender ulang perubahan UI ke layar DOM asli.

### ✍️ Tugas Anda:
1. Buat file baru bernama **`src/src/components/Editor.vue`**.
2. Ketik kode editor berikut:

```vue
<script setup>
import { ref, onMounted, watch, nextTick } from 'vue'

const props = defineProps({
  modelValue: { type: String, required: true },
  title: { type: String, required: true },
  wordCount: { type: Number, default: 0 },
  charCount: { type: Number, default: 0 },
  readTime: { type: String, default: '1 menit' }
})

const emit = defineEmits(['update:modelValue', 'update:title'])

const textareaRef = ref(null)
const gutterRef = ref(null)
const lines = ref([1])

// 1. SINKRONISASI SCROLL: Menyamakan scroll nomor baris dengan textarea
const syncScroll = () => {
  if (textareaRef.value && gutterRef.value) {
    gutterRef.value.scrollTop = textareaRef.value.scrollTop
  }
}

// 2. MENGHITUNG BARIS: Memecah baris baru berdasarkan karakter enter (\n)
const calculateLines = (text) => {
  const lineCount = text.split('\n').length
  lines.value = Array.from({ length: Math.max(lineCount, 1) }, (_, i) => i + 1)
}

watch(() => props.modelValue, (newVal) => {
  calculateLines(newVal)
})

onMounted(() => {
  calculateLines(props.modelValue)
})

// 3. LOGIKA PENYISIPAN FORMAT (Toolbar Shortcut)
const insertSyntax = (prefix, suffix = '', defaultValue = 'teks') => {
  const textarea = textareaRef.value
  if (!textarea) return

  const start = textarea.selectionStart
  const end = textarea.selectionEnd
  const text = textarea.value
  const selectedText = text.substring(start, end)
  
  // Bungkus teks yang diseleksi dengan format markdown kustom
  const replacement = prefix + (selectedText || defaultValue) + suffix

  // Ganti teks lama dengan versi berformat baru
  const newText = text.substring(0, start) + replacement + text.substring(end)
  emit('update:modelValue', newText)

  // Kembalikan fokus kursor agar user bisa langsung lanjut mengetik tanpa klik ulang
  nextTick(() => {
    textarea.focus()
    textarea.setSelectionRange(
      start + prefix.length, 
      start + prefix.length + (selectedText || defaultValue).length
    )
  })
}
</script>

<template>
  <div class="h-full flex flex-col bg-slate-900 border-r border-slate-800">
    
    <!-- Input Judul Catatan -->
    <div class="flex items-center justify-between px-4 py-3 border-b border-slate-800 bg-slate-950/20">
      <input 
        type="text" 
        :value="title" 
        @input="$emit('update:title', $event.target.value)"
        class="bg-transparent border border-transparent hover:border-slate-800 focus:border-indigo-500 focus:ring-1 focus:ring-indigo-500 rounded px-2 py-0.5 text-sm font-semibold text-slate-100 outline-none w-full transition-all duration-200"
        placeholder="Nama Catatan..."
      />
    </div>

    <!-- Toolbar Formatting -->
    <div class="flex items-center gap-1.5 px-3 py-1.5 bg-slate-950/20 border-b border-slate-800 overflow-x-auto">
      <button @click="insertSyntax('**', '**', 'tebal')" class="btn-tool" title="Tebal">B</button>
      <button @click="insertSyntax('*', '*', 'miring')" class="btn-tool italic" title="Miring">I</button>
      <button @click="insertSyntax('~~', '~~', 'coret')" class="btn-tool line-through" title="Coret">S</button>
      
      <div class="w-px h-4 bg-slate-800 mx-1"></div>
      
      <button @click="insertSyntax('# ', '', 'Judul 1')" class="btn-tool font-bold text-xs">H1</button>
      <button @click="insertSyntax('## ', '', 'Judul 2')" class="btn-tool font-bold text-xs">H2</button>
      <button @click="insertSyntax('### ', '', 'Judul 3')" class="btn-tool font-bold text-xs">H3</button>
      
      <div class="w-px h-4 bg-slate-800 mx-1"></div>

      <button @click="insertSyntax('[', '](https://)', 'Tautan')" class="btn-tool text-xs">Link</button>
      <button @click="insertSyntax('![Gambar](', ')', 'https://')" class="btn-tool text-xs">Image</button>
      <button @click="insertSyntax('> ', '', 'Kutipan')" class="btn-tool text-xs">Quote</button>
      <button @click="insertSyntax('```javascript\n', '\n```', '// kode')" class="btn-tool text-xs">Code</button>
      
      <div class="w-px h-4 bg-slate-800 mx-1"></div>
      
      <!-- Pintasan Diagram Mermaid -->
      <button 
        @click="insertSyntax('```mermaid\ngraph TD\n    A[Mulai] --> B[Proses]\n    B --> C{Selesai?}\n    C -- Ya --> D[Selesai]\n    C -- Tidak --> B\n```\n', '', '')"
        class="px-2 py-0.5 rounded text-[10px] bg-indigo-900/50 hover:bg-indigo-900 text-indigo-200 border border-indigo-700/50 transition-colors"
      >
        + Diagram Mermaid
      </button>
    </div>

    <!-- Area Input & Gutter Nomor Baris -->
    <div class="flex-1 flex overflow-hidden relative">
      <!-- Kolom Nomor Baris (Gutter) -->
      <div 
        ref="gutterRef" 
        class="w-10 select-none text-right pr-2 pt-4 font-mono text-xs leading-6 text-slate-700 bg-slate-950/40 overflow-hidden"
      >
        <div v-for="line in lines" :key="line" class="h-6">{{ line }}</div>
      </div>

      <!-- Textarea Editor -->
      <textarea
        ref="textareaRef"
        :value="modelValue"
        @input="emit('update:modelValue', $event.target.value)"
        @scroll="syncScroll"
        class="flex-1 resize-none bg-transparent p-4 pt-4 outline-none font-mono text-xs leading-6 text-slate-300 overflow-y-auto w-full"
        placeholder="Ketik teks Markdown di sini..."
      ></textarea>
    </div>

    <!-- Footer Statistik -->
    <div class="flex items-center justify-between px-4 py-2 border-t border-slate-800 bg-slate-950/30 text-slate-500 text-[10px]">
      <div class="flex items-center gap-4">
        <span>Karakter: <strong class="text-slate-400 font-semibold">{{ charCount }}</strong></span>
        <span>Kata: <strong class="text-slate-400 font-semibold">{{ wordCount }}</strong></span>
      </div>
      <div>
        <span>Estimasi Baca: <strong class="text-slate-400 font-semibold">{{ readTime }}</strong></span>
      </div>
    </div>

  </div>
</template>
```

---

<a id="step-4"></a>
## 🚀 Langkah 4: Membuat Komponen Preview & Mermaid (`Preview.vue`)

Di langkah ini, kita akan membuat renderer. Tantangan utama di sini adalah bagaimana cara menerjemahkan diagram berbasis tulisan (`mermaid`) menjadi grafik SVG secara dinamis di dalam daur hidup Vue (*Vue Lifecycle*).

### 💡 Konsep Penting yang Akan Anda Pelajari:
* **Dynamic DOM Manipulation:** Kita memindai elemen HTML yang baru dirender. Jika ditemukan tag `<code class="language-mermaid">`, kita mengambil sintaks kodenya lalu memanggil fungsi pustaka `mermaid.render()` untuk menggantinya secara langsung dengan output SVG asli.
* **Error Handling (Try-Catch):** Menulis kode diagram rawan kesalahan tik (misal lupa tanda kurung). Jika rendering gagal, kita menangkap error tersebut dengan blok `catch` agar thread JavaScript tidak lumpuh, melainkan menampilkan panel pemberitahuan visual kustom.

### ✍️ Tugas Anda:
1. Buat file baru bernama **`src/src/components/Preview.vue`**.
2. Ketik kode pratinjau berikut:

```vue
<script setup>
import { watch, nextTick, ref, onMounted } from 'vue'
import mermaid from 'mermaid'

const props = defineProps({
  html: { type: String, required: true },
  theme: { type: String, default: 'dark' }
})

const previewContainer = ref(null)

// 1. INISIALISASI MESIN MERMAID
const initMermaid = () => {
  mermaid.initialize({
    startOnLoad: false,
    theme: props.theme === 'dark' ? 'dark' : 'default',
    securityLevel: 'loose',
    themeVariables: {
      fontFamily: 'Inter, system-ui, sans-serif',
      fontSize: '13px'
    }
  })
}

// 2. SCAN DAN GENERATE DIAGRAM
const renderMermaidDiagrams = async () => {
  if (!previewContainer.value) return

  // Cari blok kode yang dihasilkan oleh markdown-it untuk diagram mermaid
  const blocks = previewContainer.value.querySelectorAll('pre > code.language-mermaid')
  if (blocks.length === 0) return

  initMermaid()

  for (let i = 0; i < blocks.length; i++) {
    const codeEl = blocks[i]
    const preEl = codeEl.parentElement
    const codeText = codeEl.textContent.trim()
    const id = `mermaid-svg-${Date.now()}-${i}` // Beri ID unik agar tidak konflik

    const wrapper = document.createElement('div')
    wrapper.className = 'mermaid-diagram flex justify-center py-4 bg-slate-950/20 border border-slate-800 rounded-xl my-4 overflow-x-auto'

    try {
      // Panggil parser asinkron Mermaid untuk menggambar SVG
      const { svg } = await mermaid.render(id, codeText)
      wrapper.innerHTML = svg

      // Tukar blok teks kode dengan tag SVG diagram visual
      if (preEl && preEl.parentNode) {
        preEl.parentNode.replaceChild(wrapper, preEl)
      }
    } catch (err) {
      console.error('Mermaid rendering failed:', err)

      // Hapus sisa cache SVG error di body DOM (jika ditinggalkan oleh Mermaid)
      const badSvg = document.getElementById(id)
      if (badSvg) badSvg.remove()

      // Tampilkan kotak peringatan error visual kepada pengguna
      wrapper.innerHTML = `
        <div class="p-4 bg-rose-950/20 border border-rose-900/50 rounded-lg text-rose-400 text-xs w-full max-w-lg mx-auto">
          <div class="font-bold mb-1 flex items-center gap-1.5">
            <span>⚠️ Kesalahan Sintaks Diagram</span>
          </div>
          <p class="mb-2 text-rose-500">Periksa kembali penulisan diagram Mermaid Anda. Berikut baris kodenya:</p>
          <pre class="bg-rose-950/40 p-2 rounded text-[10px] font-mono overflow-x-auto text-rose-300">${escapeHtml(codeText)}</pre>
        </div>
      `
      if (preEl && preEl.parentNode) {
        preEl.parentNode.replaceChild(wrapper, preEl)
      }
    }
  }
}

const escapeHtml = (unsafe) => {
  return unsafe
    .replace(/&/g, "&amp;")
    .replace(/</g, "&lt;")
    .replace(/>/g, "&gt;")
}

// Pantau perubahan HTML atau tema warna untuk memicu render ulang diagram
watch(() => props.html, async () => {
  await nextTick()
  await renderMermaidDiagrams()
})

watch(() => props.theme, async () => {
  await nextTick()
  await renderMermaidDiagrams()
})

onMounted(async () => {
  await nextTick()
  await renderMermaidDiagrams()
})
</script>

<template>
  <div class="h-full overflow-y-auto p-6 bg-slate-900 border-slate-800 transition-colors duration-300">
    <!-- Kontainer artikel yang diikat ke HTML ter-render -->
    <article 
      ref="previewContainer" 
      class="markdown-body prose max-w-3xl mx-auto"
      v-html="html"
    ></article>
  </div>
</template>
```

---

<a id="step-5"></a>
## 🚀 Langkah 5: Membuat Komponen Sidebar (`Sidebar.vue`)

Di langkah ini, Anda akan membuat navigasi panel kiri. Sidebar ini memiliki tab untuk mengelompokkan Materi Pelajaran Belajar, Catatan Workspace Anda, dan Contekan Rujukan Cepat.

### ✍️ Tugas Anda:
1. Buat file baru bernama **`src/src/components/Sidebar.vue`**.
2. Ketik kode sidebar berikut:

```vue
<script setup>
import { ref } from 'vue'

const props = defineProps({
  currentDocId: { type: String, default: null }
})

const emit = defineEmits(['load-tutorial', 'create-document', 'select-default'])

const activeTab = ref('lessons')

// 1. DATA MATERI BELAJAR (Kurikulum)
const lessons = [
  { id: 'dasar', title: '1. Pengenalan Dasar', desc: 'Belajar Heading, Bold, dan Italic.' },
  { id: 'list', title: '2. List & Kutipan', desc: 'Membuat unordered list, checklist, dan blockquote.' },
  { id: 'code', title: '3. Kode & Tautan', desc: 'Menulis blok kode pemrograman dan link.' },
  { id: 'table', title: '4. Tabel & Pemisah', desc: 'Menyusun tabel terstruktur di Markdown.' },
  { id: 'mermaid', title: '5. Diagram Visual', desc: 'Menggambar flowchart menggunakan teks Mermaid.' }
]

// 2. DATA CONTEKAN
const cheatsheet = [
  { label: 'Judul Utama', syntax: '# Judul' },
  { label: 'Teks Tebal', syntax: '**tebal**' },
  { label: 'Teks Miring', syntax: '*miring*' },
  { label: 'Kutipan', syntax: '> Kalimat Kutipan' },
  { label: 'Daftar Poin', syntax: '- Item Baru' },
  { label: 'Checklist', syntax: '- [ ] Tugas Baru' },
  { label: 'Blok Kode', syntax: '\`\`\`javascript\ncode\n\`\`\`' },
  { label: 'Diagram', syntax: '\`\`\`mermaid\ngraph TD...\n\`\`\`' }
]
</script>

<template>
  <div class="h-full flex flex-col bg-slate-950/40 text-slate-300">
    
    <!-- Logo Hub -->
    <div class="p-4 border-b border-slate-800 bg-slate-950/20">
      <h2 class="text-sm font-bold text-white tracking-wider">
        <span>✨ MarkLearn Hub</span>
      </h2>
      <p class="text-[10px] text-slate-500 mt-0.5">Belajar Markdown & Visualisasi</p>
    </div>

    <!-- Tombol Navigasi Tab -->
    <div class="grid grid-cols-3 border-b border-slate-800 text-[11px] font-semibold bg-slate-950/10">
      <button 
        @click="activeTab = 'lessons'"
        :class="['py-2.5 text-center border-b-2 transition-colors cursor-pointer', 
          activeTab === 'lessons' ? 'border-indigo-500 text-white' : 'border-transparent text-slate-500 hover:text-slate-300']"
      >
        Belajar
      </button>
      <button 
        @click="activeTab = 'docs'"
        :class="['py-2.5 text-center border-b-2 transition-colors cursor-pointer', 
          activeTab === 'docs' ? 'border-indigo-500 text-white' : 'border-transparent text-slate-500 hover:text-slate-300']"
      >
        Workspace
      </button>
      <button 
        @click="activeTab = 'cheatsheet'"
        :class="['py-2.5 text-center border-b-2 transition-colors cursor-pointer', 
          activeTab === 'cheatsheet' ? 'border-indigo-500 text-white' : 'border-transparent text-slate-500 hover:text-slate-300']"
      >
        Contekan
      </button>
    </div>

    <!-- Area Konten Tab -->
    <div class="flex-1 overflow-y-auto p-3 space-y-3">
      
      <!-- PANEL BELAJAR -->
      <div v-if="activeTab === 'lessons'" class="space-y-2">
        <div class="px-1 py-0.5 mb-1">
          <span class="text-[10px] font-bold text-slate-500 uppercase tracking-widest">Daftar Materi</span>
        </div>

        <div 
          v-for="lesson in lessons" 
          :key="lesson.id"
          @click="$emit('load-tutorial', lesson.id)"
          class="p-2.5 rounded-lg border border-slate-850 hover:border-slate-700 bg-slate-900/40 hover:bg-slate-900 transition-all cursor-pointer group"
        >
          <h4 class="text-xs font-bold text-slate-200 group-hover:text-indigo-400 transition-colors">{{ lesson.title }}</h4>
          <p class="text-[10px] text-slate-500 mt-1 leading-relaxed">{{ lesson.desc }}</p>
        </div>
      </div>

      <!-- PANEL CATATAN -->
      <div v-if="activeTab === 'docs'" class="space-y-3">
        <button 
          @click="$emit('create-document')"
          class="w-full py-2 px-3 rounded-lg bg-indigo-600 hover:bg-indigo-500 text-white text-xs font-bold transition-colors shadow shadow-indigo-950/20 cursor-pointer"
        >
          + Buat Catatan Baru
        </button>

        <div class="pt-2">
          <div 
            @click="$emit('select-default')"
            :class="['p-2 rounded-lg text-xs cursor-pointer transition-colors', 
              currentDocId === 'doc_default' ? 'bg-slate-800 text-white font-semibold' : 'text-slate-400 hover:bg-slate-900/50']"
          >
            📝 Catatan Default (Autosave)
          </div>
        </div>
      </div>

      <!-- PANEL CONTEKAN -->
      <div v-if="activeTab === 'cheatsheet'" class="space-y-2.5">
        <div class="px-1 py-0.5 mb-1">
          <span class="text-[10px] font-bold text-slate-500 uppercase tracking-widest">Referensi Cepat</span>
        </div>

        <div 
          v-for="(item, idx) in cheatsheet" 
          :key="idx" 
          class="p-2 rounded-lg bg-slate-900/30 border border-slate-850"
        >
          <div class="text-[10px] font-bold text-slate-400 mb-1">{{ item.label }}</div>
          <pre class="bg-slate-950 p-1.5 rounded font-mono text-[9px] text-indigo-300 overflow-x-auto">{{ item.syntax }}</pre>
        </div>
      </div>

    </div>

    <!-- Footer -->
    <div class="p-3 border-t border-slate-800 text-center text-[9px] text-slate-600 font-semibold uppercase tracking-widest">
      MarkLearn v1.0
    </div>

  </div>
</template>
```

---

<a id="step-6"></a>
## 🚀 Langkah 6: Integrasi Akhir di `App.vue`

Ini adalah tahap penutup. Kita akan menghubungkan composable state [useMarkdown.js](file:///TUTORIAL.md#step-2) dan memasang komponen anak ke dalam kerangka tata letak [App.vue](file:///TUTORIAL.md#step-1) yang kita buat di langkah pertama.

### ✍️ Tugas Anda:
1. Buka file **`src/src/App.vue`**.
2. Hapus isinya, dan ketik kode integrasi akhir berikut secara manual:

```vue
<script setup>
import { ref, onMounted } from 'vue'
import { useMarkdown } from './composables/useMarkdown'
import Sidebar from './components/Sidebar.vue'
import Editor from './components/Editor.vue'
import Preview from './components/Preview.vue'

// Instansiasi modular logic
const {
  markdownText,
  documentTitle,
  currentDocId,
  renderedHtml,
  wordCount,
  charCount,
  readTime,
  loadSavedNote,
  saveNote
} = useMarkdown()

const theme = ref('dark')
const layoutMode = ref('split') // edit, split, preview

// Simpanan data teks Markdown untuk setiap materi pelajaran
const lessonTemplates = {
  dasar: `# Belajar Markdown: Dasar-Dasar

Selamat datang! Di sini Anda bisa langsung mencoba menulis Markdown.

## 1. Membuat Judul (Headings)
Gunakan tanda pagar (\`#\`) di depan judul:
# H1 - Judul Utama
## H2 - Sub-Judul
### H3 - Judul Bagian

## 2. Tebal & Miring
* *Teks miring*: Gunakan satu asterisk \`*miring*\`
* **Teks tebal**: Gunakan dua asterisk \`**tebal**\`
* ***Tebal & miring***: Gunakan tiga asterisk \`***tebal & miring***\`
* ~~Coret teks~~: Gunakan dua tilde \`~~coret~~\`

---
*Tugas Anda:* Cobalah ubah kata ini menjadi **TEBAL** di editor sebelah kiri dan lihat perubahannya di kanan!`,

  list: `# List & Kutipan (Blockquotes)

## 1. Daftar Tidak Berurutan (Unordered List)
Gunakan tanda strip (\`-\`) atau bintang (\`*\`):
- Susu sapi
- Telur ayam
  - Sub-item (tambahkan tab/spasi di depannya)

## 2. Daftar Berurutan (Ordered List)
Gunakan angka diikuti titik (\`1.\`):
1. Membaca materi
2. Mencoba di editor

## 3. Checklist Tugas (Task List)
Gunakan \`- [ ]\` atau \`- [x]\` untuk yang sudah selesai:
- [x] Menyelesaikan materi dasar
- [ ] Menyelesaikan materi list ini

## 4. Kutipan (Blockquote)
Gunakan tanda \`>\` di depan kalimat:
> "Belajar coding adalah proses membangun ingatan otot (muscle memory) melalui praktek langsung."

---
*Tugas Anda:* Ubah checklist kedua di atas menjadi tercentang dengan mengganti \`[ ]\` menjadi \`[x]\`!`,

  code: `# Kode & Tautan (Links)

## 1. Kode Inline
Gunakan backtick tunggal (\` \` \`) untuk menulis kode di dalam kalimat.
Contoh: Jalankan perintah \`npm run dev\` di terminal.

## 2. Blok Kode (Code Block)
Gunakan tiga backtick (\`\`\`) di baris pembuka dan penutup. Tulis nama bahasa pemrograman (seperti \`javascript\` atau \`html\`) untuk pewarnaan sintaks:

\`\`\`javascript
function hitung(a, b) {
  return a + b;
}
console.log(hitung(5, 10));
\`\`\`

## 3. Tautan Link
Gunakan format \`[Teks Tautan](URL)\`:
Kunjungi [Google](https://www.google.com) untuk mencari referensi.

---
*Tugas Anda:* Buatlah satu blok kode kustom berisi kode HTML \`<h1>Hello World</h1>\`!`,

  table: `# Tabel & Garis Pemisah

Tabel Markdown dibuat menggunakan pipa (\`|\`) untuk pembatas kolom dan garis datar (\`-\`) untuk memisahkan baris judul.

| Nama Materi | Status | Deskripsi |
| :--- | :---: | ---: |
| Materi Dasar | Selesai | Pelajaran H1, tebal, miring |
| Materi List | Selesai | Pelajaran daftar tugas |
| Materi Diagram | Belum | Menggunakan Mermaid |

> **Tips Perataan Kolom (Alignment):**
> * \`:---\` = Rata Kiri
> * \`---:\` = Rata Kanan
> * \`:---:\` = Rata Tengah

---
*Tugas Anda:* Tambahkan satu baris baru pada tabel di atas untuk materi "Export" dengan status "Belum"!`,

  mermaid: `# Diagram Visual dengan Mermaid.js

Mermaid memungkinkan Anda menggambar diagram alur menggunakan teks biasa di dalam blok kode \`mermaid\`!

## 1. Flowchart Sederhana (TD = Top-Down)
\`\`\`mermaid
graph TD
    A[Mulai Belajar] --> B{Paham?}
    B -- Ya --> C[Lanjut Coding]
    B -- Tidak --> D[Baca Ulang]
    D --> A
\`\`\`

## 2. Flowchart Mendatar (LR = Left-to-Right)
\`\`\`mermaid
graph LR
    Input[Data Masuk] --> Proses[Pengolahan]
    Proses --> Output[Laporan Jadi]
\`\`\`

---
*Tugas Anda:* Cobalah ubah diagram Top-Down (\`TD\`) di atas menjadi Left-to-Right (\`LR\`) dengan mengedit teksnya!`
}

// Handler memuat materi kurikulum
const handleLoadTutorial = (lessonId) => {
  const content = lessonTemplates[lessonId]
  if (content) {
    markdownText.value = content
    documentTitle.value = `Materi: ${lessonId.toUpperCase()}`
    currentDocId.value = `tuto_${lessonId}`
  }
}

// Handler membuat dokumen baru kosong
const handleCreateDocument = () => {
  markdownText.value = '# Catatan Baru\n\nMulai menulis di sini...'
  documentTitle.value = 'Catatan Baru'
  currentDocId.value = 'doc_custom'
}

// Handler kembali ke Catatan Default
const handleSelectDefault = () => {
  currentDocId.value = 'doc_default'
  loadSavedNote()
}

// Menyalin teks markdown ke clipboard
const copyMarkdown = async () => {
  try {
    await navigator.clipboard.writeText(markdownText.value)
    alert('Sintaks Markdown berhasil disalin!')
  } catch (err) {
    console.error('Failed to copy text: ', err)
  }
}

onMounted(() => {
  // Muat catatan tersimpan dari localStorage saat aplikasi dijalankan
  loadSavedNote()
})
</script>

<template>
  <div class="h-screen w-screen flex flex-col overflow-hidden bg-slate-900 text-slate-100 font-sans transition-colors duration-300">
    
    <!-- 1. HEADER UTAMA -->
    <header class="h-16 flex items-center justify-between px-6 border-b border-slate-800 bg-slate-950/40 shrink-0 select-none">
      
      <!-- Sisi Kiri: Judul Catatan Aktif -->
      <div class="flex items-center gap-3">
        <div class="p-2 rounded-xl bg-gradient-to-tr from-indigo-600 to-indigo-400 text-white font-bold shadow-md shadow-indigo-950/20">
          ML
        </div>
        <div class="flex items-center gap-2">
          <span class="text-sm font-bold text-slate-200">Workspace</span>
          <span class="text-slate-700">/</span>
          <span class="text-xs font-medium text-slate-400 truncate max-w-[200px]">{{ documentTitle }}</span>
        </div>
      </div>

      <!-- Sisi Tengah: Layout Toggles (Edit / Split / Preview) -->
      <div class="flex items-center bg-slate-800/80 p-1 rounded-xl border border-slate-700/40">
        <button 
          @click="layoutMode = 'edit'"
          :class="['px-3 py-1.5 rounded-lg text-xs font-semibold transition-all duration-200 cursor-pointer',
            layoutMode === 'edit' ? 'bg-slate-700 text-white shadow-sm' : 'text-slate-400 hover:text-slate-200']"
        >
          Editor
        </button>
        <button 
          @click="layoutMode = 'split'"
          :class="['px-3 py-1.5 rounded-lg text-xs font-semibold transition-all duration-200 cursor-pointer',
            layoutMode === 'split' ? 'bg-slate-700 text-white shadow-sm' : 'text-slate-400 hover:text-slate-200']"
        >
          Belah
        </button>
        <button 
          @click="layoutMode = 'preview'"
          :class="['px-3 py-1.5 rounded-lg text-xs font-semibold transition-all duration-200 cursor-pointer',
            layoutMode === 'preview' ? 'bg-slate-700 text-white shadow-sm' : 'text-slate-400 hover:text-slate-200']"
        >
          Preview
        </button>
      </div>

      <!-- Sisi Kanan: Switch Tema & Aksi Salin -->
      <div class="flex items-center gap-2">
        <button 
          @click="theme = theme === 'dark' ? 'light' : 'dark'"
          class="p-2 rounded-xl text-slate-400 hover:text-slate-200 hover:bg-slate-800 transition-all duration-200 cursor-pointer text-xs"
        >
          <span>{{ theme === 'dark' ? '☀️ Light' : '🌙 Dark' }}</span>
        </button>
        <button 
          @click="copyMarkdown"
          class="py-1.5 px-3 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 text-xs font-semibold transition-all duration-200 cursor-pointer border border-slate-700/40"
        >
          Salin MD
        </button>
      </div>

    </header>

    <!-- 2. AREA LAYOUT UTAMA (Kiri: Sidebar, Kanan: Workspace) -->
    <div class="flex-1 flex overflow-hidden">
      
      <!-- Panel Kiri: Sidebar -->
      <aside class="w-72 shrink-0 h-full border-r border-slate-800 bg-slate-950/20">
        <Sidebar 
          :currentDocId="currentDocId"
          @load-tutorial="handleLoadTutorial"
          @create-document="handleCreateDocument"
          @select-default="handleSelectDefault"
        />
      </aside>

      <!-- Panel Kanan: Workspace Grid -->
      <main class="flex-1 grid grid-cols-2 h-full">
        
        <!-- Kolom Editor -->
        <section 
          v-show="layoutMode === 'edit' || layoutMode === 'split'"
          :class="['h-full min-w-0 transition-all duration-300', 
            layoutMode === 'edit' ? 'col-span-2' : 'col-span-1']"
        >
          <Editor 
            v-model="markdownText"
            v-model:title="documentTitle"
            :wordCount="wordCount"
            :charCount="charCount"
            :readTime="readTime"
          />
        </section>

        <!-- Kolom Preview -->
        <section 
          v-show="layoutMode === 'preview' || layoutMode === 'split'"
          :class="['h-full min-w-0 transition-all duration-300', 
            layoutMode === 'preview' ? 'col-span-2' : 'col-span-1']"
        >
          <Preview 
            :html="renderedHtml"
            :theme="theme"
          />
        </section>

      </main>

    </div>
  </div>
</template>
```

---

## 🛠️ Cara Mulai Mengerjakannya Secara Manual:

1. Anda sekarang bisa membuka file **`TUTORIAL.md`** di tab editor Anda agar panduan ini tetap terbuka di samping Anda.
2. Buka file **`src/src/index.css`** dan mulailah mengetik kode yang tercantum pada [Langkah 1](#step-1).
3. Setelah Langkah 1 selesai, ikuti langkah-langkah berikutnya hingga Langkah 6.
4. Di sela-sela penulisan, silakan kirim chat kepada saya kapan saja jika Anda mendapati error, ingin penjelasan mengapa suatu baris kode ditulis, atau membutuhkan bantuan apa pun. Saya di sini siap mendampingi Anda belajar!
