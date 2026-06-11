<template>
  <footer class="bg-gray-950 text-gray-300 pt-2 pb-6">

    <div class="container mx-auto px-4">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8 mb-8">
           <div>
                 <h3 class="text-xl font-bold text-white mb-4">Vibe Haven</h3>
                <p class="mb-4">Your premier destination for luxury fragrances from around the world.</p>

                <div class="flex space-x-4">

                    <a v-for="(social,index) in socialLinks" :href="social.url" :key="index" class="text-gray-400 hover:text-white transition">
                        <Icon :icon="social.icon" class="w-5 h-5" />
                    </a>
                </div>
           </div>

           <!-- Quick Links -->
            <div>
                <h3 class="text-lg font-semibold text-white mb-4">Quick Links</h3>
                <ul class="space-y-2">
                    <li v-for="(link, index) in quickLinks" :key="index">
                        <a href="#" class="hover:text-white transition">{{ link}}</a>
                    </li>
                </ul>
            </div>

            <!-- Customer Service -->
             <div>
                <h3 class="text-lg font-semibold text-white mb-4">Customer Service</h3>
                <ul class="space-y-2">
                    <li v-for="(link, index) in customerService" :key="index">
                        <a href="#" class="hover:text-white transition">{{ link}}</a>
                    </li>
                </ul>
             </div>

             <!-- Newsletter -->
              <div>
                <h3 class="text-lg font-semibold text-white mb-4">Newsletter</h3>
                <p class="mb-4">Subscribe to get updates on new arrivals and special offers.</p>
                <form class="flex">

                    <input type="email" placeholder="Your email address" 
                        class="px-4 py-2 w-full rounded-l focus:outline-none text-gray-900" required>

                    <button type="submit" class="bg-pink-600 hover:bg-pink-700 text-white px-4 py-2 rounded-r transition">Subscribe</button>
                </form>

                <div class="mt-4 flex items-center">
                    <Icon icon="fa6-solid:envelope" class="w-5 h-5 mr-2" />
                    <span>Support@vibehaven.com</span>
                </div>
              </div>
        </div>
        
        <!-- Footer Bottom -->
         <div class="border-t border-gray-800 pt-6 flex flex-col md:flex-row justify-between items-center">
            <p>
                &copy; {{ new Date().getFullYear() }} Vibe Haven. All rights reserved.
            </p>

            <div class="flex space-x-6 mt-4 md:mt-0">
                <Icon v-for="(icon, index) in payementIcons" :key="index" :icon="icon" class="w-8 h-6" />
             
            </div>
         </div>
    </div>
  </footer>
</template>

<script setup>
import { Icon } from '@iconify/vue';
import { ref } from 'vue';


const quickLinks = ref(['Home', 'Shop', 'New Arrivals', 'Best Sellers', 'Gift Sets']);
const customerService = ref(['Contact Us', 'FAQs', 'Shipping policy', 'Returns & Exchanges', 'Privacy Policy']);
const payementIcons = ref(['logos:visa', 'logos:mastercard', 'logos:paypal', 'logos:american-express']);

const socialLinks = ref([
    { icon: 'fa-brands:instagram', url: '#' },
    { icon: 'fa-brands:whatsapp', url: '#' },
    { icon: 'fa-brands:telegram', url: '#' }
    
])

</script>
