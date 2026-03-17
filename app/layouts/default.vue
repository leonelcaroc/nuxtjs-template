<template>
  <div class="flex min-h-screen flex-col bg-gradient-to-b from-sky-50 to-white">
    <!-- Navbar -->
    <header
      class="w-full backdrop-blur-md bg-white/70 text-slate-800 border-b border-sky-100 px-8 py-4 flex justify-between items-center shadow-sm"
    >
      <div
        class="flex items-center text-2xl font-extrabold text-sky-700 tracking-tight cursor-pointer"
      >
        <NuxtLink
          to="/"
          class="flex items-center gap-3 hover:text-sky-600 transition-colors duration-200"
        >
          <img
            src="/logo.png"
            alt="ChessPortal PH Logo"
            class="h-12 w-12 object-cover rounded-md"
          />
          <span>ChessPortal PH</span>
        </NuxtLink>
      </div>

      <!-- Navigation -->
      <nav class="hidden md:flex space-x-8 text-slate-700 font-medium">
        <NuxtLink
          to="/"
          class="hover:text-sky-600 transition-colors duration-200"
          >Home</NuxtLink
        >
        <NuxtLink
          to="/faq"
          class="hover:text-sky-600 transition-colors duration-200"
          >FAQ</NuxtLink
        >
      </nav>

      <!-- Sign In Button -->
      <button
        class="bg-sky-500 hover:bg-sky-600 text-white px-4 py-2 rounded-lg shadow-md transition-colors font-semibold text-sm"
      >
        Sign In
      </button>
    </header>

    <!-- Main Content -->
    <main class="flex-1">
      <slot />
    </main>

    <!-- Footer -->
    <footer
      class="bg-gradient-to-r from-sky-500 to-sky-600 text-white text-center py-6 mt-auto"
    >
      <p class="text-sm">
        © 2025 ChessPortalPH · Built with strategy and precision ♟
      </p>
    </footer>
  </div>
</template>

<script setup>
// definePageMeta({
//   layout: false,
// });
</script>

<style scoped>
section {
  animation: fadeIn 1s ease-in-out;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
