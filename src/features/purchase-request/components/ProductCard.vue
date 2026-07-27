<template>
  <div class="space-y-1">
    <div class="font-bold">[IMG] {{ product.name }}</div>
    <div>Stok HO: {{ product.stock }} pcs</div>
    <div>Rp {{ formatPrice(product.price) }} / pcs</div>
    
    <QuantityInput
      :qty="product.qty"
      :max="product.stock"
      :disabled="readonly"
      @update:qty="$emit('updateQty', { id: product.id, qty: $event })"
    />

    <p v-if="product.qty >= product.stock" class="text-xs text-red-500 mt-1">
      * Mencapai batas maksimum stok
    </p>

    <div v-if="showDivider" class="pt-3 text-neutral-600">
      +---------------------------------------+
    </div>
  </div>
</template>

<script setup>
import QuantityInput from '@/components/ui/QuantityInput.vue'

defineProps({
  product: { type: Object, required: true },
  readonly: { type: Boolean, default: false },
  showDivider: { type: Boolean, default: false },
})

defineEmits(['updateQty'])

const formatPrice = (val) => new Intl.NumberFormat('id-ID').format(val || 0)
</script>