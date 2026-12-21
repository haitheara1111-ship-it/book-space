
<script setup>
import { ref } from 'vue'

const isMenuOpen = ref(false)

const navLinks = [
  { name: 'Home', href: '#home' },
  { name: 'Books', href: '#books' },
  { name: 'About Us', href: '#about' },
  { name: 'Contact', href: '#contact' },
]
</script>

<template>
  <header class="sticky top-0 z-50 w-full bg-white/95 backdrop-blur border-b border-gray-100">
    <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-4 flex items-center justify-between">

      <a href="#home" class="flex items-center gap-2">
        <div class="bg-amber-700 text-white p-2 rounded-lg">
          <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24"
            viewBox="0 0 24 24" fill="none" stroke="currentColor"
            stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M12 7v14"/>
            <path d="M3 18V5a2 2 0 0 1 2-2h4a3 3 0 0 1 3 3 3 3 0 0 1 3-3h4a2 2 0 0 1 2 2v13a1 1 0 0 1-1 1h-5a3 3 0 0 0-3 3 3 3 0 0 0-3-3H4a1 1 0 0 1-1-1Z"/>
          </svg>
        </div>

        <span class="text-xl sm:text-2xl font-bold text-gray-900">
          Book<span class="text-amber-700">Space</span>
        </span>
      </a>

      <div class="hidden md:flex items-center gap-6 lg:gap-8">
        <a v-for="link in navLinks" :key="link.name"
          :href="link.href"
          class="text-gray-600 hover:text-amber-700 font-medium transition">
          {{ link.name }}
        </a>
      </div>

      <div class="hidden md:flex items-center gap-4">
        <button class="text-gray-700 hover:text-amber-700 font-medium">
          Search
        </button>

        <button class="bg-amber-700 text-white px-5 py-2.5 rounded-lg font-semibold hover:bg-amber-800 transition">
          Sign In
        </button>
      </div>

      <button
        @click="isMenuOpen = !isMenuOpen"
        class="md:hidden text-gray-800 text-2xl"
        aria-label="Toggle navigation"
        :aria-expanded="isMenuOpen"
      >
        {{ isMenuOpen ? '✕' : '☰' }}
      </button>
    </nav>

    <div v-if="isMenuOpen" class="md:hidden px-4 sm:px-6 pb-5 flex flex-col gap-4">
      <a v-for="link in navLinks" :key="link.name"
        :href="link.href"
        @click="isMenuOpen = false"
        class="text-gray-600 hover:text-amber-700 font-medium py-2">
        {{ link.name }}
      </a>

      <button class="bg-amber-700 text-white py-2.5 rounded-lg font-semibold">
        Sign In
      </button>
    </div>
  </header>
</template>
