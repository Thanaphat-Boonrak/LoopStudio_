<script setup>
import { ref } from 'vue'
const creations = ref([
    {
        title: 'Deep Earth',
        desktopImg: new URL('../assets/desktop/image-deep-earth.jpg', import.meta.url).href,
        mobileImg: new URL('../assets/mobile/image-deep-earth.jpg', import.meta.url).href
    },
    {
        title: 'Night Arcade',
        desktopImg: new URL('../assets/desktop/image-night-arcade.jpg', import.meta.url).href,
        mobileImg: new URL('../assets/mobile/image-night-arcade.jpg', import.meta.url).href
    },
    {
        title: 'Soccer Team VR',
        desktopImg: new URL('../assets/desktop/image-soccer-team.jpg', import.meta.url).href,
        mobileImg: new URL('../assets/mobile/image-soccer-team.jpg', import.meta.url).href
    },
    {
        title: 'The Grid',
        desktopImg: new URL('../assets/desktop/image-grid.jpg', import.meta.url).href,
        mobileImg: new URL('../assets/mobile/image-grid.jpg', import.meta.url).href
    },
    {
        title: 'From Up Above VR',
        desktopImg: new URL('../assets/desktop/image-from-above.jpg', import.meta.url).href,
        mobileImg: new URL('../assets/mobile/image-from-above.jpg', import.meta.url).href
    },
    {
        title: 'Pocket Borealis',
        desktopImg: new URL('../assets/desktop/image-pocket-borealis.jpg', import.meta.url).href,
        mobileImg: new URL('../assets/mobile/image-pocket-borealis.jpg', import.meta.url).href
    },
    {
        title: 'The Curiosity',
        desktopImg: new URL('../assets/desktop/image-curiosity.jpg', import.meta.url).href,
        mobileImg: new URL('../assets/mobile/image-curiosity.jpg', import.meta.url).href
    },
    {
        title: 'Make It Fisheye',
        desktopImg: new URL('../assets/desktop/image-fisheye.jpg', import.meta.url).href,
        mobileImg: new URL('../assets/mobile/image-fisheye.jpg', import.meta.url).href
    }
])
</script>

<template>
    <section>
        <div class="container mx-auto max-w-6xl my-32 px-6 md:px-0 text-gray-900">

            <div class="flex flex-col md:flex-row justify-center md:justify-between items-center mb-10 md:mb-16">

                <h2 class="text-4xl md:text-5xl uppercase text-center md:text-left mb-6 md:mb-0">
                    Our Creations
                </h2>

                <button
                    class="hidden md:block px-10 py-2 font-bold tracking-widest uppercase border-2 border-black hover:bg-black hover:text-white transition-colors duration-200">
                    See All
                </button>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-4 gap-6 md:gap-8">

                <div v-for="(item, index) in creations" :key="index"
                    class="relative overflow-hidden group cursor-pointer">
                    <img :src="item.desktopImg" :alt="item.title"
                        class="hidden md:block w-full transition-transform duration-200 group-hover:scale-110" />
                    <img :src="item.mobileImg" :alt="item.title" class="w-full md:hidden" />

                    <div
                        class="absolute inset-0 bg-linear-to-b from-transparent to-gray-900/80 transition-colors duration-200 group-hover:from-white/10 group-hover:to-white/10">
                    </div>

                    <h5
                        class="absolute bottom-4 md:bottom-8 px-6 md:px-10 w-52 text-2xl text-white uppercase transition-all duration-200 origin-left">
                        {{ item.title }}
                    </h5>
                </div>
            </div>

            <div class="flex justify-center mt-8 md:hidden">
                <button
                    class="w-full px-10 py-2 font-bold tracking-widest uppercase border-2 border-black hover:bg-black hover:text-white transition-colors duration-200">
                    See All
                </button>
            </div>

        </div>
    </section>
</template>