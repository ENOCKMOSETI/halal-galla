<script setup lang="ts">
const quickLinks = ['Home', 'Shop', 'About Us', 'Halal Promise', 'Blog', 'Contact Us']
const customerService = ['FAQs', 'Shipping & Delivery', 'Returns & Refunds', 'Terms & Conditions', 'Privacy Policy']
const categories = ['Goat Meat', 'Goat Milk', 'Dairy Products', 'Goat Hides', 'Horns', 'Bones & More']
</script>

<template>
  <footer class="bg-[#0f2318] text-white pt-14 pb-6">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-10 mb-10">
        <div>
          <div class="flex items-center gap-3 mb-4">
            <div
              class="w-9 h-9 rounded-full bg-white/10 flex items-center justify-center overflow-hidden border border-white/20">
              <img alt="Halal Galla logo" class="w-full h-full object-cover" src="/galla-logo.jpg" />
            </div>
            <div>
              <div class="font-bold text-white text-sm uppercase tracking-wide">Halal Galla</div>
            </div>
          </div>
          <p class="text-white/60 text-xs leading-relaxed mb-4">
            Your one-stop destination for everything goat. 100% Halal. 100% Trusted.
          </p>
          <div class="flex items-center gap-3">
            <a v-for="social in ['facebook', 'instagram', 'whatsapp', 'youtube']" :key="social" href="#"
              :aria-label="social"
              class="w-8 h-8 rounded-full bg-white/10 flex items-center justify-center hover:bg-white/20 transition-colors text-xs font-bold text-white/70">
              {{ social.charAt(0).toUpperCase() }}
            </a>
          </div>
        </div>

        <div>
          <h4 class="font-bold text-white text-sm uppercase tracking-wider mb-4">Quick Links</h4>
          <ul class="space-y-2">
            <li v-for="link in quickLinks" :key="link">
              <a href="#" class="text-white/60 text-xs hover:text-white transition-colors">{{ link }}</a>
            </li>
          </ul>
        </div>

        <div>
          <h4 class="font-bold text-white text-sm uppercase tracking-wider mb-4">Customer Service</h4>
          <ul class="space-y-2">
            <li v-for="link in customerService" :key="link">
              <a href="#" class="text-white/60 text-xs hover:text-white transition-colors">{{ link }}</a>
            </li>
          </ul>
        </div>
        <div>
          <h4 class="font-bold text-white text-sm uppercase tracking-wider mb-4">Categories</h4>
          <ul class="space-y-2 mb-6">
            <li v-for="cat in categories" :key="cat">
              <a href="#" class="text-white/60 text-xs hover:text-white transition-colors">{{ cat }}</a>
            </li>
          </ul>
        </div>
      </div>
      <div class="border-t border-white/10 pt-8 mb-8">
        <h4 class="font-bold text-white text-sm uppercase tracking-wider mb-4">Need Help?</h4>
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 text-xs text-white/60">
          <div class="flex items-center gap-2">
            <svg class="w-4 h-4 text-green-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
            </svg>
            info@halalgala.com
          </div>
          <div class="flex items-center gap-2">
            <svg class="w-4 h-4 text-green-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
            </svg>
            +254 742 333-808
          </div>
          <div class="flex items-center gap-2">
            <svg class="w-4 h-4 text-green-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
            </svg>
            Mon – Sat: 9AM – 6PM
          </div>
        </div>
      </div>
      <div class="border-t border-white/10 pt-6 flex flex-col sm:flex-row items-center justify-between gap-4">
        <p class="text-white/40 text-xs">© 2026 Halal Gala. All rights reserved.</p>
        <div class="flex items-center gap-2">
          <div v-for="card in ['VISA', 'MC', 'PP', 'MP']" :key="card"
            class="bg-white rounded px-2 py-1 text-[10px] font-bold text-gray-800 tracking-wide">
            {{ card }}
          </div>
        </div>
      </div>
    </div>
  </footer>
</template>
