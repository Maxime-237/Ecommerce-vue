<template>
  <section class="py-12 scroll-mt-20 bg-gray-50" id="products">

    <main class="container mx-auto px-4">
        <header class="flex justify-between items-center mb-8">

            <h2 class="md:text-3xl text-2xl font-bold text-amber-900">
                Featured Products
            </h2>

            <nav class="flex space-x-4" aria-label="product carousel controls">
                <button @click="prevSlide" class="p-2 rounded-full bg-white shadow-md hover:bg-pink-100 text-pink-600 transition-colors" aria-label="Previous Slide">
                    <Icon icon="line-md:arrow-small-left" width="24" height="24" />
                </button>

                <button @click="nextSlide" class="p-2 rounded-full bg-white shadow-md hover:bg-pink-100 text-pink-600 transition-colors" aria-label="Next Slide">
                    <Icon icon="line-md:arrow-small-right" width="24" height="24" />
                </button>
            </nav>
        </header>

        <section class="relative overflow-hidden">
            <ul class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6">
                <li v-for="product in visibleProducts" :key="product.id"
                    class="bg-white rounded-lg shadow-md overflow-hidden transition-all duration-300 hover:scale-105"
                >
                    <article>
                        <figure class="relative">
                            <img :src="product.image" :alt="product.name" class="w-full h-64 object-cover" />

                            <figcaption v-if="product.discount > 0" class="absolute top-3 right-3 bg-red-500 text-white text-xs font-bold px-2 py-1 rounded-full">
                            -{{ product.discount }}%
                            </figcaption>

                            <button class="absolute top-3 left-3 p-2 bg-white rounded-full shadow-md hover:bg-pink-100 text-gray-700" aria-label="Add to Wishlist">
                                <Icon icon="line-md:heart" width="18" height="18" />
                            </button>
                        </figure>

                        <section class="p-4">
                            <div class="flex items-center mb-2">

                                <Icon v-for="i in 5" :key="i" icon="line-md:star-alt-filled" width="16" height="16" :class="i <= Math.floor(product.rating) ? 'text-yellow-400' : 'text-gray-300'" />
                                <span class="text-sm text-gray-500 ml-1">{{ product.rating }}</span>
                            </div>

                            <h3 class="text-lg font-semibold text-gray-800 mb-1">{{ product.name }}</h3>

                            <footer class="flex items-center justify-between">
                                <div>
                                    <span class="text-lg font-bold text-pink-600">
                                        ${{ (product.price * (1-product.discount/100)).toFixed(2) }}
                                    </span>

                                    <span v-if="product.discount > 0" class="text-sm text-gray-500 line-through ml-2">
                                        ${{ product.price.toFixed(2) }}
                                    </span>
                                </div>
                                <button class="p-2 bg-pink-950 rounded-full text-white hover:bg-pink-700 transition-colors" aria-label="Addt Cart">
                                    <Icon icon="icon-park-solid:shopping" width="18" height="18" />
                                </button>
                            </footer>
                        </section>
                       
                    </article>
                </li>
            </ul>
        </section>
        <nav class="flex justify-center mt-6 space-x-2" aria-label="Carousel Pagination">
            <button v-for="index in totalSlides" :key="index" @click="currentSlide = index-1"
                :class="['w-3 h-3 rounded-full', currentSlide === index - 1 ? 'bg-pink-950' : 'bg-gray-400']" />
        </nav>
    </main>
  </section>

</template>

<script setup>
import { Icon } from '@iconify/vue';
import { computed, onBeforeUnmount, onMounted, ref } from 'vue';
import CHAUSSURE from '../assets/CHAUSSURE.png';
import ENSEMBLE5 from '../assets/ENSEMBLE5.png';
import ENSEMBLE3 from '../assets/ENSEMBLE3.png';
import CHAUSSURE2 from '../assets/CHAUSSURE2.png';
import CHAUSSURE10 from '../assets/CHAUSSURE10.png';
import ENSEMBLE7 from '../assets/ENSEMBLE7.png';
import PULL3 from '../assets/PULL3.png';
import SHORT3 from '../assets/SHORT3.png';
import CHAUSSURE4 from '../assets/CHAUSSURE4.png';
import TSHIRT from '../assets/T-SHIRT.png';
import ENSEMBLE9 from '../assets/ENSEMBLE9.png';

const currentSlide = ref(0);
const productsPerPage = ref(4);

const products = [
    { id: 1, name: 'Shoes', price: 199.99, rating: 4.7, image: CHAUSSURE, discount: 20 },
    { id: 2, name: 'Outfit', price: 99.99, rating: 4.5, image: ENSEMBLE5, discount: 15 },
    { id: 3, name: 'Outfit', price: 99.99, rating: 4.5, image: ENSEMBLE3, discount: 10 },
    { id: 4, name: 'Shoes', price: 199.99, rating: 4.5, image: CHAUSSURE2, discount: 5 },
    { id: 5, name: 'Shoes', price: 199.99, rating: 4.5, image: CHAUSSURE10, discount: 5 },
    { id: 6, name: 'Outfit', price: 99.99, rating: 4.7, image: ENSEMBLE7, discount: 10 },
    { id: 7, name: 'Pull', price: 100.99, rating: 4.4, image: PULL3, discount: 0 },
    { id: 8, name: 'Short', price: 79.99, rating: 4.5, image: SHORT3, discount: 10 },
    { id: 9, name: 'Shoes', price: 199.99, rating: 4.5, image: CHAUSSURE4, discount: 5 },
    { id: 10, name: 'T-Shirt', price: 79.99, rating: 4.2, image: TSHIRT, discount: 20 },
    { id: 11, name: 'Shoes', price: 199.99, rating: 4.5, image: CHAUSSURE4, discount: 5 },
    { id: 12, name: 'Outfit', price: 99.99, rating: 4.5, image: ENSEMBLE9, discount: 15 }
    
]

const totalSlides = computed(() => Math.ceil(products.length / productsPerPage.value));

const visibleProducts = computed(() => {
    const start = currentSlide.value * productsPerPage.value;
    return products.slice(start, start + productsPerPage.value);
});

const nextSlide = () => {
    currentSlide.value = currentSlide.value === totalSlides.value - 1 ? 0 : currentSlide.value + 1;
}

const prevSlide = () => {
    currentSlide.value = currentSlide.value === totalSlides.value - 1 ? 0 : currentSlide.value - 1;
}

const handleResiZe = () => {
    if (window.innerWidth < 640) {
        productsPerPage.value = 1;
    } else if(window.innerWidth < 768){
        productsPerPage.value = 2;
    } else if (window.innerWidth < 1024) {
        productsPerPage.value = 3
    } else {
        productsPerPage.value = 4
    }
}
onMounted(() => {
    handleResiZe();
    window.addEventListener('resize', handleResiZe);

})

onBeforeUnmount(() => {
    window.removeEventListener('resize', handleResiZe)
})

</script>

