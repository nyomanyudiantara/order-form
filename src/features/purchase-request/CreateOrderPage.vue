<template>
  <div class="min-h-screen bg-gray-900 p-6 flex justify-center text-gray-900 font-sans">
    <div class="w-full max-w-5xl bg-white p-8 shadow-md rounded">
      
      <!-- Top Header -->
      <header class="bg-gray-200 p-4 rounded flex justify-between items-center mb-8">
        <div class="flex items-center gap-8">
          <div class="font-bold text-lg">LOGO</div>
          <div class="font-bold">
            Cabang: <span class="border-b border-black px-1">[Outlet Denpasar Utara II]</span>
          </div>
        </div>
        <button 
          @click="$emit('viewHistory')" 
          class="bg-gray-300 text-black px-4 py-2 font-bold hover:bg-gray-400 rounded cursor-pointer"
        >
          Order History
        </button>
      </header>

      <!-- Main Title -->
      <h1 class="text-2xl font-bold text-center mb-8">
        FORM PEMESANAN STOCK CABANG (PURCHASE ORDER)
      </h1>

      <!-- Main Content Grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
        
        <!-- Left Column: Product Catalog -->
        <div>
          <h2 class="font-bold text-lg mb-4">KATALOG PRODUK HO</h2>
          <div class="space-y-4">
            <div 
              v-for="item in products" 
              :key="item.id" 
              class="bg-gray-300 p-4 rounded flex gap-4 items-center"
            >
              <div class="w-24 h-24 bg-gray-200 flex items-center justify-center font-bold text-gray-600 shrink-0">
                IMG
              </div>
              <div class="flex-1">
                <h3 class="font-bold text-lg leading-tight">{{ item.name }}</h3>
                <p class="text-xs text-gray-600 mb-2">Stock HO: {{ item.stock }} pcs</p>
                <p class="font-bold text-sm mb-2">
                  Rp {{ formatPrice(item.price) }} / pcs
                </p>
                <div class="flex items-center gap-2 font-bold text-sm">
                  <button 
                    @click="updateQty(item, -1)" 
                    class="px-2 bg-gray-200 rounded hover:bg-gray-400 cursor-pointer"
                  >
                    [-]
                  </button>
                  <span>[{{ item.qty }}]</span>
                  <button 
                    @click="updateQty(item, 1)" 
                    class="px-2 bg-gray-200 rounded hover:bg-gray-400 cursor-pointer"
                  >
                    [+]
                  </button>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Right Column: Cart Summary -->
        <div>
          <h2 class="font-bold text-lg mb-4">RINGKASAN PESANAN (CART)</h2>
          
          <!-- Selected Items Box -->
          <div class="border-2 border-dashed border-black p-4 rounded mb-4">
            <h3 class="font-bold mb-3">Item Terpilih:</h3>
            
            <div v-if="selectedProducts.length === 0" class="text-sm text-gray-500 italic mb-4">
              Belum ada item terpilih
            </div>

            <div v-else class="space-y-2 mb-4 text-sm">
              <div v-for="(item, index) in selectedProducts" :key="item.id" class="flex justify-between">
                <span>{{ index + 1 }}. {{ item.name }}</span>
                <div class="flex gap-4">
                  <span>x {{ item.qty }}</span>
                  <span class="w-24 text-right">Rp{{ formatPrice(item.price * item.qty) }}</span>
                </div>
              </div>
            </div>

            <div class="border-t border-gray-400 pt-3 space-y-1 text-sm">
              <div class="flex justify-between font-bold">
                <span>Subtotal:</span>
                <span>Rp{{ formatPrice(subtotal) }}</span>
              </div>
              <div class="flex justify-between">
                <span>Tax (11%)</span>
                <span>Rp{{ formatPrice(tax) }}</span>
              </div>
              <div class="flex justify-between">
                <span>Expedisi: <span class="ml-2">[Cargo JNR]</span></span>
              </div>
              <div class="flex justify-between">
                <span>Est. Ongkit:</span>
                <span>Rp{{ formatPrice(shippingFee) }}</span>
              </div>
            </div>
          </div>

          <!-- Total & Payment Box -->
          <div class="border-2 border-dashed border-black p-4 rounded space-y-4">
            <div class="flex justify-between items-center text-lg font-bold">
              <span>TOTAL TAGIHAN:</span>
              <span>Rp{{ formatPrice(grandTotal) }}</span>
            </div>

            <div>
              <h4 class="font-bold mb-2">METODE PEMBAYARAN:</h4>
              <div class="flex items-center gap-3 text-sm font-semibold">
                <!-- Transfer Bank -->
                <label class="cursor-pointer flex items-center gap-1 select-none">
                  <input 
                    type="radio" 
                    value="Transfer Bank" 
                    v-model="paymentMethod" 
                    class="hidden" 
                  />
                  <span :class="paymentMethod === 'Transfer Bank' ? 'text-green-600 font-bold' : ''">
                    ({{ paymentMethod === 'Transfer Bank' ? '✓' : ' ' }}) Transfer Bank
                  </span>
                </label>
                <span>,</span>

                <!-- COD -->
                <label class="cursor-pointer flex items-center gap-1 select-none">
                  <input 
                    type="radio" 
                    value="COD" 
                    v-model="paymentMethod" 
                    class="hidden" 
                  />
                  <span :class="paymentMethod === 'COD' ? 'text-green-600 font-bold' : ''">
                    ({{ paymentMethod === 'COD' ? '✓' : ' ' }}) COD
                  </span>
                </label>
                <span>,</span>

                <!-- QRIS -->
                <label class="cursor-pointer flex items-center gap-1 select-none">
                  <input 
                    type="radio" 
                    value="QRIS" 
                    v-model="paymentMethod" 
                    class="hidden" 
                  />
                  <span :class="paymentMethod === 'QRIS' ? 'text-green-600 font-bold' : ''">
                    ({{ paymentMethod === 'QRIS' ? '✓' : ' ' }}) QRIS
                  </span>
                </label>
              </div>
            </div>

            <div class="text-right pt-2">
              <button 
                @click="submitOrder" 
                :disabled="selectedProducts.length === 0"
                :class="[
                  'font-bold text-black px-6 py-2 rounded transition-colors',
                  selectedProducts.length === 0 
                    ? 'bg-gray-200 text-gray-400 opacity-60 cursor-not-allowed' 
                    : 'bg-gray-300 hover:bg-gray-400 cursor-pointer'
                ]"
              >
                Submit Order / Bayar
              </button>
            </div>
          </div>
        </div>

      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

