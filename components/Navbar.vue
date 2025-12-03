<template>
  <nav class="bg-white shadow-md fixed top-0 left-0 w-full z-50">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex justify-between h-16 items-center">
        
        <!-- Logo / Brand -->
        <div class="flex-shrink-0">
          <NuxtLink to="/" class="text-xl font-bold text-indigo-600 hover:text-indigo-800 transition">
            Titus Kiprono
          </NuxtLink>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex space-x-6">
          <NuxtLink to="/" class="text-gray-700 hover:text-indigo-600 font-medium">Home</NuxtLink>
          <NuxtLink to="/personal" class="text-gray-700 hover:text-indigo-600 font-medium">Personal Info</NuxtLink>
          <NuxtLink to="/course" class="text-gray-700 hover:text-indigo-600 font-medium">Course</NuxtLink>
          <NuxtLink to="/register" class="text-gray-700 hover:text-indigo-600 font-medium">Register</NuxtLink>
          <NuxtLink to="/info" class="text-gray-700 hover:text-indigo-600 font-medium">More Info</NuxtLink>
          <NuxtLink to="/about" class="text-gray-700 hover:text-indigo-600 font-medium">About Me</NuxtLink>
          <NuxtLink to="/contact" class="text-gray-700 hover:text-indigo-600 font-medium">Contact</NuxtLink>
        </div>

        <!-- Mobile Menu Button -->
        <div class="md:hidden">
          <button @click="isOpen = !isOpen" class="text-gray-700 hover:text-indigo-600 focus:outline-none">
            <svg class="h-6 w-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                d="M4 6h16M4 12h16M4 18h16" />
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- Mobile Dropdown Menu -->
    <div v-if="isOpen" class="md:hidden bg-white border-t border-gray-200">
      <div class="space-y-2 px-4 py-3">
        <NuxtLink to="/" class="block text-gray-700 hover:text-indigo-600 font-medium">Home</NuxtLink>
        <NuxtLink to="/personal" class="block text-gray-700 hover:text-indigo-600 font-medium">Personal Info</NuxtLink>
        <NuxtLink to="/course" class="block text-gray-700 hover:text-indigo-600 font-medium">Course</NuxtLink>
        <NuxtLink to="/register" class="block text-gray-700 hover:text-indigo-600 font-medium">Register</NuxtLink>
        <NuxtLink to="/info" class="block text-gray-700 hover:text-indigo-600 font-medium">More Info</NuxtLink>
        <NuxtLink to="/about" class="block text-gray-700 hover:text-indigo-600 font-medium">About Me</NuxtLink>
        <NuxtLink to="/contact" class="block text-gray-700 hover:text-indigo-600 font-medium">Contact</NuxtLink>
      </div>
    </div>
  </nav>
</template>

<script setup>
import { ref } from 'vue'
const isOpen = ref(false)
</script>
