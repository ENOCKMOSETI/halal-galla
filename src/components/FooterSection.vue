<script setup lang="ts">
import {
  PhFacebookLogo,
  PhInstagramLogo,
  PhWhatsappLogo,
  PhYoutubeLogo,
  PhEnvelope,
  PhPhone,
  PhClock,
} from '@phosphor-icons/vue'

const quickLinks = ['Home', 'Shop', 'About Us', 'Halal Promise', 'Blog', 'Contact Us']
const customerService = ['FAQs', 'Shipping & Delivery', 'Returns & Refunds', 'Terms & Conditions', 'Privacy Policy']
const categories = ['Goat Meat', 'Goat Milk', 'Dairy Products', 'Goat Hides', 'Horns', 'Bones & More']

const socials = [
  { name: 'facebook', icon: PhFacebookLogo, href: '#' },
  { name: 'instagram', icon: PhInstagramLogo, href: '#' },
  { name: 'whatsapp', icon: PhWhatsappLogo, href: '#' },
  { name: 'youtube', icon: PhYoutubeLogo, href: '#' },
]

const contactInfo = [
  { icon: PhEnvelope, text: 'info@halalgalla.com' },
  { icon: PhPhone, text: '+254 742 333-808' },
  { icon: PhClock, text: 'Mon – Sat: 9AM – 6PM' },
]

const paymentMethods = [
  { name: 'Visa', src: '/payments/visa.png' },
  { name: 'Mastercard', src: '/payments/mastercard.png' },
  { name: 'PayPal', src: '/payments/pp.png' },
  { name: 'M-Pesa', src: '/payments/mpesa.png' },
]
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
            <a v-for="social in socials" :key="social.name" :href="social.href" :aria-label="social.name"
              class="w-8 h-8 rounded-full bg-white/10 flex items-center justify-center hover:bg-white/20 transition-colors text-white/70 hover:text-white">
              <component :is="social.icon" :size="16" weight="fill" />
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
          <div v-for="item in contactInfo" :key="item.text" class="flex items-center gap-2">
            <component :is="item.icon" :size="16" weight="regular" class="text-green-400 shrink-0" />
            {{ item.text }}
          </div>
        </div>
      </div>
      <div class="border-t border-white/10 pt-6 flex flex-col sm:flex-row items-center justify-between gap-4">
        <p class="text-white/40 text-xs">© 2026 Halal Galla. All rights reserved.</p>
        <div class="flex items-center gap-3">
          <div v-for="card in paymentMethods" :key="card.name"
            class="bg-white rounded px-2 py-1.5 h-7 flex items-center justify-center">
            <img :src="card.src" :alt="card.name" class="h-4 w-auto object-contain" />
          </div>
        </div>
      </div>
    </div>
  </footer>
</template>
