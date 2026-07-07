<template>
  <div class="min-h-screen bg-gray-50">
    <header class="bg-white border-b border-gray-200 sticky top-0 z-50">
      <div class="max-w-5xl mx-auto px-6 py-4 flex justify-between items-center">
        <h1 class="text-xl font-bold text-blue-600">User Manager</h1>
        <nav class="space-x-6">
          <router-link to="/" class="text-gray-600 hover:text-blue-600 font-medium transition-colors">Home</router-link>
          <router-link to="/add" class="bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700 transition-all shadow-sm">
            + Tambah User
          </router-link>
        </nav>
      </div>
    </header>
    <main class="max-w-5xl mx-auto px-6 py-8">
      <div class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100">
        <slot />
      </div>
    </main>
  </div>
</template>