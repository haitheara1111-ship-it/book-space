
<script setup>
const exploreBooks = () => {
  document.getElementById('books')?.scrollIntoView({
    behavior: 'smooth'
  })
}
</script>

<template>
  <section id="home" class="bg-amber-50">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-14 sm:py-20 lg:py-28">
      <div class="grid grid-cols-1 md:grid-cols-2 gap-10 lg:gap-16 items-center">

        <div>
          <span class="inline-block bg-amber-100 text-amber-800 px-4 py-2 rounded-full text-sm font-semibold mb-6">
            Welcome to BookSpace
          </span>

          <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold text-gray-900 leading-tight mb-6">
            Discover Your Next
            <span class="text-amber-700">Favorite Book</span>
          </h1>

          <p class="text-gray-600 text-base sm:text-lg leading-relaxed mb-8">
            Explore a world of knowledge, imagination, and inspiration.
            Find your favorite books and enjoy every page of your journey
            with BookSpace.
          </p>

          <div class="flex flex-wrap gap-4">
            <button @click="exploreBooks"
              class="bg-amber-700 text-white px-7 py-3 rounded-lg font-semibold hover:bg-amber-800 transition">
              Explore Books
            </button>

            <a href="#about"
              class="border border-amber-700 text-amber-800 px-7 py-3 rounded-lg font-semibold hover:bg-amber-100 transition">
              Learn More
            </a>
          </div>

          <div class="grid grid-cols-3 gap-4 sm:gap-8 mt-12">
            <div>
              <h3 class="text-2xl font-bold text-gray-900">500+</h3>
              <p class="text-gray-500 text-xs sm:text-sm">Books Available</p>
            </div>

            <div>
              <h3 class="text-2xl font-bold text-gray-900">1K+</h3>
              <p class="text-gray-500 text-xs sm:text-sm">Happy Readers</p>
            </div>

            <div>
              <h3 class="text-2xl font-bold text-gray-900">50+</h3>
              <p class="text-gray-500 text-xs sm:text-sm">Categories</p>
            </div>
          </div>
        </div>

        <div class="relative mt-4 md:mt-0">
          <div class="absolute inset-0 bg-amber-200 rounded-3xl rotate-3"></div>

          <img
            src="https://images.unsplash.com/photo-1512820790803-83ca734da794?w=900"
            alt="Collection of books"
            class="relative w-full h-72 sm:h-96 lg:h-[420px] object-cover rounded-3xl shadow-xl"
          />

          <div class="absolute bottom-5 left-5 bg-white p-4 rounded-xl shadow-lg">
            <p class="text-gray-500 text-sm">Your next adventure</p>
            <h3 class="font-bold text-gray-900">Starts with a book.</h3>
          </div>
        </div>

      </div>
    </div>
  </section>
</template>
