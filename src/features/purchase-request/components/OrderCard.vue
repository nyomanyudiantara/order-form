<template>
  <div class="bg-black p-6 rounded-lg border border-neutral-800 shadow-2xl space-y-6">
    <Header :title="orderTitle" />

    <div>
      <h1 class="text-base font-bold mb-1">FORM PEMESANAN STOK CABANG (PURCHASE ORDER)</h1>
      <div v-if="order.date" class="text-xs text-neutral-400 mb-2">
        Waktu Order: {{ order.date }}
      </div>
      <AsciiDivider char="-" variant="secondary" />
    </div>

    <div class="grid grid-cols-1 md:grid-cols-2 gap-8 text-sm">
      <!-- Left Column: Catalog -->
      <div>
        <h2 class="font-bold mb-3">KATALOG PRODUK HO</h2>
        <div class="border border-neutral-600 p-4 space-y-4">
          <ProductCard
            v-for="(item, index) in catalog"
            :key="item.id"
            :product="item"
            :readonly="readonly"
            :show-divider="index < catalog.length - 1"
            @update-qty="$emit('updateQty', $event)"
          />
        </div>
      </div>

      <!-- Right Column: Cart Summary -->
      <div>
        <h2 class="font-bold mb-3">RINGKASAN PESANAN (CART)</h2>
        <OrderSummary
          :order-id="order.id"
          :items="cartItems"
          :subtotal="order.subtotal"
          :tax="order.tax"
          :shipping-fee="order.shippingFee"
          :grand-total="order.grandTotal"
          :payment-method="order.paymentMethod"
          :readonly="readonly"
          :is-submitting="isSubmitting"
          @remove-item="$emit('removeItem', $event)"
          @update-payment="$emit('updatePayment', $event)"
          @submit="$emit('submit')"
        />
      </div>
    </div>

    <AsciiDivider char="=" />
  </div>
</template>

<script setup>
import { computed } from 'vue'
import Header from '@/components/layout/Header.vue'
import AsciiDivider from '@/components/layout/AsciiDivider.vue'
import ProductCard from './ProductCard.vue'
import OrderSummary from './OrderSummary.vue'

const props = defineProps({
  order: { type: Object, required: true },
  orderNumber: { type: [Number, String], default: null },
  readonly: { type: Boolean, default: false },
  isSubmitting: { type: Boolean, default: false },
})

defineEmits(['updateQty', 'removeItem', 'updatePayment', 'submit'])

const orderTitle = computed(() => {
  return props.orderNumber ? `Order #${props.orderNumber}` : 'New Order'
})

const catalog = computed(() => props.order.catalogState || [])

const cartItems = computed(() => {
  if (props.readonly) {
    return props.order.items || []
  }
  return catalog.value.filter((i) => i.qty > 0)
})
</script>