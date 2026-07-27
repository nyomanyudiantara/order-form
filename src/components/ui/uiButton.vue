<template>
  <button
    :type="type"
    :disabled="disabled || loading"
    :class="[
      'font-bold cursor-pointer transition-colors',
      disabled || loading ? 'opacity-50 cursor-not-allowed text-neutral-500' : 'hover:text-white',
    ]"
    @click="$emit('click', $event)"
  >
    <span v-if="loading">[ MEMPROSES... ]</span>
    <slot v-else />
  </button>
</template>

<script setup>
defineProps({
  type: { type: String, default: 'button' },
  disabled: { type: Boolean, default: false },
  loading: { type: Boolean, default: false },
})

defineEmits(['click'])
</script>