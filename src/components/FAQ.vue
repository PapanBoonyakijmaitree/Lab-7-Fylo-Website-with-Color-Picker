<script setup>
import { ref } from 'vue';

const faqs = ref([
  {
    q: "How does Fylo work?",
    a: "Fylo stores all your most important files in one secure location. Access them whenever you need, share and collaborate with friends.",
    isOpen: false
  },
  {
    q: "Is Fylo free to use?",
    a: "Yes, we offer a generous free tier for everyone to get started.",
    isOpen: false
  },
  {
    q: "How secure is my data?",
    a: "We use end-to-end encryption to ensure that only you can access your files.",
    isOpen: false
  }
]);

const toggleFAQ = (index) => {
  faqs.value[index].isOpen = !faqs.value[index].isOpen;
};
</script>

<template>
  <section id="faq" class="py-24 bg-gray-50 dark:bg-darkBlue-01">
    <div class="container mx-auto px-6 max-w-3xl">
      <h2 class="text-3xl font-bold mb-10 text-center font-sans">Frequently Asked Questions</h2>

      <div class="space-y-4">
        <div v-for="(item, index) in faqs" :key="index" class="border-b border-gray-300 dark:border-darkBlue-03 pb-4">
          <button @click="toggleFAQ(index)"
            class="flex justify-between items-center w-full py-4 text-left font-bold focus:outline-none hover:text-accent-cyan transition-colors"
            :aria-expanded="item.isOpen">
            <span>{{ item.q }}</span>
            <span class="text-accent-cyan text-2xl">{{ item.isOpen ? '−' : '+' }}</span>
          </button>

          <div v-if="item.isOpen" class="pb-4 font-opensans opacity-80 leading-relaxed">
            {{ item.a }}
          </div>
        </div>
      </div>
    </div>
  </section>
</template>