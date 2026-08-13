<script setup lang="ts">
import { ref } from 'vue'

const menuOpen = ref(false)

const navLinks = [
  { label: 'Home', active: true },
  { label: 'Shop', hasDropdown: true },
  { label: 'Categories', hasDropdown: true },
  { label: 'About Us' },
  { label: 'Halal Promise' },
  { label: 'Blog' },
  { label: 'Contact' },
]
</script>

<template>
  <nav class="bg-white border-b border-gray-100 sticky top-0 z-50 shadow-sm">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-16">
        <!-- Logo -->
        <div class="flex items-center gap-3 flex-shrink-0">
          <div class="w-10 h-10 bg-[#1a3a2a] flex items-center justify-center overflow-hidden">
            <img alt="Halal Galla logo" class="w-full h-full object-cover" src="/galla-logo.jpg" />
          </div>
          <div class="leading-tight">
            <div class="font-bold text-[#1a3a2a] text-base tracking-wide uppercase">Halal Galla</div>
          </div>
        </div>

        <!-- Desktop nav -->
        <ul class="hidden lg:flex items-center gap-6 text-sm font-medium text-gray-700">
          <li v-for="link in navLinks" :key="link.label"
            class="flex items-center gap-0.5 cursor-pointer hover:text-[#1a3a2a] transition-colors"
            :class="link.active ? 'text-[#1a3a2a] border-b-2 border-[#1a3a2a] pb-0.5' : ''">
            {{ link.label }}
            <svg v-if="link.hasDropdown" class="w-3 h-3 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
            </svg>
          </li>
        </ul>

        <!-- Icons -->
        <div class="hidden lg:flex items-center gap-4 text-gray-600">
          <button class="hover:text-[#1a3a2a] transition-colors" aria-label="Search">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
            </svg>
          </button>
          <button class="hover:text-[#1a3a2a] transition-colors" aria-label="Account">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z" />
            </svg>
          </button>
          <button class="relative hover:text-[#1a3a2a] transition-colors" aria-label="Cart">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z" />
            </svg>
            <span
              class="absolute -top-2 -right-2 bg-[#1a3a2a] text-white text-[10px] rounded-full w-4 h-4 flex items-center justify-center">0</span>
          </button>
        </div>

        <!-- Hamburger -->
        <button class="lg:hidden p-2 rounded-md text-gray-600 hover:text-[#1a3a2a] hover:bg-gray-100 transition-colors"
          @click="menuOpen = !menuOpen" aria-label="Toggle menu">
          <svg v-if="!menuOpen" class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
          <svg v-else class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>

      <!-- Mobile menu -->
      <div v-if="menuOpen" class="lg:hidden border-t border-gray-100 py-3">
        <ul class="flex flex-col gap-1">
          <li v-for="link in navLinks" :key="link.label"
            class="px-2 py-2.5 rounded-md text-sm font-medium text-gray-700 hover:bg-gray-50 hover:text-[#1a3a2a] cursor-pointer transition-colors flex items-center justify-between"
            :class="link.active ? 'text-[#1a3a2a] bg-green-50' : ''">
            {{ link.label }}
            <svg v-if="link.hasDropdown" class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" />
            </svg>
          </li>
        </ul>
        <div class="flex items-center gap-4 mt-3 pt-3 border-t border-gray-100 px-2 text-gray-600">
          <button aria-label="Search"><svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
            </svg></button>
          <button aria-label="Account"><svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z" />
            </svg></button>
          <button class="relative" aria-label="Cart"><svg class="w-5 h-5" fill="none" stroke="currentColor"
              viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z" />
            </svg><span
              class="absolute -top-2 -right-2 bg-[#1a3a2a] text-white text-[10px] rounded-full w-4 h-4 flex items-center justify-center">0</span></button>
        </div>
      </div>
    </div>
  </nav>
</template>
