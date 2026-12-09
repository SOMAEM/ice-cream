<script setup>
import { ref, computed } from 'vue'
import { IceCream, ShoppingCart, Plus, Minus, Trash2, X, CheckCircle2, DogIcon } from 'lucide-vue-next'

const categories = ['All', 'Classic', 'Fruity', 'Chocolate & Nuts']
const selectedCategory = ref('All')
const isCartOpen = ref(false)
const orderSuccess = ref(false)

const flavors = ref([
  {
    id: 1,
    name: 'Madagascar Vanilla Bean',
    category: 'Classic',
    price: 3.5,
    description: 'Rich, creamy sweet cream speckled with real vanilla bean.',
    emoji: '🍨',
  },
  {
    id: 2,
    name: 'Strawberry Swirl',
    category: 'Fruity',
    price: 4.0,
    description: 'Fresh summer strawberries folded into velvety dairy.',
    emoji: '🍓',
  },
  {
    id: 3,
    name: 'Dark Chocolate Fudge',
    category: 'Chocolate & Nuts',
    price: 4.25,
    description: '70% dark cocoa ice cream with ribbons of warm fudge.',
    emoji: '🍫',
  },
  {
    id: 4,
    name: 'Roasted Pistachio',
    category: 'Chocolate & Nuts',
    price: 4.75,
    description: 'Nutty roasted pistachios with a delicate green finish.',
    emoji: '🥜',
  },
  {
    id: 5,
    name: 'Mango Sorbetto',
    category: 'Fruity',
    price: 3.75,
    description: 'Bright, refreshing ripe mango blended smooth.',
    emoji: '🥭',
  },
  {
    id: 6,
    name: 'Classic Espresso Cream',
    category: 'Classic',
    price: 4.0,
    description: 'Bold freshly brewed espresso swirled into sweet cream.',
    emoji: '☕',
  },
  {
    id: 7,
    name: 'Classic Espresso Cream',
    category: 'Classic',
    price: 4.0,
    description: 'Bold freshly brewed espresso swirled into sweet cream.',
    emoji: '🍌',
  },
  {
    id: 7,
    name: 'Classic Espresso Cream',
    category: 'Classic',
    price: 4.0,
    description: 'Bold freshly brewed espresso swirled into sweet cream.',
    emoji: '🍇',
  },
  {
    id: 7,
    name: 'Classic Espresso Cream',
    category: 'Classic',
    price: 4.0,
    description: 'Bold freshly brewed espresso swirled into sweet cream.',
    emoji: '🍍',
  },
  {
    id: 7,
    name: 'Classic Espresso Cream',
    category: 'Fruity',
    price: 4.0,
    description: 'Bold freshly brewed espresso swirled into sweet cream.',
    emoji: '🍍',
  },
])

const cart = ref([])

const filteredFlavors = computed(() => {
  if (selectedCategory.value === 'All') return flavors.value
  return flavors.value.filter((item) => item.category === selectedCategory.value)
})

const totalItems = computed(() =>
  cart.value.reduce((sum, item) => sum + item.quantity, 0)
)

const subtotal = computed(() =>
  cart.value.reduce((sum, item) => sum + item.price * item.quantity, 0)
)

function addToCart(flavor) {
  orderSuccess.value = false
  const existing = cart.value.find((item) => item.id === flavor.id)
  if (existing) {
    existing.quantity += 1
  } else {
    cart.value.push({ ...flavor, quantity: 1 })
  }
}

function updateQuantity(id, delta) {
  const item = cart.value.find((i) => i.id === id)
  if (!item) return
  item.quantity += delta
  if (item.quantity <= 0) {
    removeItem(id)
  }
}

function removeItem(id) {
  cart.value = cart.value.filter((i) => i.id !== id)
}

function checkout() {
  if (cart.value.length === 0) return
  cart.value = []
  orderSuccess.value = true
}
</script>

