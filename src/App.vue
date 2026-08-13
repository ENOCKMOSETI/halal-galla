<script setup lang="ts">
import TopBar from '@/components/TopBar.vue'
import Navbar from '@/components/Navbar.vue'
import HeroSection from '@/components/HeroSection.vue'
import TrustBar from '@/components/TrustBar.vue'
import CategorySection from '@/components/CategorySection.vue'
import AboutSection from '@/components/AboutSection.vue'
import StatsBar from '@/components/StatsBar.vue'
import NewsletterSection from '@/components/NewsletterSection.vue'
import FooterSection from '@/components/FooterSection.vue'
</script>

<template>
  <div class="min-h-screen flex flex-col font-sans antialiased">
    <TopBar />
    <Navbar />
    <main class="flex-1">
      <HeroSection />
      <TrustBar />
      <CategorySection />
      <AboutSection />
      <StatsBar />
      <NewsletterSection />
    </main>
    <FooterSection />
  </div>
</template>
