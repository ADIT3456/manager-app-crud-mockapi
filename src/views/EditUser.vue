<template>
  <Layout>
    <h2 class="text-2xl font-bold mb-4">Edit User</h2>
   <form @submit.prevent="submit" class="space-y-6 max-w-md">
  <div>
    <label class="block text-sm font-medium text-gray-700 mb-2">Nama Lengkap</label>
    <input v-model="form.name" class="w-full px-4 py-3 border border-gray-200 rounded-xl focus:ring-2 focus:ring-blue-500 outline-none transition-all" required />
  </div>
  
  <div>
    <label class="block text-sm font-medium text-gray-700 mb-2">Alamat Email</label>
    <input v-model="form.email" type="email" class="w-full px-4 py-3 border border-gray-200 rounded-xl focus:ring-2 focus:ring-blue-500 outline-none transition-all" required />
  </div>

  <button type="submit" class="w-full bg-blue-600 text-white py-3 rounded-xl hover:bg-blue-700 font-semibold shadow-lg shadow-blue-600/20 transition-all active:scale-[0.98]">
    Simpan Perubahan
  </button>
</form>
  </Layout>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import Layout from '../components/Layout.vue'

const route = useRoute()
const router = useRouter()
const form = ref({ name: '', email: '', avatar: '' }) 

onMounted(async () => {
  const res = await fetch(`https://6a4c5bf3f5eab0bb6b64063f.mockapi.io/users/${route.params.id}`)
  const data = await res.json()
  

  form.value = { ...data } 
})

const updateUser = async () => {
  await fetch(`https://6a4c5bf3f5eab0bb6b64063f.mockapi.io/users/${route.params.id}`, {
    method: 'PUT',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(form.value)
  })
  router.push('/')
}
</script>