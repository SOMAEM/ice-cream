<script setup>
import { Plus, Flame, Leaf } from 'lucide-vue-next'

defineProps({
  flavor: Object,
})

const emit = defineEmits(['customize', 'quickAdd'])
</script>

<template>
  <article class="group bg-white rounded-3xl border border-rose-100/80 overflow-hidden shadow-xs hover:shadow-xl hover:-translate-y-1 transition-all duration-300 flex flex-col">
    <!-- Image Area -->
    <div class="relative h-52 overflow-hidden bg-rose-50">
      <img
        :src="flavor.image"
        :alt="flavor.name"
        class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
      />
      <!-- Badges -->
      <div class="absolute top-3 left-3 flex gap-1.5">
        <span
          v-if="flavor.popular"
          class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full bg-amber-400 text-stone-900 text-xs font-extrabold shadow-xs"
        >
          <Flame class="w-3.5 h-3.5" /> Popular
        </span>
        <span
          v-if="flavor.vegan"
          class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full bg-emerald-500 text-white text-xs font-bold shadow-xs"
        >
          <Leaf class="w-3.5 h-3.5" /> Dairy-Free
        </span>
      </div>
    </div>

    <!-- Body -->
    <div class="p-5 flex-1 flex flex-col justify-between">
      <div>
        <div class="flex items-center justify-between gap-2">
          <span class="text-xs font-bold uppercase tracking-wider text-rose-500">
            {{ flavor.category }}
          </span>
          <span class="text-xs text-stone-400 font-medium">{{ flavor.calories }} kcal</span>
        </div>
        <h3 class="text-lg font-extrabold text-stone-900 mt-1">{{ flavor.name }}</h3>
        <p class="text-sm text-stone-500 mt-1.5 line-clamp-2 leading-relaxed">
          {{ flavor.description }}
        </p>
      </div>

      <!-- Footer Actions -->
      <div class="mt-5 pt-4 border-t border-stone-100 flex items-center justify-between gap-2">
        <div>
          <span class="text-xs text-stone-400 block">From</span>
          <span class="text-xl font-black text-stone-900">${{ flavor.price.toFixed(2) }}</span>
        </div>

        <div class="flex items-center gap-2">
          <button
            @click="emit('customize', flavor)"
            class="px-3.5 py-2 rounded-xl bg-rose-50 hover:bg-rose-100 text-rose-700 text-xs font-bold transition cursor-pointer"
          >
            Customize
          </button>
          <button
            @click="emit('quickAdd', flavor)"
            title="Quick Add 1 Scoop"
            class="p-2.5 rounded-xl bg-rose-600 hover:bg-rose-700 text-white shadow-sm transition cursor-pointer"
          >
            <Plus class="w-4 h-4" />
          </button>
        </div>
      </div>
    </div>
  </article>
</template>