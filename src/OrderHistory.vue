<template>
  <div id="app" class="bg-neutral-900 min-h-screen">
    <!-- View 1: Create Purchase Order Form -->
    <CreateOrderPage
      v-if="currentView === 'create'"
      :history-count="ordersHistory.length"
      @order-submitted="handleNewOrder"
      @view-history="currentView = 'history'"
    />

    <!-- View 2: Order History Page -->
    <PurchaseRequestPage
      v-else-if="currentView === 'history'"
      @back="currentView = 'create'"
    />
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import CreateOrderPage from '@/features/purchase-request/CreateOrderPage.vue'
import PurchaseRequestPage from '@/features/purchase-request/PurchaseRequestPage.vue'

const currentView = ref('create') // 'create' | 'history'
const ordersHistory = ref([])

// Load data awal dari LocalStorage saat app dipasang
onMounted(() => {
  loadOrdersFromStorage()
})

const loadOrdersFromStorage = () => {
  try {
    const saved = localStorage.getItem('order_history')
    ordersHistory.value = saved ? JSON.parse(saved) : []
  } catch (error) {
    console.error('Gagal membaca order_history dari localStorage:', error)
    ordersHistory.value = []
  }
}

const handleNewOrder = (newOrder) => {
  // Tambah order baru di urutan teratas
  ordersHistory.value.unshift(newOrder)

  // Simpan ke LocalStorage
  try {
    localStorage.setItem('order_history', JSON.stringify(ordersHistory.value))
  } catch (error) {
    console.error('Gagal menyimpan ke localStorage:', error)
  }

  // Navigasi langsung ke halaman riwayat pesanan
  currentView.value = 'history'
}
</script>

<style>
/* Global Reset & Styling */
body {
  margin: 0;
  background-color: #171717;
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
}
</style>