<template>
  <div class="min-h-screen bg-pink-50/60 text-stone-800">
    <!-- Navbar -->
    <header class="sticky top-0 z-20 bg-white/90 backdrop-blur border-b border-pink-100">
      <div class="max-w-6xl mx-auto px-4 py-4 flex items-center justify-between">
        <div class="flex items-center gap-2.5">
          <div class="p-2 rounded-xl bg-pink-500 text-white">
            <IceCream class="w-6 h-6" />
          </div>
          <div>
            <h1 class="text-xl font-bold tracking-tight text-stone-900">Sweet Scoop</h1>
            <p class="text-xs text-stone-500">Artisanal Ice Cream & Gelato</p>
          </div>
        </div>

        <button
          @click="isCartOpen = true"
          class="relative inline-flex items-center gap-2 px-4 py-2 rounded-full bg-stone-900 text-white text-sm font-medium hover:bg-pink-600 transition cursor-pointer"
        >
          <ShoppingCart class="w-4 h-4" />
          <span>Cart</span>
          <span
            v-if="totalItems > 0"
            class="ml-1 px-2 py-0.5 text-xs rounded-full bg-pink-500 text-white font-semibold"
          >
            {{ totalItems }}
          </span>
        </button>
      </div>
    </header>

    <!-- Hero -->
    <section class="max-w-6xl mx-auto px-4 pt-10 pb-6 text-center">
      <span class="inline-block px-3 py-1 rounded-full bg-pink-100 text-pink-700 text-xs font-semibold mb-3">
        Freshly churned daily
      </span>
      <h2 class="text-3xl sm:text-5xl font-extrabold text-stone-900 mb-3">
        Small-batch scoops made to brighten your day
      </h2>
      <p class="max-w-xl mx-auto text-stone-600">
        Pick your favorite flavors, build a scoop box, and get cold treats delivered straight to you.
      </p>
    </section>

    <!-- Category Filter -->
    <div class="max-w-6xl mx-auto px-4 py-4 flex flex-wrap justify-center gap-2">
      <button
        v-for="category in categories"
        :key="category"
        @click="selectedCategory = category"
        :class="[
          'px-4 py-2 rounded-full text-sm font-medium transition cursor-pointer',
          selectedCategory === category
            ? 'bg-pink-600 text-white shadow-sm'
            : 'bg-white text-stone-700 hover:bg-pink-100 border border-pink-100',
        ]"
      >
        {{ category }}
      </button>
    </div>

    <!-- Flavor Grid -->
    <main class="max-w-6xl mx-auto px-4 py-6 pb-16">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
        <article
          v-for="flavor in filteredFlavors"
          :key="flavor.id"
          class="bg-white rounded-2xl p-5 border border-pink-100 shadow-sm hover:shadow-md transition flex flex-col justify-between"
        >
          <div>
            <div class="flex items-start justify-between mb-4">
              <span class="text-4xl">{{ flavor.emoji }}</span>
              <span class="text-xs font-medium px-2.5 py-1 rounded-full bg-amber-50 text-amber-800 border border-amber-200">
                {{ flavor.category }}
              </span>
            </div>
            <h3 class="text-lg font-bold text-stone-900">{{ flavor.name }}</h3>
            <p class="text-sm text-stone-600 mt-1">{{ flavor.description }}</p>
          </div>

          <div class="mt-6 pt-4 border-t border-stone-100 flex items-center justify-between">
            <span class="text-lg font-bold text-stone-900">${{ flavor.price.toFixed(2) }}</span>
            <button
              @click="addToCart(flavor)"
              class="inline-flex items-center gap-1.5 px-4 py-2 rounded-xl bg-pink-600 hover:bg-pink-700 text-white text-sm font-medium transition cursor-pointer"
            >
              <Plus class="w-4 h-4" />
              Add Scoop
            </button>
          </div>
        </article>
      </div>
    </main>

    <!-- Cart Drawer -->
    <div
      v-if="isCartOpen"
      class="fixed inset-0 z-30 bg-black/40 flex justify-end"
      @click.self="isCartOpen = false"
    >
      <aside class="w-full max-w-md bg-white h-full shadow-2xl flex flex-col justify-between p-6">
        <div>
          <div class="flex items-center justify-between pb-4 border-b border-stone-100">
            <h2 class="text-lg font-bold text-stone-900">Your Scoop Bag ({{ totalItems }})</h2>
            <button
              @click="isCartOpen = false"
              class="p-1.5 rounded-lg text-stone-500 hover:bg-stone-100 cursor-pointer"
            >
              <X class="w-5 h-5" />
            </button>
          </div>

          <div v-if="orderSuccess" class="mt-6 p-4 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-800 flex items-start gap-3">
            <CheckCircle2 class="w-5 h-5 shrink-0 mt-0.5 text-emerald-600" />
            <div>
              <p class="font-semibold">Order placed!</p>
              <p class="text-sm">We’re scooping your order fresh right now.</p>
            </div>
          </div>

          <div v-else-if="cart.length === 0" class="py-16 text-center text-stone-500">
            Your bag is empty. Add a few scoops to get started!
          </div>

          <ul v-else class="divide-y divide-stone-100 mt-4 max-h-[60vh] overflow-y-auto">
            <li v-for="item in cart" :key="item.id" class="py-4 flex items-center justify-between gap-3">
              <div class="flex items-center gap-3">
                <span class="text-2xl">{{ item.emoji }}</span>
                <div>
                  <p class="font-semibold text-stone-900 text-sm">{{ item.name }}</p>
                  <p class="text-xs text-stone-500">${{ (item.price * item.quantity).toFixed(2) }}</p>
                </div>
              </div>

              <div class="flex items-center gap-1.5">
                <button
                  @click="updateQuantity(item.id, -1)"
                  class="p-1 rounded-lg border border-stone-200 hover:bg-stone-100 cursor-pointer"
                >
                  <Minus class="w-3.5 h-3.5" />
                </button>
                <span class="w-6 text-center text-sm font-medium">{{ item.quantity }}</span>
                <button
                  @click="updateQuantity(item.id, 1)"
                  class="p-1 rounded-lg border border-stone-200 hover:bg-stone-100 cursor-pointer"
                >
                  <Plus class="w-3.5 h-3.5" />
                </button>
                <button
                  @click="removeItem(item.id)"
                  class="p-1 ml-1 rounded-lg text-rose-500 hover:bg-rose-50 cursor-pointer"
                >
                  <Trash2 class="w-4 h-4" />
                </button>
              </div>
            </li>
          </ul>
        </div>

        <div class="pt-4 border-t border-stone-100">
          <div class="flex items-center justify-between text-base font-bold text-stone-900 mb-4">
            <span>Subtotal</span>
            <span>${{ subtotal.toFixed(2) }}</span>
          </div>
          <button
            @click="checkout"
            :disabled="cart.length === 0"
            class="w-full py-3 rounded-xl bg-pink-600 hover:bg-pink-700 disabled:bg-stone-300 text-white font-semibold transition cursor-pointer"
          >
            Place Order
          </button>
        </div>
      </aside>
    </div>
  </div>
</template>