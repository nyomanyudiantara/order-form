<template>
  <div class="border border-neutral-600 p-4 space-y-3">
    <div class="font-bold mb-2">Items Dipilih:</div>

    <!-- Selected Items List -->
    <div v-if="items.length > 0" class="space-y-1 pl-2">
      <div v-for="(item, index) in items" :key="item.id" class="flex justify-between items-center text-xs sm:text-sm">
        <span>{{ index + 1 }}. {{ item.name }}</span>
        <div class="flex items-center gap-4">
          <span>x {{ item.qty }}</span>
          <span class="w-24 text-right">Rp {{ formatPrice(item.price * item.qty) }}</span>
          <button
            v-if="!readonly"
            type="button"
            class="text-red-400 hover:text-red-300 ml-2"
            title="Hapus item"
            @click="$emit('removeItem', item.id)"
          >
            [x]
          </button>
        </div>
      </div>
    </div>

    <div v-else class="text-xs text-neutral-500 italic pl-2">
      Belum ada item dipilih.
    </div>

    <!-- Calculations -->
    <div class="space-y-1 pt-3 border-t border-neutral-800">
      <div class="flex justify-between">
        <span>Subtotal:</span>
        <span>Rp {{ formatPrice(subtotal) }}</span>
      </div>
      <div class="flex justify-between">
        <span>Tax (11%):</span>
        <span>Rp {{ formatPrice(tax) }}</span>
      </div>
      <div class="flex justify-between">
        <span>Ekspedisi: [ Cargo JNR ]</span>
      </div>
      <div class="flex justify-between">
        <span>Est. Ongkir:</span>
        <span>Rp {{ formatPrice(shippingFee) }}</span>
      </div>
    </div>

    <AsciiDivider char="-" variant="secondary" />

    <div class="flex justify-between font-bold">
      <span>TOTAL TAGIHAN:</span>
      <span>Rp {{ formatPrice(grandTotal) }}</span>
    </div>

    <!-- Payment Selector -->
    <PaymentMethod
      :model-value="paymentMethod"
      :group-name="`payment-${orderId}`"
      :readonly="readonly"
      @update:model-value="$emit('updatePayment', $event)"
    />

    <!-- Action Button -->
    <div v-if="!readonly" class="pt-4">
      <UiButton
        :disabled="items.length === 0"
        :loading="isSubmitting"
        @click="$emit('submit')"
      >
        [ SUBMIT ORDER / BAYAR ]
      </UiButton>
    </div>
  </div>
</template>

<script setup>
import UiButton from '@/components/ui/UiButton.vue'
import AsciiDivider from '@/components/layout/AsciiDivider.vue'
import PaymentMethod from './PaymentMethod.vue'

defineProps({
  orderId: { type: [String, Number], default: 'new' },
  items: { type: Array, required: true },
  subtotal: { type: Number, required: true },
  tax: { type: Number, required: true },
  shippingFee: { type: Number, default: 20000 },
  grandTotal: { type: Number, required: true },
  paymentMethod: { type: String, required: true },
  readonly: { type: Boolean, default: false },
  isSubmitting: { type: Boolean, default: false },
})

defineEmits(['removeItem', 'updatePayment', 'submit'])

const formatPrice = (val) => new Intl.NumberFormat('id-ID').format(val || 0)
</script>