<script setup>
import { Star, Truck, Clock } from 'lucide-vue-next'

const emit = defineEmits(['explore'])
</script>

<template>
  <section class="relative overflow-hidden bg-gradient-to-br from-rose-100 via-amber-50 to-pink-100 border-b border-rose-100">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-12 lg:py-16 grid lg:grid-cols-2 gap-10 items-center">
      <!-- Left Content -->
      <div>
        <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-white/90 text-rose-600 text-xs font-bold shadow-xs mb-5">
          <Star class="w-3.5 h-3.5 fill-amber-400 text-amber-400" />
          <span>4.9 Rated • 100% Organic Dairy & Fresh Fruit</span>
        </div>

        <h1 class="text-4xl sm:text-5xl lg:text-6xl font-black text-stone-900 tracking-tight leading-[1.1]">
          Happiness served in every <span class="text-rose-600">creamy scoop.</span>
        </h1>

        <p class="mt-4 text-base sm:text-lg text-stone-600 max-w-lg leading-relaxed">
          Choose your scoops, pick a freshly baked waffle cone or cup, and top it off with hot fudge, nuts, and berries.
        </p>

        <div class="mt-7 flex flex-wrap items-center gap-3">
          <button
            @click="emit('explore')"
            class="px-6 py-3.5 rounded-full bg-rose-600 hover:bg-rose-700 text-white font-bold text-sm shadow-lg shadow-rose-200 transition cursor-pointer"
          >
            Order Fresh Scoops
          </button>
          <div class="flex items-center gap-4 text-xs font-semibold text-stone-600 px-2">
            <span class="flex items-center gap-1.5"><Truck class="w-4 h-4 text-rose-500" /> Insulated Cold Delivery</span>
            <span class="flex items-center gap-1.5"><Clock class="w-4 h-4 text-rose-500" /> Under 30 Mins</span>
          </div>
        </div>
      </div>

      <!-- Right Visual Card -->
      <div class="relative flex justify-center">
        <div class="relative w-full max-w-md rounded-3xl overflow-hidden shadow-2xl border-4 border-white rotate-1 hover:rotate-0 transition duration-300">
          <img
            src="https://images.unsplash.com/photo-1563805042-7684c019e1cb?auto=format&fit=crop&w=900&q=80"
            alt="Artisanal ice cream scoops"
            class="w-full h-80 sm:h-96 object-cover"
          />
          <div class="absolute bottom-4 left-4 right-4 bg-white/95 backdrop-blur-md p-4 rounded-2xl shadow-lg flex items-center justify-between">
            <div>
              <p class="text-xs font-bold uppercase tracking-wider text-rose-500">Bestseller Combo</p>
              <p class="text-sm font-extrabold text-stone-900">Triple Berry & Waffle Bowl</p>
            </div>
            <span class="px-3 py-1.5 rounded-xl bg-rose-600 text-white font-extrabold text-sm">
              $6.50
            </span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>