<template>
  <PageContainer>
    <!-- Top Navigation -->
    <div class="mb-6 flex justify-between items-center">
      <UiButton @click="$emit('back')">
        ← back
      </UiButton>
    </div>

    <!-- Empty State -->
    <EmptyState
      v-if="ordersHistory.length === 0"
      message="Belum ada riwayat pesanan"
    />

    <!-- Order Cards List -->
    <div v-else class="space-y-8">
      <div 
        v-for="(order, index) in ordersHistory" 
        :key="order.id || index"
        class="relative group"
      >
        <!-- Delete Button Option 1: Top-Right of Card -->
        <div class="flex justify-end mb-2">
          <button
            @click="handleDeleteOrder(order.id)"
            class="text-xs bg-red-950 text-red-400 border border-red-800 hover:bg-red-900 px-3 py-1 rounded transition-colors cursor-pointer flex items-center gap-1 font-mono"
            title="Hapus Pesanan"
          >
            [✕ Delete Order]
          </button>
        </div>

        <OrderCard
          :order="order"
          :order-number="ordersHistory.length - index"
          :readonly="true"
          @delete="handleDeleteOrder(order.id)"
        />
      </div>
    </div>
  </PageContainer>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import PageContainer from '@/components/layout/PageContainer.vue'
import UiButton from '@/components/ui/UiButton.vue'
import EmptyState from '@/components/ui/EmptyState.vue'
import OrderCard from './components/OrderCard.vue'

const props = defineProps({
  currentOrder: { type: Object, default: null },
})

const emit = defineEmits(['back', 'deleteOrder'])

const ordersHistory = ref([])

onMounted(() => {
  loadOrders()
})

const loadOrders = () => {
  try {
    const saved = JSON.parse(localStorage.getItem('order_history') || '[]')
    if (saved.length > 0) {
      ordersHistory.value = saved
    } else if (props.currentOrder) {
      ordersHistory.value = [props.currentOrder]
    }
  } catch (e) {
    console.error('Error loading order_history:', e)
    ordersHistory.value = []
  }
}

// Delete Handler
const handleDeleteOrder = (orderId) => {
  if (!orderId) return

  if (confirm('Apakah Anda yakin ingin menghapus pesanan ini?')) {
    // 1. Filter state local
    ordersHistory.value = ordersHistory.value.filter(o => o.id !== orderId)

    // 2. Sync ke localStorage
    localStorage.setItem('order_history', JSON.stringify(ordersHistory.value))

    // 3. Emit ke parent jika App.vue perlu update state
    emit('deleteOrder', orderId)
  }
}
</script>