<script setup>
import { ref } from 'vue'
import mobileHero from '../assets/mobile/image-hero.jpg'
import desktopHero from '../assets/desktop/image-hero.jpg'

const isMenuOpen = ref(false)

const navLinks = ['About', 'Careers', 'Events', 'Products', 'Support']
</script>

<template>
  <section
    :style="{
      '--mobile-hero': `url(${mobileHero})`,
      '--desktop-hero': `url(${desktopHero})`,
    }"
    class="bg-[image:var(--mobile-hero)] md:bg-[image:var(--desktop-hero)] bg-no-repeat bg-cover min-h-screen relative"
  >
    <div class="container max-w-6xl mx-auto px-6 py-12">
      <nav class="flex justify-between items-center font-bold text-white relative z-[60]">
        <img src="../assets/logo.svg" alt="loopstudio" class="w-36 md:w-auto" />

        <div class="hidden md:flex space-x-8 font-sans items-center">
          <div v-for="link in navLinks" :key="link" class="group cursor-pointer">
            <a href="#">{{ link }}</a>
            <div
              class="group-hover:border-b-2 group-hover:border-white mx-2 mt-1 transition-all"
            ></div>
          </div>
        </div>

        <button class="md:hidden" @click="isMenuOpen = !isMenuOpen" aria-label="Toggle Menu">
          <svg
            v-if="!isMenuOpen"
            xmlns="http://www.w3.org/2000/svg"
            class="w-8 h-8"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
          >
            <line x1="4" x2="20" y1="12" y2="12" />
            <line x1="4" x2="20" y1="6" y2="6" />
            <line x1="4" x2="20" y1="18" y2="18" />
          </svg>
          <svg
            v-else
            xmlns="http://www.w3.org/2000/svg"
            class="w-8 h-8"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
          >
            <path d="M18 6 6 18" />
            <path d="m6 6 12 12" />
          </svg>
        </button>
      </nav>

      <div class="max-w-xl mt-32 mb-32 p-6 pr-8 md:p-10 md:my-32 border-2 border-white">
        <h1 class="text-4xl md:text-7xl text-white uppercase font-light leading-tight">
          Impressive<br />
          Experiences<br />
          That Deliver
        </h1>
      </div>

      <div v-if="isMenuOpen" class="fixed inset-0 bg-black z-50 px-6 py-32 flex flex-col md:hidden">
        <div class="flex flex-col space-y-6 text-white uppercase text-2xl font-light font-sans">
          <a v-for="link in navLinks" :key="link" href="#" class="hover:underline w-fit">
            {{ link }}
          </a>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped></style>
