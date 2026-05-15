<script setup>
const featureList = [
    {
        icon: new URL('../assets/icon-access-anywhere.svg', import.meta.url).href,
        title: "Access your files anywhere",
        desc: "The ability to use a smartphone, tablet, or computer to access your account means your files follow you everywhere."
    },
    {
        icon: new URL('../assets/icon-security.svg', import.meta.url).href,
        title: "Security you can trust",
        desc: "2-factor authentication and user-controlled encryption are just a couple of the security features we allow."
    },
    {
        icon: new URL('../assets/icon-collaboration.svg', import.meta.url).href,
        title: "Real-time collaboration",
        desc: "Securely share files and folders with friends, family and colleagues for live collaboration."
    },
    {
        icon: new URL('../assets/icon-any-file.svg', import.meta.url).href,
        title: "Store any type of file",
        desc: "Whether you're sharing holidays photos or work documents, Fylo has you covered."
    }
];
</script>

<template>
    <section id="features" class="features-section">
        <div class="features-container">
            <div class="features-grid">
                <div v-for="feature in featureList" :key="feature.title" class="feature-card">
                    <div class="feature-icon-wrapper">
                        <img :src="feature.icon" :alt="feature.title" />
                    </div>
                    <h3 class="feature-title">{{ feature.title }}</h3>
                    <p class="feature-description opacity-80 font-opensans">{{ feature.desc }}</p>
                </div>
            </div>
        </div>
    </section>
</template>