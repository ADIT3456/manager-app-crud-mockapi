<template>
  <Layout>
    <div class="flex justify-between items-center mb-6">
      <h2 class="text-2xl font-bold text-gray-800">Daftar Pengguna</h2>
      <span class="text-sm text-gray-500">{{ users.length }} Total Pengguna</span>
    </div>

    <div v-if="loading" class="text-center py-10 text-gray-400">Memuat data...</div>

    <div v-else class="overflow-hidden border border-gray-100 rounded-xl">
      <table class="w-full text-left">
        <thead class="bg-gray-50">
          <tr>
            <th class="px-6 py-4 font-semibold text-gray-700">Avatar</th>
            <th class="px-6 py-4 font-semibold text-gray-700">Nama</th>
            <th class="px-6 py-4 font-semibold text-gray-700">Email</th>
            <th class="px-6 py-4 font-semibold text-gray-700 text-center">Aksi</th>
          </tr>
        </thead>
        <tbody class="divide-y divide-gray-100">
          <tr v-for="user in users" :key="user.id" class="hover:bg-blue-50/50 transition-colors">
            <td class="px-6 py-4">
              <img :src="user.avatar" class="w-12 h-12 rounded-full object-cover border border-gray-100 shadow-sm" />
            </td>
            <td class="px-6 py-4 font-medium text-gray-800">{{ user.name }}</td>
            <td class="px-6 py-4 text-gray-600">{{ user.email }}</td>
            <td class="px-6 py-4 text-center space-x-3">
              <button @click="editUser(user.id)" class="text-blue-600 hover:text-blue-800 font-medium">Edit</button>
              <button @click="deleteUser(user.id)" class="text-red-500 hover:text-red-700 font-medium">Hapus</button>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </Layout>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRouter } from 'vue-router' // 1. Tambahkan import useRouter
import Layout from '../components/Layout.vue'

const users = ref([])
const loading = ref(true)
const router = useRouter() // 2. Inisialisasi router

// 3. Tambahkan fungsi editUser
const editUser = (id) => {
  router.push(`/edit/${id}`)
}

// 4. Tambahkan fungsi deleteUser
const deleteUser = async (id) => {
  if (confirm('Yakin ingin menghapus user ini?')) {
    try {
      await fetch(`https://6a4c5bf3f5eab0bb6b64063f.mockapi.io/users/${id}`, {
        method: 'DELETE'
      })
      // Menghapus data dari list secara instan di UI
      users.value = users.value.filter(u => u.id !== id)
    } catch (error) {
      console.error("Gagal menghapus data", error)
    }
  }
}

onMounted(async () => {
  try {
    const res = await fetch('https://6a4c5bf3f5eab0bb6b64063f.mockapi.io/users')
    users.value = await res.json()
  } catch (error) {
    console.error("Gagal memuat data", error)
  } finally {
    loading.value = false
  }
})
</script>