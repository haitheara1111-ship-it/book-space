
<script setup>
import { ref, computed } from 'vue'
import { books } from '../data/books.js'

// TASK 6: Search and category filtering
const searchQuery = ref('')
const selectedCategory = ref('All Categories')

// Get available categories
const categories = computed(() => {
  return [
    'All Categories',
    ...new Set(books.map(book => book.category))
  ]
})

// Filter books by title, author, and category
const filteredBooks = computed(() => {
  return books.filter(book => {
    const search = searchQuery.value.toLowerCase().trim()

    const matchesSearch =
      book.title.toLowerCase().includes(search) ||
      book.author.toLowerCase().includes(search)

    const matchesCategory =
      selectedCategory.value === 'All Categories' ||
      book.category === selectedCategory.value

    return matchesSearch && matchesCategory
  })
})

// TASK 7: Shopping cart
const cart = ref([])

// Add a book to cart
const addToCart = (book) => {
  const existingBook = cart.value.find(
    item => item.id === book.id
  )

  if (existingBook) {
    existingBook.quantity++
  } else {
    cart.value.push({
      ...book,
      quantity: 1
    })
  }
}

// Increase book quantity
const increaseQuantity = (bookId) => {
  const book = cart.value.find(
    item => item.id === bookId
  )

  if (book) {
    book.quantity++
  }
}

// Decrease book quantity
const decreaseQuantity = (bookId) => {
  const book = cart.value.find(
    item => item.id === bookId
  )

  if (book && book.quantity > 1) {
    book.quantity--
  }
}

// Remove book from cart
const removeFromCart = (bookId) => {
  cart.value = cart.value.filter(
    item => item.id !== bookId
  )
}

// Calculate total number of books
const totalBooks = computed(() => {
  return cart.value.reduce(
    (total, book) => total + book.quantity,
    0
  )
})

// Calculate total price
const totalPrice = computed(() => {
  return cart.value.reduce(
    (total, book) => total + book.price * book.quantity,
    0
  )
})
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

      <!-- Search and Category Filter -->
      <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-8">

        <!-- Search Input -->
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-2">
            Search Books
          </label>

          <input
            v-model="searchQuery"
            type="text"
            placeholder="Search by title or author..."
            class="w-full border border-gray-300 rounded-lg px-4 py-3 focus:outline-none focus:ring-2 focus:ring-blue-500"
          />
        </div>

        <!-- Category Dropdown -->
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-2">
            Filter by Category
          </label>

          <select
            v-model="selectedCategory"
            class="w-full border border-gray-300 rounded-lg px-4 py-3 bg-white focus:outline-none focus:ring-2 focus:ring-blue-500"
          >
            <option
              v-for="category in categories"
              :key="category"
              :value="category"
            >
              {{ category }}
            </option>
          </select>
        </div>

      </div>

      <!-- Book Count -->
      <div class="mb-6 flex justify-between items-center">
        <h3 class="text-xl font-semibold text-gray-800">
          Book Collection
        </h3>

        <p class="text-sm text-gray-500">
          Showing {{ filteredBooks.length }} of {{ books.length }} books
        </p>
      </div>

      <!-- Dynamic Book Cards -->
      <div
        v-if="filteredBooks.length > 0"
        class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6"
      >

        <div
          v-for="book in filteredBooks"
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
                @click="addToCart(book)"
                class="bg-gray-800 text-white px-4 py-2 rounded-lg text-sm hover:bg-blue-600 transition"
              >
                Add to Cart
              </button>
            </div>
          </div>

        </div>

      </div>

      <!-- No Matching Books Message -->
      <div v-else class="text-center py-12">
        <h3 class="text-xl font-semibold text-gray-800">
          No books found
        </h3>

        <p class="text-gray-500 mt-2">
          Sorry, no books match your search or selected category.
        </p>
      </div>

      <!-- TASK 7: Shopping Cart -->
      <div id="cart" class="mt-16">

        <div class="flex justify-between items-center mb-6">
          <h2 class="text-2xl sm:text-3xl font-bold text-gray-800">
            Shopping Cart
          </h2>

          <span class="bg-blue-100 text-blue-700 px-4 py-2 rounded-full text-sm font-semibold">
            {{ totalBooks }} Books
          </span>
        </div>

        <!-- Empty Cart -->
        <div
          v-if="cart.length === 0"
          class="bg-white rounded-xl shadow-sm text-center py-12"
        >
          <p class="text-gray-500 text-lg">
            Your shopping cart is empty.
          </p>

          <p class="text-gray-400 text-sm mt-2">
            Add some books to your cart!
          </p>
        </div>

        <!-- Cart Items -->
        <div v-else class="bg-white rounded-xl shadow-sm p-5">

          <div
            v-for="book in cart"
            :key="book.id"
            class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 py-5 border-b border-gray-100 last:border-0"
          >

            <!-- Book Details -->
            <div class="flex items-center gap-4">
              <img
                :src="book.image"
                :alt="book.title"
                class="w-16 h-20 object-contain bg-gray-100 rounded-lg p-1"
              />

              <div>
                <h3 class="font-semibold text-gray-800">
                  {{ book.title }}
                </h3>

                <p class="text-sm text-gray-500 mt-1">
                  By {{ book.author }}
                </p>

                <p class="text-green-600 font-semibold mt-1">
                  ${{ book.price.toFixed(2) }}
                </p>
              </div>
            </div>

            <!-- Quantity Controls and Remove Button -->
            <div class="flex items-center gap-3 flex-wrap">

              <button
                @click="decreaseQuantity(book.id)"
                :disabled="book.quantity === 1"
                class="w-9 h-9 rounded-lg bg-gray-100 text-gray-700 hover:bg-gray-200 disabled:opacity-40 disabled:cursor-not-allowed"
              >
                -
              </button>

              <span class="font-semibold text-gray-800 w-6 text-center">
                {{ book.quantity }}
              </span>

              <button
                @click="increaseQuantity(book.id)"
                class="w-9 h-9 rounded-lg bg-gray-100 text-gray-700 hover:bg-gray-200"
              >
                +
              </button>

              <button
                @click="removeFromCart(book.id)"
                class="text-red-500 hover:text-red-700 text-sm font-medium ml-2"
              >
                Remove
              </button>

            </div>

            <!-- Subtotal -->
            <p class="font-bold text-gray-800">
              ${{ (book.price * book.quantity).toFixed(2) }}
            </p>

          </div>

          <!-- Cart Summary -->
          <div class="border-t border-gray-200 mt-5 pt-5">

            <div class="flex justify-between items-center mb-3">
              <span class="text-gray-600">
                Total Quantity
              </span>

              <span class="font-semibold text-gray-800">
                {{ totalBooks }} Books
              </span>
            </div>

            <div class="flex justify-between items-center">
              <span class="text-lg font-semibold text-gray-800">
                Total Price
              </span>

              <span class="text-2xl font-bold text-green-600">
                ${{ totalPrice.toFixed(2) }}
              </span>
            </div>

          </div>

        </div>

      </div>

    </div>
  </section>
</template>
