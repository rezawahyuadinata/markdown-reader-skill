<script setup>
import HelloWorld from "./components/HelloWorld.vue";
</script>

<template>
  <!-- TAHAP 1: SKELETON (Rangka Kasar dengan Blok Warna) -->
  <div class="min-h-screen flex flex-col">
    <!-- Header (Warna Merah untuk penanda) -->
    <header class="bg-red-500 h-16 flex items-center px-4">Header Placeholder</header>

    <!-- Kontainer Utama (Bawah Header) -->
    <div class="flex-1 grid grid-cols-12">
      <!-- Sidebar Kiri (Warna Biru untuk penanda) -->
      <aside class="col-span-3 bg-blue-500 p-4">Sidebar Placeholder</aside>

      <!-- Konten Kanan (Warna Hijau untuk penanda) -->
      <main class="col-span-9 bg-green-500 p-4">Content Preview Placeholder</main>
    </div>
  </div>
</template>
