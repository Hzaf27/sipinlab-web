<script setup>
const user = {
  name: 'Admin Laboratorium',
  role: 'Administrator',
  email: 'admin@sipinlab.test',
}
</script>

<template>
  <div>
    <div class="page-header">
      <div>
        <h1>Profil Pengguna</h1>
        <p>Informasi akun pengguna SIPINLAB.</p>
      </div>
    </div>

    <div class="card profile-card">
      <div class="avatar">
        {{ user.name.charAt(0) }}
      </div>

      <div>
        <h2>{{ user.name }}</h2>
        <p>{{ user.role }}</p>
        <p>{{ user.email }}</p>
      </div>
    </div>
  </div>
</template>

<style scoped>
.profile-card {
  display: flex;
  align-items: center;
  gap: var(--space-4);
}

.avatar {
  width: 56px;
  height: 56px;
  display: grid;
  place-items: center;
  border-radius: 50%;
  background: var(--color-primary-soft);
  color: var(--color-primary);
  font-size: var(--font-size-lg);
  font-weight: 700;
}
</style>
