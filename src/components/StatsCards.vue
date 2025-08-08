<template>

    <div class="py-8 px-4 mx-auto max-w-screen-xl lg:py-12 lg:px-6">

        <div class="space-y-8 lg:grid lg:grid-cols-3 md:grid-cols-2 grid-cols-1 sm:gap-6 xl:gap-10 lg:space-y-0">

            <div v-for="(stat, index) in stats" :key="index" 
                class="bg-white shadow-md rounded-lg p-6">

                <h3 class="text-sm font-medium">{{ stat.title }}</h3>
                <span class="mt-2 text-2xl font-bold">{{ stat.value }}</span>
                <p class="text-xs text-muted-foreground">{{ stat.description }}</p>

            </div>

        </div>

    </div>

</template>

<script setup>
import { ref, watchEffect } from 'vue';

const props = defineProps({
  totalStock: Number,
  avgPrice: Number,
  uniqueCategories: Number
});

const stats = ref([
    { title: "Total Productos", value: "0", description: "productos en inventario" },
    { title: "Categorías Únicas", value: "0", description: "categorías diferentes" },
    { title: "Precio Promedio en $", value: "0", description: "precio promedio de los productos" }
]);

watchEffect(() => {
  stats.value = [
    { title: "Total Productos", value: props.totalStock.toLocaleString(), description: "productos en inventario" },
    { title: "Categorías Únicas", value: props.uniqueCategories.toLocaleString(), description: "categorías diferentes" },
    { title: "Precio Promedio en $", value: props.avgPrice.toLocaleString(), description: "precio promedio de los productos" }
  ];
});
</script>

<style>

</style>