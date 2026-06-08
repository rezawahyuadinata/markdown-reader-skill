# Modul Pelatihan: Memahami CSS Selector `tr:nth-child(even) td`

Pertanyaan Anda sangat bagus! Memahami hubungan antara Class, Element, dan Pseudo-class di CSS adalah fondasi penting untuk membuat layout tabel yang rapi (sering disebut efek *Zebra Striping*).

Mari kita bedah secara mendalam bagaimana selector ini bekerja.

---

## 1. Pemecahan Selector Struktur

Selector yang tertulis di CSS kita adalah:
```css
.markdown-body tr:nth-child(even) td {
  @apply bg-slate-950/10;
}
```

Jika dibaca dari kiri ke kanan oleh browser, artinya adalah:

1. **`.markdown-body`**  
   *"Cari elemen pembungkus utama yang memiliki class `markdown-body`..."*
   
2. **`tr`**  
   *"Lalu di dalamnya, cari baris tabel (`<tr>` atau Table Row)..."*
   
3. **`:nth-child(even)`**  
   *"Tapi batasi, hanya pilih baris tabel yang urutannya bernilai **GENAP** (baris ke-2, ke-4, ke-6, dst)..."*
   
4. **`td`**  
   *"Lalu di dalam baris genap tersebut, pilih semua sel kolomnya (`<td>` atau Table Data)."*

---

## 2. Ilustrasi Visual: Efek Zebra Striping

Untuk mempermudah ingatan visual Anda, bayangkan kita memiliki tabel Markdown sederhana dengan 4 baris data:

| Urutan DOM | Elemen HTML | Apakah Terkena Selector? | Hasil Warna Latar Belakang |
| :---: | :--- | :---: | :--- |
| 1 | `<tr>` (Baris 1 - Ganjil) | ❌ Tidak (Ganjil) | Latar belakang default (Transparan) |
| **2** | `<tr>` (Baris 2 - Genap) | **✅ Ya (Genap)** | **Diberi warna abu-abu tipis (`bg-slate-950/10`)** |
| 3 | `<tr>` (Baris 3 - Ganjil) | ❌ Tidak (Ganjil) | Latar belakang default (Transparan) |
| **4** | `<tr>` (Baris 4 - Genap) | **✅ Ya (Genap)** | **Diberi warna abu-abu tipis (`bg-slate-950/10`)** |

Setiap kali baris genap (`tr:nth-child(even)`) terpilih, gaya CSS tersebut akan diterapkan pada semua kotak sel data (`td`) yang berada di dalamnya. Efek selang-seling ini membuat tabel data yang panjang menjadi jauh lebih mudah dibaca oleh mata manusia.

---

## 3. Apa itu Pseudo-Class `:nth-child()`?

Kata `:nth-child(n)` adalah **Pseudo-class** di CSS yang digunakan untuk memilih elemen berdasarkan urutan posisinya di dalam elemen induknya.

Anda bisa memasukkan beberapa nilai di dalam tanda kurungnya:
* **`:nth-child(even)`**: Memilih elemen urutan **Genap** (2, 4, 6, 8, ...).
* **`:nth-child(odd)`**: Memilih elemen urutan **Ganjil** (1, 3, 5, 7, ...).
* **`:nth-child(3)`**: Hanya memilih elemen urutan ke-3 secara spesifik.
* **`:nth-child(3n)`**: Memilih setiap kelipatan 3 (baris ke-3, ke-6, ke-9, ...).

---

## 🧠 Uji Pemahaman Mandiri

Jika Anda ingin memberikan warna teks merah khusus pada baris tabel urutan **Ganjil** di dalam Markdown preview, bagaimana penulisan selector CSS-nya yang tepat?

*(Cobalah coret-coret di ingatan Anda sebelum melihat jawabannya di bawah!)*

**Jawaban:**
```css
.markdown-body tr:nth-child(odd) td {
  color: red; /* atau @apply text-red-500; */
}
```
