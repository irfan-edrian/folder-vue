<template>
  <div class="min-h-screen bg-gray-50 font-sans text-gray-800">
    <nav class="bg-indigo-700 p-4 text-white shadow-md">
      <div class="container mx-auto flex justify-between items-center">
        <h1 class="text-xl font-bold tracking-tighter">IRFAN PORTFOLIO (VUE)</h1>
        <div class="space-x-4 text-sm font-medium">
          <a href="#" class="hover:text-indigo-200">Home</a>
          <a href="#" class="hover:text-indigo-200">Projects</a>
        </div>
      </div>
    </nav>

    <main class="container mx-auto mt-10 p-6 max-w-4xl bg-white rounded-2xl shadow-xl border border-gray-100">
      <div class="text-center mb-8">
        <h2 class="text-4xl font-black text-gray-900 mb-2">Muhammad Irfan Edrian</h2>
        <div class="inline-block px-4 py-1 bg-indigo-100 text-indigo-700 rounded-full text-sm font-bold uppercase tracking-widest">
          IT Student & Vue Developer
        </div>
      </div>

      <div class="grid md:grid-cols-2 gap-10 border-t border-gray-100 pt-8">
        <section>
          <h3 class="text-xl font-bold text-indigo-600 mb-4 flex items-center">
            <span class="mr-2">📍</span> Data Pribadi
          </h3>
          <ul class="space-y-3 bg-gray-50 p-5 rounded-xl border border-gray-200">
            <li><span class="font-bold text-gray-500 uppercase text-xs block">Tempat Lahir</span> 
                <span class="text-lg">Tembilahan</span></li>
            <li><span class="font-bold text-gray-500 uppercase text-xs block">Tanggal Lahir</span> 
                <span class="text-lg">25 April 2006</span></li>
            <li><span class="font-bold text-gray-500 uppercase text-xs block">Keahlian</span> 
                <span class="text-lg italic text-indigo-500 font-medium">UI/UX & Database Management</span></li>
          </ul>
        </section>

        <section>
          <h3 class="text-xl font-bold text-indigo-600 mb-4 flex items-center">
            <span class="mr-2">🚀</span> Hasil Karya
          </h3>
          <div class="space-y-4">
            <div class="p-4 bg-white border border-gray-200 rounded-xl hover:shadow-md transition">
              <h4 class="font-bold text-gray-800">Java Android App</h4>
              <p class="text-sm text-gray-500">Calculator with Material Design.</p>
            </div>
            <div class="p-4 bg-white border border-gray-200 rounded-xl hover:shadow-md transition">
              <h4 class="font-bold text-gray-800">SQL Stored Procedure</h4>
              <p class="text-sm text-gray-500">Otomatisasi Diskon MySQL.</p>
            </div>
          </div>
        </section>
      </div>
    </main>

    <footer class="text-center mt-12 py-8 text-gray-400 text-xs">
      <p>&copy; 2026 Created by Saya (Muhammad Irfan Edrian)</p>
    </footer>
  </div>
</template>

<script setup>
// Kamu bisa tambah logic di sini nanti wak
</script>

<style>
/* Pastikan Tailwind sudah terinstall ya wak! */
</style>