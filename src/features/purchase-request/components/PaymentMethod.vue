<template>
  <div class="pt-2 space-y-2">
    <div>METODE PEMBAYARAN:</div>
    <div class="flex flex-wrap gap-4">
      <label
        v-for="method in methods"
        :key="method"
        class="cursor-pointer flex items-center gap-1 select-none"
        :class="{ 'opacity-70 cursor-not-allowed': readonly }"
      >
        <input
          type="radio"
          :name="groupName"
          :value="method"
          :checked="modelValue === method"
          :disabled="readonly"
          class="hidden"
          @change="$emit('update:modelValue', method)"
        />
        <span>({{ modelValue === method ? 'o' : ' ' }}) {{ method }}</span>
      </label>
    </div>
  </div>
</template>

<script setup>
defineProps({
  modelValue: { type: String, required: true },
  methods: {
    type: Array,
    default: () => ['Transfer Bank', 'COD', 'QRIS'],
  },
  groupName: { type: String, default: 'payment' },
  readonly: { type: Boolean, default: false },
})

defineEmits(['update:modelValue'])
</script>