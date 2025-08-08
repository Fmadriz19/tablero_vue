<template>
    <div class="bg-white rounded-lg shadow-md m-2 py-6 px-4 mx-auto md:max-w-screen-lg lg:max-w-screen-xl lg:py-10 lg:px-6">
        <div class="mb-4 flex items-center gap-2">
            <svg class="h-5 w-5 text-gray-500" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M3 4a1 1 0 011-1h16a1 1 0 011 1v2a1 1 0 01-.293.707L15 13.414V19a1 1 0 01-.293.707l-2 2A1 1 0 0111 21v-7.586L3.293 6.707A1 1 0 013 6V4z"/>
            </svg>
            <span class="font-semibold text-lg">Filtros</span>
        </div>
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">
            
            <div class="space-y-2 flex flex-col items-center">
                <label for="category" class="block text-sm font-medium">Categoría</label>
                <select
                    id="category"
                    v-model="category"
                    class="block w-full p-2 border border-gray-300 rounded-lg text-center"
                >
                    <option value="Todas">Todas las categorías</option>
                    <option v-for="cat in categories" :key="cat" :value="cat">{{ cat }}</option>
                </select>
            </div>
            
            <div class="space-y-2 flex flex-col items-center">
                <label for="minPrice" class="block text-sm font-medium">Precio mínimo (USD)</label>
                <input
                    id="minPrice"
                    type="number"
                    min="0"
                    :max="priceRange[1]"
                    v-model.number="priceRange[0]"
                    placeholder="0"
                    class="block w-full p-2 border border-gray-300 rounded-lg text-center"
                />
            </div>
            
            <div class="space-y-2 flex flex-col items-center">
                <label for="maxPrice" class="block text-sm font-medium">Precio máximo (USD)</label>
                <input
                    id="maxPrice"
                    type="number"
                    :min="priceRange[0]"
                    v-model.number="priceRange[1]"
                    :max="maxPrice"
                    placeholder="1000"
                    class="block w-full p-2 border border-gray-300 rounded-lg text-center"
                />
            </div>
            
            <div class="flex items-end justify-center w-full">
                <button
                    type="button"
                    @click="resetFilters"
                    class="w-full px-4 py-2 border rounded-lg text-sm font-medium bg-white hover:bg-gray-100"
                >
                    Limpiar filtros
                </button>
            </div>
        </div>
    </div>
</template>

<script setup>
const props = defineProps({
  categories: Array,
  minPrice: Number,
  maxPrice: Number,
  category: String,
  priceRange: Array
});

const category = defineModel('category');
const priceRange = defineModel('priceRange');

// Limpiar filtros
function resetFilters() {
  category.value = 'Todas';
  priceRange.value = [props.minPrice, props.maxPrice];
}
</script>