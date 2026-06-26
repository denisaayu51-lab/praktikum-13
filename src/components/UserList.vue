<template>
  <div style="padding: 20px;">
    <h2>Daftar User</h2>

    <p v-if="loading">Memuat data...</p>
    <p v-if="error" style="color: red;">{{ error }}</p>

    <div v-if="!loading && users.length">
      <div
        v-for="user in users"
        :key="user.id"
        style="border: 1px solid #ccc; padding: 10px; margin-bottom: 10px; border-radius: 8px; display: flex; align-items: center; gap: 15px;"
      >
        <img :src="user.avatar" :alt="user.first_name" style="width: 60px; border-radius: 50%;" />
        <div>
          <p><strong>{{ user.first_name }} {{ user.last_name }}</strong></p>
          <p>{{ user.email }}</p>
        </div>
        <router-link :to="`/user/${user.id}`" style="margin-left: auto;">
          <button>Lihat Detail</button>
        </router-link>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'

const users = ref([])
const loading = ref(false)
const error = ref('')

const API_KEY = 'pub_8941782dcf603eb67b86ad4e453aa788a0a8647bed37f1d08a0b2f0d5de42ffd'

const fetchUsers = async () => {
  loading.value = true
  try {
    const response = await axios.get('https://reqres.in/api/users', {
      headers: { 'x-api-key': API_KEY }
    })
    users.value = response.data.data
  } catch (err) {
    error.value = 'Gagal memuat data user.'
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  fetchUsers()
})
</script>