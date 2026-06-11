<template>
  <section id="categories" class="py-16 scroll-mt-20 bg-white">

    <div class="container mx-auto px-4">
        <!-- Section Header -->

        <div class="text-center mb-12">
            <h2 class="text-3xl font-bold text-gray-950 mb-3">Explore Our Fragrance Collections</h2>
            <p class="text-lg text-gray-800 max-w-2xl mx-auto">
                Discover Vibe that match your personality
            </p>
        </div>

         <!-- Categories Grid -->
     <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
        <div v-for="(category,index) in categories" :key="index" 
            class="relative group overflow-hidden rounded-lg shadow-md hover:shadow-lg transition-shadow duration-300">

            <div class="h-64 overflow-hidden">
                <img :src="category.image" :alt="category.alt" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
            </div>

            <div class="absolute inset-0 bg-linear-to-t from-black/60 via-transparent to-transparent">
                <div class="absolute bottom-0 left-0 p-6">

                    <h3 class="text-xl font-semibold text-white">{{ category.title }}</h3>
                    <p class="text-gray-200 mt-1">{{ category.description }}</p>
                </div>
            </div>
        </div>
     </div>
    </div>

   
  </section>
</template>
                               
<script setup>
import CHAUSSURE3 from '../assets/CHAUSSURE3.png';
import ENSEMBLE6 from '../assets/ENSEMBLE6.png';
import PULL4 from '../assets/PULL4.png';
import CHAUSSURE9 from '../assets/CHAUSSURE9.png';
import CHAUSSURE7 from '../assets/CHAUSSURE7.png';
import PULL from '../assets/PULL.png';
import { ref } from 'vue';

const categories = ref([
    {image: CHAUSSURE3, title: 'Men\'s Collection', description: 'bold & masculine outfit', alt: 'bold & masculine outfit'},
    {image: ENSEMBLE6, title: 'Men\'s Collection', description: 'bold & masculine outfit', alt: 'bold & masculine outfit'},
    {image: PULL4, title: 'Men\'s Collection', description: 'bold & masculine outfit', alt: 'bold & masculine outfit'},
    {image: CHAUSSURE9, title: 'Men\'s Collection', description: 'bold & masculine outfit', alt: 'bold & masculine outfit'},
    {image: CHAUSSURE7, title: 'Unisex Collection', description: 'timeless & versatile outfit', alt: 'timeless & versatile outfit'},
    {image: PULL, title: 'Women\'s Collection', description: 'feminine & graceful outfit', alt: 'feminine & graceful outfit'}
])

</script>
