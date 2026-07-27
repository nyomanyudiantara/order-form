<template>
  <div class="whitespace-nowrap overflow-hidden select-none" :class="colorClass">
    {{ char.repeat(100) }}
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  char: { type: String, default: '=' },
  variant: { type: String, default: 'primary' }, // 'primary' | 'secondary'
})

const colorClass = computed(() => {
  return props.variant === 'secondary' ? 'text-neutral-600' : 'text-neutral-500'
})
</script>