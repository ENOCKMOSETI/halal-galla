<script setup lang="ts">
const features = [
  {
    icon: `<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z" />`,
    title: 'Halal Certified',
    sub: '100% Shariah compliant',
  },
  {
    icon: `<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z" />`,
    title: 'Ethically Sourced',
    sub: 'Animals raised with care',
  },
  {
    icon: `<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4M7.835 4.697a3.42 3.42 0 001.946-.806 3.42 3.42 0 014.438 0 3.42 3.42 0 001.946.806 3.42 3.42 0 013.138 3.138 3.42 3.42 0 00.806 1.946 3.42 3.42 0 010 4.438 3.42 3.42 0 00-.806 1.946 3.42 3.42 0 01-3.138 3.138 3.42 3.42 0 00-1.946.806 3.42 3.42 0 01-4.438 0 3.42 3.42 0 00-1.946-.806 3.42 3.42 0 01-3.138-3.138 3.42 3.42 0 00-.806-1.946 3.42 3.42 0 010-4.438 3.42 3.42 0 00.806-1.946 3.42 3.42 0 013.138-3.138z" />`,
    title: 'Quality Assured',
    sub: 'Hygienic & premium standards',
  },
  {
    icon: `<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3.055 11H5a2 2 0 012 2v1a2 2 0 002 2 2 2 0 012 2v2.945M8 3.935V5.5A2.5 2.5 0 0010.5 8h.5a2 2 0 012 2 2 2 0 104 0 2 2 0 012-2h1.064M15 20.488V18a2 2 0 012-2h3.064M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />`,
    title: 'Sustainable Approach',
    sub: 'We value every part, reduce waste',
  },
]
</script>

<template>
  <section class="bg-[#1a3a2a] py-16 lg:py-20">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
        <div>
          <div class="mb-6 w-32 h-32 sm:w-40 sm:h-40">
            <img alt="Halal Galla goat illustration" class="w-full h-full object-contain opacity-80"
              src="/galla-white.png" />
          </div>
          <p class="text-green-300 text-xs uppercase tracking-[0.2em] font-medium mb-3">About Halal Galla</p>
          <h2 class="text-3xl sm:text-4xl font-bold text-white leading-tight mb-5">
            Respecting the Goat.<br />Honoring the Blessing.
          </h2>
          <p class="text-green-100/80 text-base leading-relaxed mb-8">
            At Halal Galla, we believe in using every part of the goat with gratitude and purpose. Our products are
            halal, ethically sourced, and handled with the highest standards of hygiene and care.
          </p>
          <a href="#"
            class="inline-flex items-center gap-2 border-2 border-white/40 text-white px-6 py-3 rounded-md font-semibold hover:bg-white hover:text-[#1a3a2a] transition-colors text-sm">
            Learn More About Us
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" />
            </svg>
          </a>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
          <div v-for="feat in features" :key="feat.title" class="flex items-start gap-4">
            <div
              class="w-11 h-11 rounded-full bg-white/10 flex items-center justify-center flex-shrink-0 border border-white/20">
              <svg class="w-5 h-5 text-green-300" fill="none" stroke="currentColor" viewBox="0 0 24 24"
                v-html="feat.icon"></svg>
            </div>
            <div>
              <div class="font-bold text-white text-sm">{{ feat.title }}</div>
              <div class="text-green-100/70 text-xs mt-0.5">{{ feat.sub }}</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
