<template>
  <div style="padding: 20px;">
    <h2>Detail User</h2>

    <p v-if="loading">Memuat...</p>
    <p v-if="error" style="color:red;">{{ error }}</p>

    <div v-if="user" style="border: 1px solid #ccc; padding: 20px; border-radius: 8px; max-width: 400px;">
      <img :src="user.avatar" :alt="user.first_name" style="width: 100px; border-radius: 50%; display: block; margin-bottom: 15px;" />
      <p><strong>ID:</strong> {{ user.id }}</p>
      <p><strong>Nama:</strong> {{ user.first_name }} {{ user.last_name }}</p>
      <p><strong>Email:</strong> {{ user.email }}</p>
    </div>

    <router-link to="/">
      <button style="margin-top: 15px;">← Kembali ke Daftar</button>
    </router-link>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRoute } from 'vue-router'
import axios from 'axios'

const route = useRoute()
const user = ref(null)
const loading = ref(false)
const error = ref('')

const API_KEY = 'pub_8941782dcf603eb67b86ad4e453aa788a0a8647bed37f1d08a0b2f0d5de42ffd'

const fetchUser = async () => {
  loading.value = true
  try {
    const id = route.params.id
    const response = await axios.get(`https://reqres.in/api/users/${id}`, {
      headers: { 'x-api-key': API_KEY }
    })
    user.value = response.data.data
  } catch (err) {
    error.value = 'Gagal memuat detail user.'
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  fetchUser()
})
</script>