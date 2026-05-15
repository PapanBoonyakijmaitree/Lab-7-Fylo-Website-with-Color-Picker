<script setup>
const testimonials = [
    {
        name: "Satish Patel",
        role: "Founder & CEO, Huddle",
        quote: "Fylo has improved our team productivity by an order of magnitude. Since making the switch our team has become a well-oiled collaboration machine.",
        image: new URL('../assets/profile-1.jpg', import.meta.url).href
    },
    {
        name: "Bruce McKenzie",
        role: "Founder & CEO, Huddle",
        quote: "Fylo has improved our team productivity by an order of magnitude. Since making the switch our team has become a well-oiled collaboration machine.",
        image: new URL('../assets/profile-2.jpg', import.meta.url).href
    },
    {
        name: "Iva Boyd",
        role: "Founder & CEO, Huddle",
        quote: "Fylo has improved our team productivity by an order of magnitude. Since making the switch our team has become a well-oiled collaboration machine.",
        image: new URL('../assets/profile-3.jpg', import.meta.url).href
    }
];
</script>

<template>
    <section id="testimonials" class="py-32 bg-gray-50 dark:bg-darkBlue-01 relative">
        <div class="container mx-auto px-6 relative z-10">
            <img src="../assets/bg-quotes.png" alt="" class="absolute -top-8 left-8 w-10 opacity-50" />

            <div class="grid grid-cols-1 md:grid-cols-3 gap-10">
                <div v-for="card in testimonials" :key="card.name"
                    class="bg-white dark:bg-darkBlue-02 p-10 rounded-lg shadow-xl">
                    <p class="mb-6 font-opensans text-sm leading-relaxed italic">"{{ card.quote }}"</p>
                    <div class="flex items-center space-x-4">
                        <img :src="card.image" :alt="card.name" class="w-10 h-10 rounded-full" />
                        <div>
                            <h4 class="text-sm font-bold font-sans">{{ card.name }}</h4>
                            <p class="text-xs opacity-70">{{ card.role }}</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>
</template>