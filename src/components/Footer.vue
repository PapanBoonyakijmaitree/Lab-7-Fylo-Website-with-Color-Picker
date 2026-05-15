<script setup>
const contactInfo = [
    { icon: new URL('../assets/icon-location.svg', import.meta.url).href, text: "123 Fylo Street, Cloud City, Digital World", alt: "location" },
    { icon: new URL('../assets/icon-phone.svg', import.meta.url).href, text: "+1-543-123-4567", alt: "phone" },
    { icon: new URL('../assets/icon-email.svg', import.meta.url).href, text: "example@fylo.com", alt: "email" }
];

const navLinks = [
    { title: "About Us", href: "#" },
    { title: "Jobs", href: "#" },
    { title: "Press", href: "#" },
    { title: "Blog", href: "#" }
];

const secondaryLinks = [
    { title: "Contact Us", href: "#" },
    { title: "Terms", href: "#" },
    { title: "Privacy", href: "#" }
];

const socialIcons = [
    { icon: new URL('../assets/facebook.svg', import.meta.url).href, alt: "facebook" },
    { icon: new URL('../assets/twitter.svg', import.meta.url).href, alt: "twitter" },
    { icon: new URL('../assets/instagram.svg', import.meta.url).href, alt: "instagram" }
];
</script>

<template>
    <footer class="bg-darkBlue-02 text-white pt-48 pb-12 px-6 font-opensans transition-colors duration-300">
        <div class="container mx-auto">

            <div class="grid grid-cols-1 md:grid-cols-4 gap-12 text-sm">

                <div class="space-y-6">
                    <div v-for="(item, index) in contactInfo" :key="index" class="flex items-start space-x-4">
                        <img :src="item.icon" :alt="item.alt" class="mt-1" />
                        <p :class="item.alt === 'location' ? 'max-w-[250px]' : ''">{{ item.text }}</p>
                    </div>
                </div>

                <ul class="space-y-4">
                    <li v-for="link in navLinks" :key="link.title">
                        <a :href="link.href" class="hover:text-accent-cyan hover:font-bold transition-all">{{ link.title
                            }}</a>
                    </li>
                </ul>

                <ul class="space-y-4">
                    <li v-for="link in secondaryLinks" :key="link.title">
                        <a :href="link.href" class="hover:text-accent-cyan hover:font-bold transition-all">{{ link.title
                            }}</a>
                    </li>
                </ul>

                <div class="flex justify-center md:justify-start space-x-4">
                    <div v-for="social in socialIcons" :key="social.alt"
                        class="border border-white rounded-full p-2 w-8 h-8 flex items-center justify-center hover:text-accent-cyan hover:border-accent-cyan cursor-pointer transition-colors group">
                        <img :src="social.icon" :alt="social.alt" class="w-4 group-hover:brightness-125" />
                    </div>
                </div>

            </div>
        </div>
    </footer>
</template>