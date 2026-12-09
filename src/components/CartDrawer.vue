<script setup>
import { computed } from 'vue'
import { X, Plus, Minus, Trash2, ShoppingBag, CheckCircle2 } from 'lucide-vue-next'

const props = defineProps({
  isOpen: Boolean,
  cart: Array,
  orderSuccess: Boolean,
})

const emit = defineEmits(['close', 'updateQty', 'removeItem', 'checkout'])

const subtotal = computed(() =>
  props.cart.reduce((sum, item) => sum + item.price * item.quantity, 0)
)
const deliveryFee = computed(() => (props.cart.length > 0 ? 1.5 : 0))
const total = computed(() => subtotal.value + deliveryFee.value)
</script>

<template>
  <div
    v-if="isOpen"
    class="fixed inset-0 z-50 bg-stone-900/40 backdrop-blur-xs flex justify-end"
    @click.self="emit('close')"
  >
    <aside class="w-full max-w-md bg-white h-full shadow-2xl flex flex-col justify-between">
      <!-- Header -->
      <div class="p-6 border-b border-stone-100 flex items-center justify-between">
        <div class="flex items-center gap-2.5">
          <ShoppingBag class="w-5 h-5 text-rose-600" />
          <h2 class="text-lg font-black text-stone-900">Your Scoop Bag</h2>
        </div>
        <button
          @click="emit('close')"
          class="p-2 rounded-full text-stone-500 hover:bg-stone-100 cursor-pointer"
        >
          <X class="w-5 h-5" />
        </button>
      </div>

      <!-- Content -->
      <div class="flex-1 overflow-y-auto p-6">
        <div
          v-if="orderSuccess"
          class="p-5 rounded-2xl bg-emerald-50 border border-emerald-200 text-emerald-900 text-center space-y-2"
        >
          <CheckCircle2 class="w-10 h-10 text-emerald-600 mx-auto" />
          <h3 class="font-extrabold text-base">Order Confirmed!</h3>
          <p class="text-sm text-emerald-700">
            Your scoops are being packed in an insulated chiller box right now.
          </p>
        </div>

        <div v-else-if="cart.length === 0" class="py-20 text-center space-y-2">
          <p class="text-4xl">🍨</p>
          <p class="font-bold text-stone-800">Your bag is empty</p>
          <p class="text-sm text-stone-400">Pick a flavor to start building your treat.</p>
        </div>

        <ul v-else class="space-y-4">
          <li
            v-for="item in cart"
            :key="item.customKey"
            class="p-3.5 rounded-2xl bg-rose-50/40 border border-rose-100 flex gap-3.5 items-center"
          >
            <img
              :src="item.image"
              :alt="item.name"
              class="w-16 h-16 rounded-xl object-cover shrink-0"
            />
            <div class="flex-1 min-w-0">
              <h4 class="font-bold text-sm text-stone-900 truncate">{{ item.name }}</h4>
              <p class="text-xs text-stone-500 truncate">{{ item.details }}</p>
              <p class="text-sm font-extrabold text-rose-600 mt-1">
                ${{ (item.price * item.quantity).toFixed(2) }}
              </p>
            </div>

            <div class="flex flex-col items-end gap-2">
              <button
                @click="emit('removeItem', item.customKey)"
                class="text-stone-400 hover:text-rose-600 cursor-pointer"
              >
                <Trash2 class="w-4 h-4" />
              </button>
              <div class="flex items-center gap-1.5 bg-white border border-stone-200 rounded-lg px-1.5 py-1">
                <button @click="emit('updateQty', item.customKey, -1)" class="cursor-pointer">
                  <Minus class="w-3 h-3" />
                </button>
                <span class="text-xs font-bold w-5 text-center">{{ item.quantity }}</span>
                <button @click="emit('updateQty', item.customKey, 1)" class="cursor-pointer">
                  <Plus class="w-3 h-3" />
                </button>
              </div>
            </div>
          </li>
        </ul>
      </div>

      <!-- Footer Checkout -->
      <div class="p-6 border-t border-stone-100 bg-stone-50/70 space-y-3">
        <div class="flex justify-between text-sm text-stone-600">
          <span>Subtotal</span>
          <span class="font-semibold">${{ subtotal.toFixed(2) }}</span>
        </div>
        <div class="flex justify-between text-sm text-stone-600">
          <span>Cold Pack Delivery</span>
          <span class="font-semibold">${{ deliveryFee.toFixed(2) }}</span>
        </div>
        <div class="flex justify-between text-base font-black text-stone-900 pt-2 border-t border-stone-200">
          <span>Total</span>
          <span>${{ total.toFixed(2) }}</span>
        </div>

        <button
          @click="emit('checkout')"
          :disabled="cart.length === 0"
          class="w-full py-3.5 rounded-2xl bg-rose-600 hover:bg-rose-700 disabled:bg-stone-300 text-white font-bold text-sm shadow-md transition cursor-pointer"
        >
          Checkout Now
        </button>
      </div>
    </aside>
  </div>
</template>