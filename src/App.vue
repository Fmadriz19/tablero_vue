<template>
  <div>
    <main class="bg-gray-100 pt-10">

      <!-- Navbar -->
      <Navbar :usd-to-ves-rate="usdToVesRate" />

      <!-- Cartas de Estadisticas -->
      <StatsCards
        :total-stock="totalStock"
        :avg-price="avgPrice"
        :unique-categories="uniqueCategories"
      />

      <!-- Filtros -->
      <filtersCard
        :categories="categories"
        v-model:category="selectedCategory"
        v-model:priceRange="priceRange"
        :min-price="minPrice"
        :max-price="maxPrice"
      />

      <!-- Tabla de Productos -->
      <TableProduct :products="filteredProducts" :usd-to-ves-rate="usdToVesRate" /> <!-- NUEVO -->
    </main>
  </div>
</template>

<script setup>

import { ref, onMounted, computed } from 'vue';
import StatsCards from './components/StatsCards.vue';
import TableProduct from './components/TableProduct.vue';
import filtersCard from './components/filtersCard.vue';
import Navbar from './components/navbar.vue';
import axios from 'axios';

const products = ref([]);
const categories = ref([]);
const selectedCategory = ref('Todas');
const priceRange = ref([0, 0]);
const minPrice = ref(0);
const maxPrice = ref(0);
const usdToVesRate = ref(0);

async function get_Products() {
  const res = await axios.get('https://fakestoreapi.com/products');
  products.value = res.data;
  const prices = products.value.map(p => p.price);
  minPrice.value = Math.floor(Math.min(...prices));
  maxPrice.value = Math.ceil(Math.max(...prices));
  priceRange.value = [minPrice.value, maxPrice.value];
}

async function get_Categories() {
  const res = await axios.get('https://fakestoreapi.com/products/categories');
  categories.value = ['Todas', ...res.data];
}

async function get_bcv() {
  try {
    const res = await axios.get('https://pydolarve.org/api/v2/tipo-cambio?currency=usd');
    usdToVesRate.value = res.data.price;
  } catch (error) {
    console.error('Error al obtener el tipo de cambio:', error);
  }
}

onMounted(() => {
  get_Products();
  get_Categories();
  get_bcv();
});

// Productos
const filteredProducts = computed(() => {
  let filtered = products.value;
  if (selectedCategory.value && selectedCategory.value !== 'Todas') {
    filtered = filtered.filter(p => p.category === selectedCategory.value);
  }
  filtered = filtered.filter(
    p => p.price >= priceRange.value[0] && p.price <= priceRange.value[1]
  );
  return filtered;
});

// Estadísticas
const totalStock = computed(() =>
  filteredProducts.value.reduce((acc, p) => acc + (p.rating?.count ?? 0), 0)
);

const avgPrice = computed(() => {
  if (filteredProducts.value.length === 0) return 0;
  const total = filteredProducts.value.reduce((acc, p) => acc + (p.price ?? 0), 0);
  return (total / filteredProducts.value.length).toFixed(2);
});

const uniqueCategories = computed(() => {
  const set = new Set(filteredProducts.value.map(p => p.category));
  return set.size;
});
</script>

<style scoped>
</style>
