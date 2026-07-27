<template>
  <div>
    <AsciiDivider char="=" />
    <header class="py-2 flex flex-col sm:flex-row justify-between items-center text-sm gap-2 font-mono">
      <div>[ {{ logoText }} ]</div>
      <div>Cabang: [ {{ branchName }} ]</div>
      <div>
        [ {{ orderId ? `Order: #${orderId}` : title }} ]
      </div>
    </header>
    <AsciiDivider char="=" />
  </div>
</template>

<script setup>
import AsciiDivider from './AsciiDivider.vue'

defineProps({
  logoText: { type: String, default: 'ANEMONE LOGO' },
  branchName: { type: String, default: 'Outlet Denpasar Utara II' },
  title: { type: String, default: 'Order Form' },
  orderId: { type: [String, Number], default: null },
})
</script>