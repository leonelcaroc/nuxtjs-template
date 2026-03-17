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
          <!-- <span>Brand Test PH</span> -->
          <span>{{ appConfig.projectName }}</span>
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

    <!-- Hero -->
    <section
      class="flex flex-col md:flex-row items-center justify-between px-8 md:px-16 py-20"
    >
      <!-- Text -->
      <div class="max-w-xl text-center md:text-left space-y-6">
        <h2 class="text-5xl font-extrabold text-slate-900 leading-tight">
          Discover. Learn. <br />
          <span class="text-sky-600">Master Chess.</span>
        </h2>
        <p class="text-slate-600 text-lg leading-relaxed">
          Join a thriving community of chess enthusiasts. Play games, join
          tournaments, and level up your strategy — all in one place.
        </p>
        <div class="flex justify-center md:justify-start space-x-4">
          <button
            class="bg-sky-500 hover:bg-sky-600 text-white px-6 py-3 rounded-xl font-semibold shadow-lg transition"
          >
            Get Started
          </button>
          <button
            class="border border-sky-500 text-sky-600 hover:bg-sky-50 px-6 py-3 rounded-xl font-semibold transition"
          >
            Learn More
          </button>
        </div>
      </div>

      <!-- Image -->
      <div class="mt-10 md:mt-0 flex justify-center">
        <img
          src="https://plus.unsplash.com/premium_photo-1671385328636-59824c10dfa5?q=80&w=2070&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D"
          alt="Chess Board"
          class="rounded-3xl shadow-2xl w-[90%] max-w-lg border border-sky-100"
        />
      </div>
    </section>

    <!-- Features -->
    <section class="px-8 md:px-16 py-20 bg-white">
      <h3
        class="text-3xl font-bold text-center text-slate-900 mb-14 tracking-tight"
      >
        Why Choose ChessPortal PH?
      </h3>
      <div
        class="grid grid-cols-1 md:grid-cols-3 gap-10 max-w-6xl mx-auto text-center"
      >
        <div
          class="p-8 rounded-2xl bg-sky-50 shadow-sm hover:shadow-md transition"
        >
          <div class="text-5xl mb-4">🏆</div>
          <h4 class="text-xl font-semibold mb-2 text-sky-700">
            Ranked Tournaments
          </h4>
          <p class="text-slate-600 text-sm leading-relaxed">
            Compete weekly in rated online and offline tournaments to climb the
            leaderboard.
          </p>
        </div>

        <div
          class="p-8 rounded-2xl bg-sky-50 shadow-sm hover:shadow-md transition"
        >
          <div class="text-5xl mb-4">📈</div>
          <h4 class="text-xl font-semibold mb-2 text-sky-700">
            Smart Analytics
          </h4>
          <p class="text-slate-600 text-sm leading-relaxed">
            Analyze your past games with AI-powered insights to refine your
            strategy.
          </p>
        </div>

        <div
          class="p-8 rounded-2xl bg-sky-50 shadow-sm hover:shadow-md transition"
        >
          <div class="text-5xl mb-4">🤝</div>
          <h4 class="text-xl font-semibold mb-2 text-sky-700">Community</h4>
          <p class="text-slate-600 text-sm leading-relaxed">
            Connect with chess players worldwide — discuss, challenge, and
            learn.
          </p>
        </div>
      </div>
    </section>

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
definePageMeta({
  layout: false,
});
const appConfig = useAppConfig();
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
