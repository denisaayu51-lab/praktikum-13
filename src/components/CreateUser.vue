<template>
  <div style="padding: 20px;">
    <h2>Buat User Baru</h2>

    <div style="max-width: 400px;">
      <div style="margin-bottom: 10px;">
        <label>Nama:</label><br/>
        <input v-model="form.name" placeholder="Masukkan nama" style="width: 100%; padding: 8px;" />
      </div>

      <div style="margin-bottom: 10px;">
        <label>Pekerjaan:</label><br/>
        <input v-model="form.job" placeholder="Masukkan pekerjaan" style="width: 100%; padding: 8px;" />
      </div>

      <button @click="createUser" :disabled="loading" style="padding: 10px 20px;">
        {{ loading ? 'Mengirim...' : 'Buat User' }}
      </button>
    </div>

    <div v-if="result" style="margin-top: 20px; padding: 15px; background: #d4edda; border-radius: 8px;">
      <h3>✅ User Berhasil Dibuat!</h3>
      <p><strong>ID yang dihasilkan:</strong> {{ result.id }}</p>
      <p><strong>Nama:</strong> {{ result.name }}</p>
      <p><strong>Pekerjaan:</strong> {{ result.job }}</p>
      <p><strong>Waktu dibuat:</strong> {{ result.createdAt }}</p>
    </div>

    <p v-if="error" style="color: red;">{{ error }}</p>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import axios from 'axios'

const form = ref({
  name: '',
  job: '',
})

const result = ref(null)
const loading = ref(false)
const error = ref('')

const API_KEY = 'pub_8941782dcf603eb67b86ad4e453aa788a0a8647bed37f1d08a0b2f0d5de42ffd'

const createUser = async () => {
  if (!form.value.name || !form.value.job) {
    error.value = 'Nama dan pekerjaan wajib diisi!'
    return
  }

  loading.value = true
  error.value = ''
  result.value = null

  try {
    const response = await axios.post('https://reqres.in/api/users', {
      name: form.value.name,
      job: form.value.job,
    }, {
      headers: { 'x-api-key': API_KEY }
    })

    result.value = response.data
    form.value = { name: '', job: '' }
  } catch (err) {
    error.value = 'Gagal membuat user.'
  } finally {
    loading.value = false
  }
}
</script>