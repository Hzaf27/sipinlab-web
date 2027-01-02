<template>
  <div>
    <div class="page-header">
      <div>
        <h1>Form Alat</h1>
        <p>Tambah atau ubah data alat laboratorium.</p>
      </div>
    </div>

    <div class="card">
      <p class="text-muted">Isi formulir dibuat pada Modul 8.</p>
      <p>ID alat: {{ $route.params.id ?? '(data baru)' }}</p>
    </div>
  </div>
</template>
