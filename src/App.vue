<template>
  <div>
    <nav style="padding: 10px; background: #333; margin-bottom: 20px;">
      <router-link to="/" style="color:white; margin-right:15px;">Daftar User</router-link>
      <router-link to="/create" style="color:white;">Buat User Baru</router-link>
    </nav>
    <router-view />
  </div>
</template>