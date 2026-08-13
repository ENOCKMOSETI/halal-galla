<script setup lang="ts"></script>

<template>
  <section class="relative bg-[#f5f0e8] overflow-hidden min-h-[480px] lg:min-h-[560px] flex items-center">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 w-full py-12 lg:py-0">
      <div class="grid grid-cols-1 lg:grid-cols-2 items-center gap-8">
        <div class="z-10 max-w-xl">
          <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold text-[#1a3a2a] leading-tight mb-5">
            Everything Goat.<br />
            Pure. Halal. Premium.
          </h1>
          <p class="text-gray-600 text-base sm:text-lg mb-8 leading-relaxed">
            From farm to table and beyond — we bring you the finest goat products, 100% Halal and sourced with care.
          </p>
          <div class="flex flex-wrap gap-3">
            <button
              class="bg-[#1a3a2a] text-white px-6 py-3 rounded-md font-semibold flex items-center gap-2 hover:bg-[#2a5040] transition-colors text-sm sm:text-base">
              Shop Now
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                  d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z" />
              </svg>
            </button>
            <button
              class="border-2 border-[#1a3a2a] text-[#1a3a2a] px-6 py-3 rounded-md font-semibold flex items-center gap-2 hover:bg-[#1a3a2a] hover:text-white transition-colors text-sm sm:text-base">
              Our Promise
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                  d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
              </svg>
            </button>
          </div>
        </div>
        <div class="relative flex justify-center lg:justify-end">
          <div
            class="w-full max-w-md lg:max-w-none lg:h-[480px] aspect-[4/3] lg:aspect-auto overflow-hidden rounded-2xl lg:rounded-none lg:absolute lg:right-0 lg:top-1/2 lg:-translate-y-1/2 lg:w-[55%]">
            <img src="/glanding.jpg" alt="Premium halal goat in a field" class="w-full h-full object-cover" />
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
