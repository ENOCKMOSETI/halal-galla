<script setup lang="ts">
import { ref } from 'vue'
const email = ref('')
</script>

<template>
  <section class="relative bg-[#f5f0e8] py-14 overflow-hidden">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-8 items-center">
        <div class="hidden lg:block">
          <div class="w-72 h-56">
            <img alt="Goats" class="w-full h-full object-contain" src="/galla.jpg" />
          </div>
        </div>

        <div>
          <h2 class="text-2xl sm:text-3xl font-bold text-[#1a3a2a] mb-2">Stay Connected</h2>
          <p class="text-gray-600 mb-6 text-sm sm:text-base">
            Get updates on new products, offers and more from Halal Galla.
          </p>
          <form class="flex flex-col sm:flex-row gap-3" @submit.prevent>
            <input v-model="email" type="email" placeholder="Enter your email"
              class="flex-1 px-4 py-3 rounded-md border border-gray-200 bg-white text-sm focus:outline-none focus:ring-2 focus:ring-[#1a3a2a]/30" />
            <button type="submit"
              class="bg-[#1a3a2a] text-white px-6 py-3 rounded-md font-semibold flex items-center justify-center gap-2 hover:bg-[#2a5040] transition-colors text-sm flex-shrink-0">
              Subscribe
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                  d="M12 19l9 2-9-18-9 18 9-2zm0 0v-8" />
              </svg>
            </button>
          </form>
        </div>
      </div>
    </div>
  </section>
</template>
