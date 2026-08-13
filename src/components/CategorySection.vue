<script setup lang="ts">
const categories = [
  { name: 'Goat Meat', desc: 'Fresh, halal goat meat cuts delivered to your doorstep.', image: "/galla-meat.jpeg" },
  { name: 'Goat Milk', desc: 'Nutritious, natural, and wholesome goat milk.', image: "/galla-milk.jpg" },
  { name: 'Dairy Products', desc: 'Cheese, yogurt, ghee and more from pure goat milk.', image: "/galla-cheese.jpeg" },
  { name: 'Goat Hides', desc: 'High-quality hides perfect for leather and craft.', image: "/galla-hide.jpeg" },
  { name: 'Horns', desc: 'Natural goat horns for decor, craft & industrial use.', image: "/galla-horn.jpg" },
  { name: 'Bones & More', desc: 'Bones, organs and other goat products for various needs.', image: "/galla-bones.jpeg" },
]
</script>

<template>
  <section class="bg-[#fafaf7] py-16 lg:py-20">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center mb-10">
        <p class="text-xs uppercase tracking-[0.2em] text-gray-500 font-medium mb-2">Shop by Category</p>
        <h2 class="text-3xl sm:text-4xl font-bold text-[#1a3a2a] mb-2">We Sell Everything Goat</h2>
        <div class="flex items-center justify-center gap-2 mt-3">
          <div class="h-px w-12 bg-[#1a3a2a]/30"></div>
          <svg class="w-5 h-5 text-[#1a3a2a]" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
              d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z" />
          </svg>
          <div class="h-px w-12 bg-[#1a3a2a]/30"></div>
        </div>
      </div>

      <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-4">
        <div v-for="cat in categories" :key="cat.name"
          class="group bg-white rounded-xl overflow-hidden shadow-sm hover:shadow-md transition-shadow cursor-pointer border border-gray-100">
          <div class="relative aspect-square overflow-hidden bg-gray-100">
            <img :alt="cat.name" :src="cat.image"
              class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" />
            <div class="absolute bottom-2 right-2 w-7 h-7 rounded-full bg-[#1a3a2a] flex items-center justify-center">
              <svg class="w-3.5 h-3.5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                  d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z" />
              </svg>
            </div>
          </div>

          <div class="p-3">
            <h3 class="font-bold text-[#1a3a2a] text-sm mb-1">{{ cat.name }}</h3>
            <p class="text-xs text-gray-500 leading-relaxed mb-2 hidden sm:block">{{ cat.desc }}</p>
            <a href="#" class="text-xs text-[#1a3a2a] font-semibold flex items-center gap-1 hover:gap-2 transition-all">
              Shop Now
              <svg class="w-3 h-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" />
              </svg>
            </a>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
