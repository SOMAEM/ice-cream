<script setup>
import { ref, computed, watch } from 'vue'
import { X, Check } from 'lucide-vue-next'

const props = defineProps({
  flavor: Object,
})

const emit = defineEmits(['close', 'addCustomized'])

const scoopOptions = [
  { label: '1 Scoop', multiplier: 1, extra: 0 },
  { label: '2 Scoops', multiplier: 2, extra: 2.0 },
  { label: '3 Scoops', multiplier: 3, extra: 3.75 },
]

const vesselOptions = [
  { name: 'Paper Cup', extra: 0 },
  { name: 'Sugar Cone', extra: 0.5 },
  { name: 'Waffle Cone', extra: 1.0 },
]

const toppingOptions = [
  { name: 'Rainbow Sprinkles', price: 0.5 },
  { name: 'Hot Dark Fudge', price: 0.75 },
  { name: 'Crushed Pistachios', price: 0.85 },
  { name: 'Fresh Strawberries', price: 0.9 },
]

const selectedScoop = ref(scoopOptions[0])
const selectedVessel = ref(vesselOptions[0])
const selectedToppings = ref([])

watch(
  () => props.flavor,
  () => {
    selectedScoop.value = scoopOptions[0]
    selectedVessel.value = vesselOptions[0]
    selectedToppings.value = []
  }
)

function toggleTopping(topping) {
  const idx = selectedToppings.value.findIndex((t) => t.name === topping.name)
  if (idx >= 0) selectedToppings.value.splice(idx, 1)
  else selectedToppings.value.push(topping)
}

const finalUnitPrice = computed(() => {
  if (!props.flavor) return 0
  const toppingsTotal = selectedToppings.value.reduce((s, t) => s + t.price, 0)
  return props.flavor.price + selectedScoop.value.extra + selectedVessel.value.extra + toppingsTotal
})

function confirmAdd() {
  emit('addCustomized', {
    ...props.flavor,
    customKey: `${props.flavor.id}-${selectedScoop.value.label}-${selectedVessel.value.name}-${selectedToppings.value.map((t) => t.name).join(',')}`,
    price: finalUnitPrice.value,
    details: `${selectedScoop.value.label} • ${selectedVessel.value.name}${
      selectedToppings.value.length
        ? ' • + ' + selectedToppings.value.map((t) => t.name).join(', ')
        : ''
    }`,
  })
  emit('close')
}
</script>

<template>
  <div
    v-if="flavor"
    class="fixed inset-0 z-50 bg-stone-900/50 backdrop-blur-xs flex items-center justify-center p-4"
    @click.self="emit('close')"
  >
    <div class="bg-white w-full max-w-lg rounded-3xl shadow-2xl overflow-hidden animate-in fade-in zoom-in-95 duration-200">
      <!-- Header Image -->
      <div class="relative h-44">
        <img :src="flavor.image" :alt="flavor.name" class="w-full h-full object-cover" />
        <button
          @click="emit('close')"
          class="absolute top-3 right-3 p-2 rounded-full bg-white/90 text-stone-800 hover:bg-white shadow-md cursor-pointer"
        >
          <X class="w-4 h-4" />
        </button>
      </div>

      <div class="p-6 space-y-5 max-h-[75vh] overflow-y-auto">
        <div>
          <h3 class="text-xl font-black text-stone-900">{{ flavor.name }}</h3>
          <p class="text-sm text-stone-500 mt-0.5">{{ flavor.description }}</p>
        </div>

        <!-- Scoops -->
        <div>
          <label class="text-xs font-extrabold uppercase tracking-wider text-stone-500 block mb-2">
            1. Choose Size
          </label>
          <div class="grid grid-cols-3 gap-2">
            <button
              v-for="scoop in scoopOptions"
              :key="scoop.label"
              @click="selectedScoop = scoop"
              :class="[
                'p-2.5 rounded-xl border text-left transition cursor-pointer',
                selectedScoop.label === scoop.label
                  ? 'border-rose-600 bg-rose-50 text-rose-700'
                  : 'border-stone-200 hover:border-rose-300',
              ]"
            >
              <span class="text-sm font-bold block">{{ scoop.label }}</span>
              <span class="text-xs text-stone-500">
                {{ scoop.extra === 0 ? 'Included' : `+$${scoop.extra.toFixed(2)}` }}
              </span>
            </button>
          </div>
        </div>

        <!-- Cone / Cup -->
        <div>
          <label class="text-xs font-extrabold uppercase tracking-wider text-stone-500 block mb-2">
            2. Cup or Cone
          </label>
          <div class="grid grid-cols-3 gap-2">
            <button
              v-for="vessel in vesselOptions"
              :key="vessel.name"
              @click="selectedVessel = vessel"
              :class="[
                'p-2.5 rounded-xl border text-left transition cursor-pointer',
                selectedVessel.name === vessel.name
                  ? 'border-rose-600 bg-rose-50 text-rose-700'
                  : 'border-stone-200 hover:border-rose-300',
              ]"
            >
              <span class="text-sm font-bold block">{{ vessel.name }}</span>
              <span class="text-xs text-stone-500">
                {{ vessel.extra === 0 ? 'Free' : `+$${vessel.extra.toFixed(2)}` }}
              </span>
            </button>
          </div>
        </div>

        <!-- Toppings -->
        <div>
          <label class="text-xs font-extrabold uppercase tracking-wider text-stone-500 block mb-2">
            3. Add Toppings (Optional)
          </label>
          <div class="grid grid-cols-2 gap-2">
            <button
              v-for="topping in toppingOptions"
              :key="topping.name"
              @click="toggleTopping(topping)"
              :class="[
                'p-2.5 rounded-xl border flex items-center justify-between text-left transition cursor-pointer',
                selectedToppings.some((t) => t.name === topping.name)
                  ? 'border-rose-600 bg-rose-50 text-rose-700'
                  : 'border-stone-200 hover:border-rose-300',
              ]"
            >
              <div>
                <span class="text-xs font-bold block">{{ topping.name }}</span>
                <span class="text-[11px] text-stone-500">+${{ topping.price.toFixed(2) }}</span>
              </div>
              <Check
                v-if="selectedToppings.some((t) => t.name === topping.name)"
                class="w-4 h-4 text-rose-600 shrink-0"
              />
            </button>
          </div>
        </div>

        <!-- Confirm Button -->
        <button
          @click="confirmAdd"
          class="w-full py-3.5 rounded-2xl bg-rose-600 hover:bg-rose-700 text-white font-bold text-sm shadow-lg shadow-rose-200 transition cursor-pointer"
        >
          Add to Bag • ${{ finalUnitPrice.toFixed(2) }}
        </button>
      </div>
    </div>
  </div>
</template>