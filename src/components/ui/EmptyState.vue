<template>
  <div class="text-center py-12 text-neutral-500 border border-neutral-800 rounded">
    [ {{ message }} ]
  </div>
</template>

<script setup>
defineProps({
  message: { type: String, default: 'Belum ada data' },
})
</script>