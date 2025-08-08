<template>
  <div class="fixed inset-0 z-50 flex items-center justify-center bg-black/40">
    <div class="bg-white rounded-lg shadow-lg max-w-md w-full p-6 relative">
      <button @click="$emit('close')" class="absolute top-2 right-2 text-gray-400 hover:text-gray-700 text-xl">&times;</button>
      <div v-if="product" class="space-y-4">
        <div class="flex justify-center">
          <img
            :src="product.image || '/placeholder.svg'"
            :alt="product.title"
            width="200"
            height="200"
            class="rounded-lg object-cover "
          />
        </div>
        <div class="text-center space-y-2">
          <h3 class="text-xl font-bold text-gray-900">{{ product.title }}</h3>
          <span class="inline-block bg-gray-200 text-gray-800 text-xs px-2 py-1 rounded">{{ product.category }}</span>
        </div>
        <div class="space-y-3">
          <div class="flex justify-between items-center p-3 bg-gray-50 rounded-lg">
            <span class="text-sm font-medium text-gray-600">Precio USD:</span>
            <span class="text-lg font-bold text-green-600">${{ product.price }}</span>
          </div>
          <div class="flex justify-between items-center p-3 bg-gray-50 rounded-lg">
            <span class="text-sm font-medium text-gray-600">Precio Bs:</span>
            <span class="text-lg font-bold text-blue-600">
              Bs. {{ (product.price * usdToVesRate).toLocaleString('es-VE', { maximumFractionDigits: 2 }) }}
            </span>
          </div>
          <div class="flex justify-between items-center p-3 bg-gray-50 rounded-lg">
            <span class="text-sm font-medium text-gray-600">Calificación:</span>
            <div>
              <svg v-for="n in Math.round(product.rating?.rate ?? 0)" :key="n" aria-hidden="true" class="w-5 h-5 text-yellow-400 inline" fill="currentColor" viewBox="0 0 20 20">
                <path d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z"/>
              </svg>
              <span class="ml-1 text-gray-500">{{ product.rating?.rate ?? 'N/A' }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
const props = defineProps({
  product: Object,
  usdToVesRate: Number
});
</script>

<style>

</style>