<script setup>
import { computed, useId } from 'vue'

const model = defineModel({ type: [String, Number], default: '' })

const props = defineProps({
  label: { type: String, default: '' },
  type: { type: String, default: 'text' },
  placeholder: { type: String, default: '' },
  error: { type: [String, Array], default: '' },
  hint: { type: String, default: '' },
  required: { type: Boolean, default: false },
})

const id = useId()

const errorMessage = computed(() => (Array.isArray(props.error) ? props.error[0] : props.error))
</script>

<template>
  <div class="base-input">
    <label v-if="label" :for="inputId" class="input-label">
      {{ label }}
      <span v-if="required" class="required-mark">*</span>
    </label>

    <textarea
      v-if="type === 'textarea'"
      :id="inputId"
      v-model="model"
      :placeholder="placeholder"
      :aria-invalid="Boolean(error)"
      :aria-describedby="error ? `${inputId}-error` : hint ? `${inputId}-hint` : undefined"
      class="input-control"
      :class="{ 'has-error': error }"
    ></textarea>

    <input
      v-else
      :id="inputId"
      v-model="model"
      :type="type"
      :placeholder="placeholder"
      :required="required"
      :aria-invalid="Boolean(error)"
      :aria-describedby="error ? `${inputId}-error` : hint ? `${inputId}-hint` : undefined"
      class="input-control"
      :class="{ 'has-error': error }"
    />

    <small v-if="error" :id="`${inputId}-error`" class="input-error">
      {{ error }}
    </small>
    <small v-else-if="hint" :id="`${inputId}-hint`" class="input-hint">
      <small v-if="errorMessage" :id="`${id}-error`" class="field-error">
        {{ errorMessage }}
      </small>
      <small v-else-if="hint" :id="`${id}-hint`" class="field-hint">
        {{ hint }}
      </small>
      {{ hint }}
    </small>
  </div>
</template>

<style scoped>
.base-input {
  display: flex;
  flex-direction: column;
  gap: var(--space-2);
  width: 100%;
}

.input-label {
  color: var(--color-text);
  font-weight: 600;
  font-size: var(--font-size-sm);
}

.required-mark,
.input-error {
  color: var(--color-danger);
}

.input-control {
  width: 100%;
  min-height: 40px;
  padding: 10px 12px;
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  color: var(--color-text);
  background: var(--color-surface);
  outline: none;
}

.input-control:focus {
  border-color: var(--color-primary);
  box-shadow: 0 0 0 3px var(--color-primary-soft);
}

.input-control.has-error {
  border-color: var(--color-danger);
}

textarea.input-control {
  min-height: 100px;
  resize: vertical;
}

.input-hint {
  color: var(--color-text-muted);
}
</style>
