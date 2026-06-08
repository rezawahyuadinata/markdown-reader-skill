# Modul Pelatihan: Menjembatani Logika Backend ke Frontend (Reaktivitas & State)

Bagi pengembang yang memiliki latar belakang *backend* yang kuat, wajar jika logika *frontend* modern terasa membingungkan. Di backend, logika berjalan secara **linier dan prosedural** (Request datang -> Ambil DB -> Olah -> Kirim Response -> Selesai/Stateless).

Namun di frontend, logika berjalan secara **Deklaratif, Stateful (Menyimpan Status di Memori), dan Reaktif (Event-Driven)**.

Modul ini dirancang khusus untuk memetakan pemahaman backend Anda ke dalam arsitektur logika frontend.

---

## 1. Perbedaan Paradigma Berpikir

Mari kita bandingkan siklus hidup eksekusi kode antara backend dan frontend:

### A. Model Mental Backend (Linear & Stateless)
Setiap eksekusi memiliki titik mulai dan akhir yang jelas.

```mermaid
graph LR
    Req[1. Request Masuk] --> DB[2. Ambil & Olah Data]
    DB --> Res[3. Kirim Response]
    Res --> Done[4. Memori Dihapus / Stateless]
```

### B. Model Mental Frontend (Siklus Reaktif & Stateful)
Aplikasi di browser tidak pernah mati (tetap hidup di memori RAM browser) dan selalu menunggu aksi dari pengguna.

```mermaid
graph TD
    State[1. State / Data Terpusat] --> Render[2. Render UI otomatis]
    Render --> UI[3. Tampilan Halaman]
    UI --> User[4. Aksi User / Event: Ketik, Klik]
    User --> Logic[5. Event Handler mengubah State]
    Logic --> State
```
*Siklus ini terus berputar secara real-time selama tab browser belum ditutup.*

---

## 2. Pemetaan Konsep: Backend vs Frontend

Untuk mempermudah logika, mari kita petakan konsep backend yang Anda pahami ke padanannya di frontend:

| Konsep di Backend | Padanan di Frontend | Cara Kerja / Penjelasannya |
| :--- | :--- | :--- |
| **Database (Data Source)** | **State (`ref` / `reactive`)** | Sumber kebenaran tunggal (*single source of truth*) data aplikasi saat itu. Data disimpan sementara di memori RAM browser. |
| **Query / Data Processor** | **Computed Property** | Fungsi yang memproses State mentah menjadi data siap tampil. Jika State mentah tidak berubah, fungsi ini tidak akan dihitung ulang (menggunakan cache). |
| **HTML Template / View engine** | **Virtual DOM (`<template>`)** | Kerangka tampilan yang diikat (*data-binding*) ke State. Ketika State berubah, tampilan otomatis digambar ulang oleh framework. |
| **API Route / Controller** | **Event Handler (`@click`, `@input`)** | Fungsi JavaScript yang mendengarkan aksi user di layar dan bertugas mengubah nilai State. |

---

## 3. Rahasia Besar Frontend: Sistem Reaktivitas (Reactivity)

Kenapa di Vue kita tidak perlu menulis kode manual seperti `document.getElementById('preview').innerHTML = html` setiap kali user mengetik?

Itu berkat **Reaktivitas (Reactivity)**.

### Cara Kerja Reaktivitas (Vue `ref` & JS Proxy):
Saat Anda membuat variabel reaktif menggunakan `const markdownText = ref('')`, Vue diam-diam membungkus objek tersebut menggunakan **JavaScript Proxy** (Getter & Setter).

1. **Getter (Tracking):** Saat elemen HTML `<article v-html="renderedHtml">` membaca nilai, Vue mencatat: *"Ah, elemen Preview ini bergantung pada markdownText"*.
2. **Setter (Triggering):** Saat pengguna mengetik di editor dan memicu perubahan nilai `markdownText.value = 'Teks Baru'`, Setter Vue menangkap perubahan tersebut dan berteriak: *"Semua elemen yang tadi membaca markdownText, harap gambar ulang diri Anda sekarang juga!"*.

### Perbandingan Kode: Manual JS vs Reaktif Vue

Jika kita membuat editor Markdown dengan **JavaScript Manual (Gaya Prosedural Backend)**:
```javascript
// Kita harus menyeleksi elemen DOM satu-persatu dan mengelolanya secara manual
const input = document.getElementById('editor');
const output = document.getElementById('preview');

input.addEventListener('input', (e) => {
  const textMentah = e.target.value;
  const htmlHasilRender = convertMarkdownToHtml(textMentah); // Proses
  output.innerHTML = htmlHasilRender; // Gambar ulang manual
});
```

Jika kita menggunakan **Vue (Gaya Deklaratif Frontend)**:
```html
<script setup>
import { ref, computed } from 'vue'

const markdownText = ref('') // State mentah
const renderedHtml = computed(() => convertMarkdownToHtml(markdownText.value)) // Proses
</script>

<template>
  <!-- Kita hanya mendeklarasikan hubungan datanya saja (Data Binding) -->
  <textarea v-model="markdownText" />
  <div v-html="renderedHtml" />
</template>
```
Vue secara otomatis menangani deteksi input, sinkronisasi variabel, dan rendering ulang DOM di balik layar. Anda hanya fokus mengelola variabel data Anda (`markdownText`).

---

## 4. Bedah Logika Aliran Data Aplikasi MarkLearn

Mari kita lihat bagaimana data "mengalir" pada aplikasi Markdown Reader yang akan Anda buat:

1. **State Dasar:** `markdownText` menyimpan teks string mentah hasil ketikan user.
2. **Data Processing (Computed):** `renderedHtml` adalah pipa pemroses. Ia bertindak seperti fungsi *service class* di backend yang menerima input `markdownText`, mengolahnya dengan library `markdown-it`, lalu mengeluarkan HTML bersih.
3. **Event (Aksi):** Saat user mengetik di editor, event `@input` otomatis mengubah nilai `markdownText` (melalui direktif `v-model` Vue).
4. **Output (Render):** Deteksi perubahan langsung menyebar secara otomatis, memperbarui preview HTML dan statistik (jumlah kata) secara instan di layar.

---

## 🧠 Checkpoint Pemahaman

* **Pertanyaan Refleksi:** Mengapa di frontend kita sangat disarankan untuk **mengubah data (State)** daripada **mengubah elemen DOM secara langsung** (seperti menggunakan `document.querySelector`)?
* **Tantangan Logika:** Jika Anda ingin membuat fitur tombol "Hapus Semua Teks" di editor, langkah apa yang harus dilakukan pada State-nya?
  *(Jawaban: Cukup ubah nilai `markdownText.value = ''`. Karena reaktivitas, teks di textarea akan kosong dan panel preview akan ikut bersih secara otomatis!)*
