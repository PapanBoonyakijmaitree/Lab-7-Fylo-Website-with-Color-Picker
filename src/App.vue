<script setup>
import NavBar from './components/NavBar.vue';
import Hero from './components/Hero.vue';
import Features from './components/Features.vue';
import Productive from './components/Productive.vue';
import FAQ from './components/FAQ.vue';
import Testimonial from './components/Testimonial.vue';
import EarlyAccess from './components/EarlyAccess.vue';
import Footer from './components/Footer.vue';
</script>

<template>
  <div class="min-h-screen bg-white dark:bg-darkBlue text-darkBlue-03 dark:text-white font-opensans transition-colors duration-300 overflow-x-hidden">
    <NavBar class="relative z-50" />
    
    <main>
      <div class="pt-20 md:pt-10">
        <Hero />
      </div>
      <Features />
      <Productive />
      <FAQ />
      <Testimonial />
      <div class="relative z-10">
        <EarlyAccess />
      </div>
    </main>
    <Footer />
  </div>
</template>