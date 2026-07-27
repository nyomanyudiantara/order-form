<template>
  <div id="app" class="bg-neutral-900 min-h-screen">
    <!-- View 1: Purchase Order Form -->
    <CreateOrderPage
      v-if="currentView === 'form'"
      :history-count="ordersHistory.length"
      @order-submitted="handleOrderSubmitted"
      @view-history="navigateToHistory"
    />

    <!-- View 2: Order History -->
    <PurchaseRequestPage
      v-else-if="currentView === 'history'"
      :current-order="latestOrder"
      :orders-history="ordersHistory"
      @back="currentView = 'form'"
      @delete-order="handleDeleteOrder"
    />
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import CreateOrderPage from '@/features/purchase-request/CreateOrderPage.vue'
import PurchaseRequestPage from '@/features/purchase-request/PurchaseRequestPage.vue'

const currentView = ref('form')
const ordersHistory = ref([])
const latestOrder = ref(null)

onMounted(() => {
  loadOrdersFromStorage()
})

const loadOrdersFromStorage = () => {
  try {
    const saved = localStorage.getItem('order_history')
    ordersHistory.value = saved ? JSON.parse(saved) : []
    latestOrder.value = ordersHistory.value[0] || null
  } catch (error) {
    console.error('Failed to read order_history from localStorage:', error)
    ordersHistory.value = []
  }
}

const handleOrderSubmitted = (newOrder) => {
  ordersHistory.value.unshift(newOrder)
  latestOrder.value = newOrder

  try {
    localStorage.setItem('order_history', JSON.stringify(ordersHistory.value))
  } catch (error) {
    console.error('Failed to write to localStorage:', error)
  }

  currentView.value = 'history'
}

const navigateToHistory = () => {
  loadOrdersFromStorage()
  currentView.value = 'history'
}

// Handler for Deleting an Order
const handleDeleteOrder = (orderId) => {
  // Filter out deleted order
  ordersHistory.value = ordersHistory.value.filter(o => o.id !== orderId)
  
  // Sync with Local Storage
  try {
    localStorage.setItem('order_history', JSON.stringify(ordersHistory.value))
  } catch (error) {
    console.error('Failed to update localStorage:', error)
  }

  // Update latest active order preview
  if (latestOrder.value && latestOrder.value.id === orderId) {
    latestOrder.value = ordersHistory.value[0] || null
  }
}
</script>