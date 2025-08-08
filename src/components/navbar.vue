<template>
    <header class="antialiased md:w-2xl lg:w-4xl mx-auto fixed top-0 left-0 right-0 z-50">
        <nav class="bg-white/80 backdrop-blur bg-opacity-80 shadow-lg rounded-b-3xl border-gray-200 px-4 lg:px-6 py-2.5">
            <div class="flex flex-col gap-2 sm:flex-row sm:justify-between sm:items-center">
                <div class="flex justify-start items-center">
                    
                    <a href="https://flowbite.com" class="flex mr-4">
                        <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQXLnq3jTcfnRxo8VFEh3HvZOzmlMAQbbLibA&s" class="mr-3 h-8 rounded-full" alt="FlowBite Logo" />
                        <span class="self-center text-2xl font-semibold whitespace-nowrap">Retail Venezuela</span>
                    </a>
                    </div>
                <div class="flex items-center lg:order-2 gap-4">


                    <div class="text-sm text-gray-700 font-semibold bg-gray-100 px-3 py-1 rounded">
                        Tasa: <span class="text-green-700">${{ props.usdToVesRate }}</span> Bs/USD
                    </div>

                    <button type="button" class="flex mx-3 text-sm bg-gray-800 rounded-full md:mr-0">
                        <img class="w-8 h-8 rounded-full" src="https://images.pexels.com/photos/4468805/pexels-photo-4468805.jpeg" alt="user photo">
                    </button>
                    
                </div>
            </div>
        </nav>
    </header>

</template>

<script setup>
const props = defineProps({
  usdToVesRate: {
    type: Number,
    default: 0
  }
});
</script>


<style>

</style>