defineProps({
  historyCount: { type: Number, default: 0 }
})

const emit = defineEmits(['orderSubmitted', 'viewHistory'])

const paymentMethod = ref('Transfer Bank')
const shippingFee = ref(50000)

const products = ref([
  { id: 1, name: 'Modul Calistung Level 1', stock: 500, price: 20000, qty: 20 },
  { id: 2, name: 'Modul Calistung Level 2', stock: 70, price: 20000, qty: 0 },
  { id: 3, name: 'Tas Desain Terbaru', stock: 1500, price: 100000, qty: 1 }
])

const selectedProducts = computed(() => products.value.filter(p => p.qty > 0))
const subtotal = computed(() => selectedProducts.value.reduce((sum, item) => sum + (item.price * item.qty), 0))
const tax = computed(() => Math.round(subtotal.value * 0.11))
const grandTotal = computed(() => subtotal.value > 0 ? subtotal.value + tax.value + shippingFee.value : 0)

const formatPrice = (value) => new Intl.NumberFormat('id-ID').format(value)

const updateQty = (item, delta) => {
  const newQty = item.qty + delta
  if (newQty >= 0 && newQty <= item.stock) {
    item.qty = newQty
  }
}

const submitOrder = () => {
  if (selectedProducts.value.length === 0) {
    alert('Keranjang belanja kosong!')
    return
  }

  const newOrder = {
    id: `ORD-${Date.now()}`,
    date: new Date().toLocaleString('id-ID'),
    catalogState: JSON.parse(JSON.stringify(products.value)),
    items: JSON.parse(JSON.stringify(selectedProducts.value)),
    subtotal: subtotal.value,
    tax: tax.value,
    shippingFee: shippingFee.value,
    grandTotal: grandTotal.value,
    paymentMethod: paymentMethod.value
  }

  emit('orderSubmitted', newOrder)
}
</script>