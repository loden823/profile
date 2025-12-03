<template>
  <div>
    <Navbar />
    <main class="pt-16"> <!-- offset for navbar height -->
      <slot />
    </main>
  </div>
</template>

<script setup>
import Navbar from '~/components/Navbar.vue'
</script>
