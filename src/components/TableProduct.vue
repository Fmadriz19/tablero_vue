<template>
    <section class="py-6 sm:py-5 mt-8">
        <div class="px-4 mx-auto max-w-screen-2xl lg:px-12">
        <div class="relative overflow-hidden bg-white shadow-md sm:rounded-lg">
            <div class="flex flex-col px-4 py-3 space-y-3 lg:flex-row lg:items-center lg:justify-between lg:space-y-0 lg:space-x-4">
            <h2 class="text-lg font-semibold text-gray-900">Productos</h2>
            </div>
            <div class="overflow-x-auto">
            <table class="w-full text-sm text-left text-gray-500 table-auto">
                <thead class="text-xs text-gray-700 uppercase bg-gray-50/60">
                <tr>
                    <th scope="col" class="px-4 py-3">Producto</th>
                    <th scope="col" class="px-4 py-3">Categoría</th>
                    <th scope="col" class="px-4 py-3">Stock</th>
                    <th scope="col" class="px-4 py-3">Calificación</th>
                    <th scope="col" class="px-4 py-3">Costo</th>
                </tr>
                </thead>
                <tbody>
                    <!-- Si no hay productos -->
                    <tr v-if="paginatedProducts.length === 0">
                        <td colspan="5" class="text-center py-6 text-gray-500">
                        No se encontraron productos para mostrar.
                        </td>
                    </tr>
                    
                    <tr
                        v-for="product in paginatedProducts"
                        :key="product.id"
                        class="border-b hover:bg-gray-100 cursor-pointer"
                        @click="openProduct(product)"
                    >
                        <td class="px-4 py-6 font-medium text-gray-900 whitespace-nowrap">
                        <div class="flex items-center">
                            <img
                            :src="product.image || '/placeholder.svg'"
                            :alt="product.title"
                            class="w-auto h-20 mr-3 rounded object-cover"
                            style="min-width: 80px; min-height: 80px;"
                            />
                            {{ product.title }}
                        </div>
                        </td>
                        <td class="px-4 py-6">
                        <span class="bg-primary-100 text-primary-800 text-xs font-medium px-2 py-0.5 rounded">
                            {{ product.category }}
                        </span>
                        </td>
                        <td class="px-4 py-6 font-medium text-gray-900 whitespace-nowrap">
                        <div class="flex items-center">
                            <div class="inline-block w-4 h-4 mr-2 bg-green-700 rounded-full"></div>
                            {{ product.rating?.count ?? 'N/A' }}
                        </div>
                        </td>
                        <td class="px-4 py-6 font-medium text-gray-900 whitespace-nowrap">
                        <div class="flex items-center">
                            <svg v-for="n in Math.round(product.rating?.rate ?? 0)" :key="n" aria-hidden="true" class="w-5 h-5 text-yellow-400" fill="currentColor" viewBox="0 0 20 20">
                            <path d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z"/>
                            </svg>
                            <span class="ml-1 text-gray-500">{{ product.rating?.rate ?? 'N/A' }}</span>
                        </div>
                        </td>
                        <td class="px-4 py-2 font-medium text-gray-900 whitespace-nowrap">
                        <div>
                            <div class="text-xl text-green-600 font-bold">${{ product.price }}</div>
                            <div class="text-sm text-gray-500">
                            Bs. {{ (product.price * props.usdToVesRate).toLocaleString('es-VE', { maximumFractionDigits: 2 }) }}
                            </div>
                        </div>
                        </td>
                    </tr>
                </tbody>
            </table>
            </div>

            <!-- Paginación -->
            <div
                v-if="totalPages > 1"
                class="flex flex-col md:flex-row md:items-center md:justify-between gap-2 mt-4 px-4 pb-4"
                >
                <div class="text-sm text-gray-700 text-center md:text-left">
                    Página {{ currentPage }} de {{ totalPages }}
                </div>
                <div class="flex flex-wrap items-center justify-center space-x-2">
                    <button
                    class="px-2 py-1 border rounded disabled:opacity-50 cursor-pointer disabled:cursor-not-allowed"
                    @click="handlePageChange(currentPage - 1)"
                    :disabled="currentPage === 1"
                    >
                    &lt; Anterior
                    </button>
                    <button
                    v-for="page in totalPages"
                    :key="page"
                    class="px-2 py-1 border rounded min-w-[40px] mb-1 cursor-pointer"
                    :class="currentPage === page ? 'bg-blue-500 text-white' : 'bg-white text-gray-800'"
                    @click="handlePageChange(page)"
                    >
                    {{ page }}
                    </button>
                    <button
                    class="px-2 py-1 border rounded disabled:opacity-50 cursor-pointer disabled:cursor-not-allowed"
                    @click="handlePageChange(currentPage + 1)"
                    :disabled="currentPage === totalPages"
                    >
                    Siguiente &gt;
                    </button>
                </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ProductCard Component -->
    <ProductCard
      v-if="selectedProduct"
      :product="selectedProduct"
      :usd-to-ves-rate="props.usdToVesRate"
      @close="selectedProduct = null"
    />
</template>

<script setup>
import { computed, ref, watch } from 'vue'
import ProductCard from './ProductCard.vue'

const props = defineProps({
  products: {
    type: Array,
    default: () => []
  },
  usdToVesRate: {
    type: Number,
    default: 0
  }
})

const currentPage = ref(1)
const pageSize = 5
const selectedProduct = ref(null)

const totalPages = computed(() => Math.ceil(props.products.length / pageSize))

const paginatedProducts = computed(() => {
  const start = (currentPage.value - 1) * pageSize
  return props.products.slice(start, start + pageSize)
})

function handlePageChange(page) {
  if (page >= 1 && page <= totalPages.value) {
    currentPage.value = page
  }
}

function openProduct(product) {
  selectedProduct.value = product
}

watch(() => props.products, () => {
  currentPage.value = 1
})
</script>

<style>


</style>