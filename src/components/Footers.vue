<script setup>

const navLinks = ['About', 'Careers', 'Events', 'Products', 'Support']
const socialIcons = [
  { name: 'facebook', url: '#', width: 'w-6' },
  { name: 'twitter', url: '#', width: 'w-6' },
  { name: 'pinterest', url: '#', width: 'w-6' },
  { name: 'instagram', url: '#', width: 'w-6' }
]

const getIconUrl = (name) => {
  return new URL(`../assets/icon-${name}.svg`, import.meta.url).href
}
</script>

<template>
  <footer class="bg-black py-14">
    <div class="container mx-auto max-w-6xl px-6 flex flex-col md:flex-row justify-between items-center space-y-10 md:space-y-0">
      
      <div class="flex flex-col items-center md:items-start gap-8">
        <img src="../assets/logo.svg" alt="Loopstudios" class="w-36" />
        
        <nav class="flex flex-col md:flex-row items-center gap-6 md:gap-8 text-white font-sans">
          <div v-for="link in navLinks" :key="link" class="group cursor-pointer">
            <a href="#" class="text-lg md:text-base">{{ link }}</a>
            <div class="h-[2px] w-0 bg-white mx-auto mt-1 transition-all duration-300 group-hover:w-1/2 md:group-hover:w-full"></div>
          </div>
        </nav>
      </div>

      <div class="flex flex-col items-center md:items-end gap-6">
        <div class="flex items-center gap-4">
          <a v-for="social in socialIcons" 
             :key="social.name" 
             :href="social.url" 
             class="group flex flex-col items-center gap-2">
            <img :src="getIconUrl(social.name)" :alt="social.name" :class="social.width" />
            <div class="h-[2px] w-0 bg-white transition-all duration-300 group-hover:w-full"></div>
          </a>
        </div>

        <p class="text-gray-500 font-sans text-sm tracking-tight">
          © 2022 Loopstudios. All Rights Reserved
        </p>
      </div>

    </div>
  </footer>
</template>