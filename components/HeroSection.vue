<template>
  <section class="relative min-h-screen flex flex-col items-center justify-center text-center bg-gradient-to-r from-indigo-500 via-purple-600 to-pink-500 text-white overflow-hidden px-6">

    <!-- Decorative Circles -->
    <div class="absolute top-10 left-10 w-40 h-40 bg-white/10 rounded-full blur-3xl animate-pulse"></div>
    <div class="absolute bottom-20 right-20 w-56 h-56 bg-white/10 rounded-full blur-3xl animate-bounce"></div>
    <div class="absolute top-1/2 left-1/3 w-24 h-24 bg-white/5 rounded-full blur-2xl animate-ping"></div>

    <!-- Content Wrapper -->
    <div class="flex-1 flex flex-col items-center justify-center relative z-10">
      <!-- Profile Image -->
      <img 
        src="/profile.jpg" 
        alt="Profile Image"
        class="w-40 h-40 rounded-full object-cover border-4 border-white shadow-lg mx-auto mb-6"
      />

      <!-- Headline -->
      <h1 class="text-5xl font-extrabold">
        Hi, I'm <span class="text-yellow-300">Titus Kiprono</span>
      </h1>

      <!-- Subtitle -->
      <p class="mt-4 text-lg max-w-2xl mx-auto text-white/90">
        Web Developer | Elegant Fronted and Backend Solution Maker | Passionate about building modern websites
      </p>

      <!-- Buttons -->
      <div class="mt-8 flex gap-4 justify-center">
        <NuxtLink 
          to="/work" 
          class="px-6 py-3 bg-white text-indigo-600 font-semibold rounded-lg shadow-md hover:bg-gray-100 transition"
        >
          View My Work
        </NuxtLink>

        <NuxtLink 
          to="/hire" 
          class="px-6 py-3 bg-indigo-700 text-white font-semibold rounded-lg shadow-md hover:bg-indigo-800 transition"
        >
          Hire Me
        </NuxtLink>
      </div>
    </div>

    <!-- Footer -->
    <footer class="w-full py-4 bg-black/30 text-white text-sm text-center relative z-10">
      <p>&copy; 2025 Titus Kiprono. All rights reserved.</p>
    </footer>

  </section>
</template>
