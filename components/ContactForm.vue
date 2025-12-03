<script setup>
import { ref } from 'vue'

const submitted = ref(false)

const handleSubmit = () => {
  submitted.value = true
}
</script>

<template>
  <section class="p-8 bg-white rounded-lg shadow max-w-lg mx-auto">
    <h2 class="text-2xl font-semibold mb-4 text-center">Contact Me</h2>

    <!-- Show Thank You Message if Submitted -->
    <div v-if="submitted" class="text-center text-green-600 font-medium">
      ✅ Thank you for your information! I’ll get back to you soon.
    </div>

    <!-- Form -->
    <form v-else @submit.prevent="handleSubmit" class="space-y-4">
      <input type="text" placeholder="Name" class="w-full p-2 border rounded" />
      <input type="email" placeholder="Email" class="w-full p-2 border rounded" />
      <input type="text" placeholder="Location" class="w-full p-2 border rounded" />
      <textarea placeholder="Message" rows="4" class="w-full p-2 border rounded"></textarea>
      <button 
        type="submit" 
        class="w-full bg-indigo-600 text-white py-2 rounded hover:bg-indigo-700"
      >
        Send Message
      </button>
    </form>
  </section>
</template>
