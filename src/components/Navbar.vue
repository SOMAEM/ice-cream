<script setup>
import { IceCream, ShoppingBag, Search, Sparkles } from 'lucide-vue-next'

defineProps({
  totalItems: Number,
  searchQuery: String,
})

const emit = defineEmits(['openCart', 'update:searchQuery'])
</script>

<template>
  <header class="sticky top-0 z-30 bg-white/80 backdrop-blur-md border-b border-rose-100">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-3.5 flex items-center justify-between gap-4">
      <!-- Brand Logo -->
      <a href="#" class="flex items-center gap-3 group">
        <div class="w-10 h-10 rounded-2xl bg-gradient-to-br from-rose-500 to-pink-600 text-white flex items-center justify-center shadow-md shadow-rose-200 group-hover:scale-105 transition">
          <IceCream class="w-5 h-5" />
        </div>
        <div>
          <span class="text-lg font-extrabold tracking-tight text-stone-900 block leading-none">
            Gelato & Co.
          </span>
          <span class="text-[11px] font-medium text-rose-500 flex items-center gap-1 mt-0.5">
            <Sparkles class="w-3 h-3" /> Handcrafted Daily
          </span>
        </div>
      </a>

      <!-- Search Bar -->
      <div class="hidden md:flex items-center flex-1 max-w-md relative">
        <Search class="w-4 h-4 text-stone-400 absolute left-3.5" />
        <input
          :value="searchQuery"
          @input="emit('update:searchQuery', $event.target.value)"
          type="text"
          placeholder="Search flavors (e.g., Pistachio, Mango, Fudge)..."
          class="w-full pl-10 pr-4 py-2 rounded-full bg-rose-50/70 border border-rose-100 text-sm text-stone-800 placeholder:text-stone-400 focus:outline-none focus:ring-2 focus:ring-rose-400 focus:bg-white transition"
        />
      </div>

      <!-- Cart Button -->
      <button
        @click="emit('openCart')"
        class="inline-flex items-center gap-2.5 px-4 py-2.5 rounded-full bg-stone-900 hover:bg-rose-600 text-white text-sm font-semibold shadow-sm transition cursor-pointer"
      >
        <ShoppingBag class="w-4 h-4" />
        <span class="hidden sm:inline">My Bag</span>
        <span
          class="px-2 py-0.5 text-xs rounded-full font-bold transition"
          :class="totalItems > 0 ? 'bg-rose-500 text-white' : 'bg-stone-700 text-stone-300'"
        >
          {{ totalItems }}
        </span>
      </button>
    </div>
  </header>
</template>