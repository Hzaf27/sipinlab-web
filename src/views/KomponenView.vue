<script setup>
import { ref } from 'vue'
import BaseButton from '@/components/base/BaseButton.vue'
import BaseInput from '@/components/base/BaseInput.vue'
import StatusBadge from '@/components/base/StatusBadge.vue'
import StatCard from '@/components/base/StatCard.vue'

const nama = ref('Mikroskop Binokuler')
const namaError = ref('')

const statusList = [
  'baik',
  'rusak_ringan',
  'rusak_berat',
  'dipinjam',
  'dikembalikan',
  'terlambat',
  'admin',
  'petugas',
]

const validasiNama = () => {
  namaError.value = nama.value.trim() ? '' : 'Nama alat wajib diisi.'
}
</script>

<template>
  <main class="component-page">
    <header class="page-header">
      <div>
        <p class="eyebrow">SIPINLAB DESIGN SYSTEM</p>
        <h1>Galeri Komponen</h1>
        <p class="subtitle">Kumpulan komponen dasar untuk aplikasi SIPINLAB.</p>
      </div>
    </header>

    <section class="demo-section">
      <h2>1. BaseButton</h2>
      <p>Variasi tombol berdasarkan fungsi dan tampilannya.</p>

      <div class="demo-row">
        <BaseButton variant="primary">Primary</BaseButton>
        <BaseButton variant="secondary">Secondary</BaseButton>
        <BaseButton variant="danger">Danger</BaseButton>
        <BaseButton variant="ghost">Ghost</BaseButton>
      </div>

      <h3>Ukuran tombol</h3>
      <div class="demo-row">
        <BaseButton size="md">Medium</BaseButton>
        <BaseButton size="sm">Small</BaseButton>
      </div>
    </section>

    <section class="demo-section">
      <h2>2. BaseInput</h2>
      <p>Contoh input normal dan input dengan pesan kesalahan.</p>

      <div class="input-grid">
        <BaseInput
          v-model="nama"
          label="Nama Alat"
          placeholder="Masukkan nama alat"
          hint="Masukkan nama alat laboratorium."
        />

        <BaseInput
          label="Kode Alat"
          model-value=""
          placeholder="Contoh: OPT-001"
          error="Kode alat wajib diisi."
        />
      </div>

      <div class="demo-row">
        <BaseButton variant="secondary" @click="validasiNama"> Uji Validasi Nama </BaseButton>
      </div>

      <p v-if="namaError" class="validation-message">
        {{ namaError }}
      </p>
    </section>

    <section class="demo-section">
      <h2>3. StatusBadge</h2>
      <p>Penanda kondisi alat dan jenis pengguna.</p>

      <div class="demo-row">
        <StatusBadge v-for="status in statusList" :key="status" :value="status" />
      </div>
    </section>

    <section class="demo-section">
      <h2>4. StatCard</h2>
      <p>Contoh kartu ringkasan informasi laboratorium.</p>

      <div class="stat-grid">
        <StatCard
          label="Total Alat"
          value="125"
          icon="box"
          tone="primary"
          note="Seluruh inventaris"
        />

        <StatCard
          label="Alat Tersedia"
          value="98"
          icon="check"
          tone="success"
          note="Siap digunakan"
        />

        <StatCard
          label="Sedang Dipinjam"
          value="22"
          icon="clipboard"
          tone="info"
          note="Dalam peminjaman"
        />

        <StatCard
          label="Perlu Perbaikan"
          value="5"
          icon="alert"
          tone="warning"
          note="Perlu pemeriksaan"
        />
      </div>
    </section>
  </main>
</template>

<style scoped>
.component-page {
  min-height: 100vh;
  padding: var(--space-6);
  background: var(--color-bg);
}

.page-header {
  margin-bottom: var(--space-6);
}

.eyebrow {
  color: var(--color-primary);
  font-size: var(--font-size-xs);
  font-weight: 700;
  letter-spacing: 0.1em;
}

.page-header h1 {
  margin: var(--space-2) 0;
  font-size: var(--font-size-xl);
}

.subtitle,
.demo-section > p {
  color: var(--color-text-muted);
}

.demo-section {
  margin-bottom: var(--space-5);
  padding: var(--space-5);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-lg);
  background: var(--color-surface);
  box-shadow: var(--shadow-sm);
}

.demo-section h2 {
  margin-bottom: var(--space-2);
  font-size: var(--font-size-lg);
}

.demo-section h3 {
  margin: var(--space-4) 0 var(--space-3);
  font-size: var(--font-size-md);
}

.demo-row {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: var(--space-3);
  margin-top: var(--space-4);
}

.input-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: var(--space-4);
  margin-top: var(--space-4);
}

.stat-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: var(--space-4);
  margin-top: var(--space-4);
}

.validation-message {
  margin-top: var(--space-3);
  color: var(--color-danger);
  font-size: var(--font-size-sm);
}

@media (max-width: 860px) {
  .stat-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 560px) {
  .component-page {
    padding: var(--space-4);
  }

  .input-grid,
  .stat-grid {
    grid-template-columns: 1fr;
  }
}
</style>
