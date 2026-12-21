
<script setup>
import { books } from '../data/books.js'
</script>

<template>
  <section id="books" class="py-16 px-4 sm:px-6 lg:px-8 bg-gray-50">
    <div class="max-w-7xl mx-auto">

      <!-- Section Heading -->
      <div class="text-center mb-10">
        <h2 class="text-3xl sm:text-4xl font-bold text-gray-800">
          Discover Our Books
        </h2>

        <p class="text-gray-500 mt-3">
          Explore our collection of amazing books.
        </p>
      </div>

      <!-- Book Count -->
      <div class="mb-6 flex justify-between items-center">
        <h3 class="text-xl font-semibold text-gray-800">
          Book Collection
        </h3>

        <p class="text-sm text-gray-500">
          Total Books: {{ books.length }}
        </p>
      </div>

      <!-- Dynamic Book Cards -->
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">

        <div
          v-for="book in books"
          :key="book.id"
          class="bg-white rounded-xl shadow-sm hover:shadow-lg transition duration-300 overflow-hidden"
        >

          <!-- Book Image -->
          <div class="h-64 bg-gray-100 flex items-center justify-center">
            <img
              :src="book.image"
              :alt="book.title"
              class="h-full w-full object-contain p-4"
            />
          </div>

          <!-- Book Information -->
          <div class="p-5">
            <span class="text-xs font-medium text-blue-600 bg-blue-50 px-3 py-1 rounded-full">
              {{ book.category }}
            </span>

            <h3 class="text-lg font-bold text-gray-800 mt-4">
              {{ book.title }}
            </h3>

            <p class="text-sm text-gray-500 mt-2">
              By {{ book.author }}
            </p>

            <div class="flex justify-between items-center mt-5">
              <p class="text-lg font-bold text-green-600">
                ${{ book.price.toFixed(2) }}
              </p>

              <button
                class="bg-gray-800 text-white px-4 py-2 rounded-lg text-sm hover:bg-blue-600 transition"
              >
                View Details
              </button>
            </div>
          </div>

        </div>

      </div>

      <!-- Empty State -->
      <div v-if="books.length === 0" class="text-center py-12">
        <p class="text-gray-500">No books available.</p>
      </div>

    </div>
  </section>
</template>
