<script setup>
import { reactive } from 'vue'
import { useRouter } from 'vue-router'
import BaseInput from '@/components/base/BaseInput.vue'
import BaseButton from '@/components/base/BaseButton.vue'
import logo from '@/assets/logo.svg'

const router = useRouter()

const form = reactive({
  email: '',
  password: '',
})

// Modul 5: langsung pindah ke dasbor.
// Modul 6: diganti pemanggilan API login.
function masuk() {
  router.push({ name: 'dashboard' })
}
</script>

<template>
  <main class="login-page">
    <section class="login-brand">
      <div class="brand-content">
        <img :src="logo" alt="Logo SIPINLAB" class="brand-logo" />

        <div>
          <p class="brand-eyebrow">SISTEM INFORMASI LABORATORIUM</p>
          <h1>SIPINLAB</h1>
          <p class="brand-description">
            Kelola inventaris dan peminjaman alat laboratorium dengan lebih mudah, tertib, dan
            terintegrasi.
          </p>
        </div>

        <p class="brand-footer">Sistem Informasi Peminjaman Laboratorium</p>
      </div>
    </section>

    <section class="login-panel">
      <div class="login-form-wrapper">
        <div class="mobile-logo">
          <img :src="logo" alt="Logo SIPINLAB" />
          <strong>SIPINLAB</strong>
        </div>

        <div class="login-heading">
          <h2>Selamat Datang</h2>
          <p>Masuk ke akun Anda untuk melanjutkan.</p>
        </div>

        <ul class="login-features">
          <li>Pantau stok alat secara langsung</li>
          <li>Catat peminjaman dan pengembalian</li>
          <li>Ketahui peminjaman yang terlambat</li>
        </ul>

        <form class="login-form" @submit.prevent="masuk">
          <BaseInput
            v-model="form.email"
            label="Email"
            type="email"
            placeholder="nama@institusi.ac.id"
            required
          />

          <BaseInput
            v-model="form.password"
            label="Kata Sandi"
            type="password"
            placeholder="Masukkan kata sandi"
            required
          />

          <BaseButton type="submit" block> Masuk ke SIPINLAB </BaseButton>
        </form>

        <p class="login-note">
          Halaman demonstrasi. Autentikasi akan diintegrasikan dengan API pada Modul 6.
        </p>
      </div>
    </section>
  </main>
</template>

<style scoped>
.login-page {
  display: grid;
  grid-template-columns: 1fr 1fr;
  min-height: 100vh;
  background: var(--color-surface);
}

.login-brand {
  display: flex;
  align-items: center;
  padding: 64px;
  color: white;
  background: linear-gradient(140deg, var(--color-primary), var(--color-sidebar));
}

.brand-content {
  width: 100%;
  max-width: 520px;
  margin: auto;
}

.brand-logo {
  width: 76px;
  height: 76px;
  object-fit: contain;
  margin-bottom: 48px;
}

.brand-eyebrow {
  margin-bottom: 12px;
  color: var(--color-sidebar-text);
  font-size: var(--font-size-xs);
  font-weight: 700;
  letter-spacing: 0.12em;
}

.login-brand h1 {
  margin-bottom: 20px;
  font-size: 48px;
}

.brand-description {
  max-width: 440px;
  color: var(--color-primary-soft);
  font-size: var(--font-size-lg);
  line-height: 1.7;
}

.brand-footer {
  margin-top: 100px;
  color: var(--color-sidebar-text);
  font-size: var(--font-size-xs);
}

.login-panel {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 40px;
}

.login-form-wrapper {
  width: 100%;
  max-width: 400px;
}

.login-heading {
  margin-bottom: 24px;
}

.login-heading h2 {
  margin-bottom: 10px;
  font-size: var(--font-size-xl);
}

.login-heading p,
.login-note {
  color: var(--color-text-muted);
}

.login-features {
  margin-bottom: 24px;
  padding-left: 20px;
  color: var(--color-text-muted);
  font-size: var(--font-size-sm);
  line-height: 2;
}

.login-form {
  display: flex;
  flex-direction: column;
  gap: var(--space-4);
}

.login-note {
  margin-top: 24px;
  font-size: var(--font-size-xs);
  line-height: 1.6;
}

.mobile-logo {
  display: none;
}

@media (max-width: 860px) {
  .login-page {
    grid-template-columns: 1fr;
  }

  .login-brand {
    padding: 32px;
  }

  .brand-logo {
    width: 56px;
    height: 56px;
    margin-bottom: 20px;
  }

  .login-brand h1 {
    font-size: 32px;
  }

  .brand-description {
    font-size: var(--font-size-md);
  }

  .brand-footer {
    margin-top: 28px;
  }

  .login-panel {
    padding: 40px 24px;
  }
}

@media (max-width: 480px) {
  .login-brand {
    padding: 24px;
  }

  .brand-logo {
    display: none;
  }

  .brand-description {
    font-size: var(--font-size-sm);
  }

  .login-panel {
    padding: 32px 20px;
  }
}
</style>
