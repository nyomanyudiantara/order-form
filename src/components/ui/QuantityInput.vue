<template>
  <div class="flex items-center gap-2 pt-1">
    <span>Qty:</span>
    <button
      type="button"
      :disabled="disabled || qty <= min"
      class="hover:text-white disabled:text-neutral-600 disabled:cursor-not-allowed"
      @click="$emit('update:qty', qty - 1)"
    >
      [ - ]
    </button>
    <span>[ {{ qty }} ]</span>
    <button
      type="button"
      :disabled="disabled || qty >= max"
      class="hover:text-white disabled:text-neutral-600 disabled:cursor-not-allowed"
      @click="$emit('update:qty', qty + 1)"
    >
      [ + ]
    </button>
  </div>
</template>

<script setup>
defineProps({
  qty: { type: Number, required: true },
  min: { type: Number, default: 0 },
  max: { type: Number, required: true },
  disabled: { type: Boolean, default: false },
})

defineEmits(['update:qty'])
</script>