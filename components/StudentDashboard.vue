<template>
  <div class="p-4 bg-white rounded-lg shadow">
    <h2 class="text-xl font-semibold">{{ title }}</h2>
    <p class="text-gray-600">{{ description }}</p>
  </div>
</template>

<script setup>
defineProps({
  title: String,
  description: String
})
</script>
