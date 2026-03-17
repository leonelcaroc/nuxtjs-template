<template>
  <div class="min-h-screen flex flex-col bg-gray-50 text-gray-900">
    <!-- Topbar -->
    <header
      class="w-full bg-gradient-to-r from-blue-600 to-indigo-600 text-white px-6 py-4 shadow-lg z-50"
    >
      <div class="max-w-7xl mx-auto flex items-center justify-between gap-4">
        <div class="flex items-center gap-4">
          <!-- Hamburger (mobile) -->
          <button
            class="lg:hidden p-2 focus:outline-none"
            @click="isSidebarOpen = !isSidebarOpen"
          >
            <svg
              xmlns="http://www.w3.org/2000/svg"
              class="h-6 w-6"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M4 6h16M4 12h16M4 18h16"
              />
            </svg>
          </button>

          <!-- Logo -->
          <NuxtLink to="/" class="flex items-center gap-3 no-underline">
            <div
              class="w-10 h-10 rounded-lg bg-white/20 flex items-center justify-center text-xl font-bold"
            >
              ♟️
            </div>
            <div class="hidden sm:block">
              <h1 class="text-lg font-semibold leading-tight">ChessHive</h1>
              <p class="text-xs opacity-90">Play. Learn. Compete.</p>
            </div>
          </NuxtLink>
        </div>

        <!-- Search & Actions -->
        <div class="flex-1 mx-6 hidden md:flex items-center gap-4">
          <div class="flex items-center w-full">
            <input
              v-model="search"
              type="search"
              placeholder="Search players, tournaments, store..."
              class="w-full px-3 py-2 rounded border border-gray-300 focus:outline-none focus:ring-2 focus:ring-blue-400 text-sm text-gray-900"
            />
            <button
              class="ml-2 px-3 py-2 rounded bg-white/20 hover:bg-white/30 focus:outline-none"
            >
              <svg
                xmlns="http://www.w3.org/2000/svg"
                class="h-5 w-5"
                fill="none"
                viewBox="0 0 24 24"
                stroke="currentColor"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M21 21l-4.35-4.35M11 19a8 8 0 100-16 8 8 0 000 16z"
                />
              </svg>
            </button>
          </div>
        </div>

        <!-- Right side: quick stats & profile -->
        <div class="flex items-center gap-3">
          <div class="hidden lg:flex items-center gap-4">
            <div class="text-right">
              <div class="text-xs opacity-80">Rating</div>
              <div class="font-semibold text-lg">{{ user.rating }}</div>
            </div>
            <div class="text-right">
              <div class="text-xs opacity-80">Games</div>
              <div class="font-semibold text-lg">{{ user.games }}</div>
            </div>
          </div>

          <NuxtLink to="/profile">
            <div
              class="w-10 h-10 rounded-full ring ring-white/30 overflow-hidden"
            >
              <img
                :src="user.avatar"
                alt="avatar"
                class="w-full h-full object-cover"
              />
            </div>
          </NuxtLink>
        </div>
      </div>
    </header>

    <div class="flex flex-1 overflow-hidden">
      <!-- Sidebar -->
      <aside
        :class="[
          'bg-white border-r w-72 p-4 transition-transform duration-300 z-40 h-full fixed lg:relative inset-y-0 left-0 lg:static lg:block',
          isSidebarOpen
            ? 'translate-x-0'
            : '-translate-x-full lg:translate-x-0',
        ]"
      >
        <div class="flex flex-col h-full">
          <nav class="flex-1 space-y-2">
            <NuxtLink
              to="/dashboard"
              class="flex items-center gap-3 p-2 rounded hover:bg-gray-100"
            >
              <span class="text-2xl">🏆</span>
              <span class="font-medium">Dashboard</span>
            </NuxtLink>
            <NuxtLink
              to="/ratings"
              class="flex items-center gap-3 p-2 rounded hover:bg-gray-100"
            >
              <span class="text-2xl">📊</span>
              <span class="font-medium">Ratings & Leaderboards</span>
            </NuxtLink>
            <NuxtLink
              to="/tournaments"
              class="flex items-center gap-3 p-2 rounded hover:bg-gray-100"
            >
              <span class="text-2xl">🎯</span>
              <span class="font-medium">Tournaments</span>
            </NuxtLink>
            <NuxtLink
              to="/learning"
              class="flex items-center gap-3 p-2 rounded hover:bg-gray-100"
            >
              <span class="text-2xl">📚</span>
              <span class="font-medium">Learning</span>
            </NuxtLink>
            <NuxtLink
              to="/store"
              class="flex items-center gap-3 p-2 rounded hover:bg-gray-100"
            >
              <span class="text-2xl">🛒</span>
              <span class="font-medium">Store</span>
            </NuxtLink>
            <NuxtLink
              to="/community"
              class="flex items-center gap-3 p-2 rounded hover:bg-gray-100"
            >
              <span class="text-2xl">💬</span>
              <span class="font-medium">Clubs</span>
            </NuxtLink>
          </nav>

          <div class="mt-4">
            <span
              class="inline-block px-3 py-1 text-xs font-semibold rounded-full border border-gray-400 mb-2"
              >Pro Member</span
            >
            <button
              class="w-full px-4 py-2 rounded bg-blue-600 text-white font-semibold hover:bg-blue-700 focus:outline-none"
            >
              Play Now
            </button>
          </div>
        </div>
      </aside>

      <!-- Overlay for mobile -->
      <div
        v-if="isSidebarOpen"
        class="fixed inset-0 bg-black/40 lg:hidden z-30"
        @click="isSidebarOpen = false"
      ></div>

      <!-- Main content -->
      <main class="flex-1 p-6 overflow-auto">
        <div class="max-w-7xl mx-auto space-y-6">
          <!-- Hero / Quick Actions -->
          <section class="grid grid-cols-1 md:grid-cols-3 gap-4">
            <div class="bg-white shadow rounded p-4 flex flex-col">
              <h2 class="text-lg font-semibold mb-2">Your Rating</h2>
              <p class="text-3xl font-bold">{{ user.rating }}</p>
              <div class="flex items-center gap-2 mt-2">
                <button
                  class="px-3 py-1 border border-gray-300 rounded text-sm hover:bg-gray-100"
                >
                  Analyze Games
                </button>
                <button
                  class="px-3 py-1 bg-blue-600 text-white rounded text-sm hover:bg-blue-700"
                >
                  Challenge
                </button>
              </div>
            </div>

            <div class="bg-white shadow rounded p-4">
              <h3 class="font-semibold mb-2">Upcoming Tournaments</h3>
              <ul class="space-y-2">
                <li
                  v-for="t in tournaments"
                  :key="t.id"
                  class="p-2 rounded hover:bg-gray-100 flex justify-between items-center"
                >
                  <div>
                    <div class="font-medium">{{ t.name }}</div>
                    <div class="text-xs opacity-70">{{ t.date }}</div>
                  </div>
                  <NuxtLink
                    :to="`/tournaments/${t.id}`"
                    class="px-2 py-1 text-sm rounded border border-gray-300 hover:bg-gray-100"
                    >View</NuxtLink
                  >
                </li>
              </ul>
            </div>

            <div class="bg-white shadow rounded p-4">
              <h3 class="font-semibold mb-2">Store Spotlight</h3>
              <div class="mt-3 flex items-center gap-3">
                <img
                  src="https://via.placeholder.com/80"
                  class="w-20 h-20 rounded"
                  alt="product"
                />
                <div>
                  <div class="font-medium">Wooden Staunton Set</div>
                  <div class="text-sm opacity-70">₱2,500 • Free shipping</div>
                  <div class="mt-2">
                    <button
                      class="px-3 py-1 bg-blue-600 text-white rounded text-sm hover:bg-blue-700"
                    >
                      Buy
                    </button>
                  </div>
                </div>
              </div>
            </div>
          </section>

          <!-- Main Grid -->
          <section class="grid grid-cols-1 lg:grid-cols-3 gap-6">
            <div class="lg:col-span-2 space-y-4">
              <!-- Leaderboard -->
              <div class="bg-white shadow rounded p-4 overflow-auto">
                <h3 class="text-lg font-semibold mb-2">Top Players</h3>
                <table class="w-full border-collapse text-left">
                  <thead>
                    <tr class="border-b">
                      <th class="py-2">#</th>
                      <th class="py-2">Player</th>
                      <th class="py-2">Rating</th>
                      <th class="py-2">Country</th>
                    </tr>
                  </thead>
                  <tbody>
                    <tr
                      v-for="(p, idx) in leaderboard"
                      :key="p.id"
                      class="border-b"
                    >
                      <td class="py-2">{{ idx + 1 }}</td>
                      <td class="py-2 font-medium">{{ p.name }}</td>
                      <td class="py-2">{{ p.rating }}</td>
                      <td class="py-2">{{ p.country }}</td>
                    </tr>
                  </tbody>
                </table>
              </div>

              <!-- Activity Feed -->
              <div class="bg-white shadow rounded p-4">
                <h3 class="text-lg font-semibold mb-2">Recent Activity</h3>
                <ul class="divide-y">
                  <li v-for="a in activity" :key="a.id" class="py-3">
                    <div class="flex justify-between">
                      <div>
                        <div class="font-medium">{{ a.title }}</div>
                        <div class="text-xs opacity-70">{{ a.subtitle }}</div>
                      </div>
                      <div class="text-xs opacity-60">{{ a.time }}</div>
                    </div>
                  </li>
                </ul>
              </div>
            </div>

            <!-- Quick Links / Profile Card -->
            <aside class="space-y-4">
              <div class="bg-white shadow rounded p-4 flex items-center gap-3">
                <img
                  :src="user.avatar"
                  class="w-16 h-16 rounded-full"
                  alt="avatar"
                />
                <div>
                  <div class="font-semibold">{{ user.name }}</div>
                  <div class="text-sm opacity-70">{{ user.title }}</div>
                  <div class="mt-2">
                    <NuxtLink
                      to="/profile"
                      class="px-3 py-1 border border-gray-300 text-sm rounded hover:bg-gray-100"
                      >View Profile</NuxtLink
                    >
                  </div>
                </div>
              </div>

              <div class="bg-white shadow rounded p-4">
                <h4 class="font-semibold mb-2">Quick Actions</h4>
                <div class="flex flex-col gap-2">
                  <NuxtLink
                    to="/play"
                    class="px-3 py-1 bg-gray-100 rounded text-sm hover:bg-gray-200"
                    >Play Online</NuxtLink
                  >
                  <NuxtLink
                    to="/training"
                    class="px-3 py-1 bg-gray-50 rounded text-sm hover:bg-gray-100"
                    >Tactics Trainer</NuxtLink
                  >
                  <NuxtLink
                    to="/coach"
                    class="px-3 py-1 border border-gray-300 rounded text-sm hover:bg-gray-100"
                    >Find a Coach</NuxtLink
                  >
                </div>
              </div>

              <div class="bg-white shadow rounded p-4">
                <h4 class="font-semibold mb-2">Support</h4>
                <p class="text-sm opacity-70">
                  Need help? Contact our support or visit the community forum.
                </p>
                <div class="mt-3">
                  <NuxtLink
                    to="/support"
                    class="px-3 py-1 bg-blue-600 text-white rounded text-sm hover:bg-blue-700 w-full text-center"
                    >Contact</NuxtLink
                  >
                </div>
              </div>
            </aside>
          </section>

          <!-- Footer cards -->
          <section class="grid grid-cols-1 md:grid-cols-3 gap-4">
            <div class="p-4 bg-white shadow rounded">
              <h5 class="font-semibold mb-1">Learn</h5>
              <p class="text-sm opacity-70">
                Opening guides, endgame techniques, and annotated games.
              </p>
            </div>
            <div class="p-4 bg-white shadow rounded">
              <h5 class="font-semibold mb-1">Compete</h5>
              <p class="text-sm opacity-70">
                Join rated tournaments or create private events for friends.
              </p>
            </div>
            <div class="p-4 bg-white shadow rounded">
              <h5 class="font-semibold mb-1">Collect</h5>
              <p class="text-sm opacity-70">
                Chess sets, clocks, merch, and more in our store.
              </p>
            </div>
          </section>
        </div>
      </main>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from "vue";

const isSidebarOpen = ref(false);
const search = ref("");

const user = {
  name: "Leo Car",
  title: "Intermediate • Coach-seeker",
  rating: 1584,
  games: 432,
  avatar: "https://i.pravatar.cc/150?img=12",
};

const tournaments = [
  { id: "t1", name: "Metro Weekend Open", date: "Oct 18, 2025" },
  { id: "t2", name: "Rapid Blitz Series", date: "Nov 2, 2025" },
  { id: "t3", name: "Youth Invitational", date: "Dec 7, 2025" },
];

const leaderboard = [
  { id: "p1", name: "GM Carlsen", rating: 2862, country: "NOR" },
  { id: "p2", name: "GM Nepo", rating: 2789, country: "FRA" },
  { id: "p3", name: "IM Dela Cruz", rating: 2540, country: "PHL" },
];

const activity = [
  {
    id: "a1",
    title: "You beat IM Dela Cruz",
    subtitle: "Rated Blitz • 10 moves",
    time: "2h ago",
  },
  {
    id: "a2",
    title: "New tournament: Metro Weekend Open",
    subtitle: "Join now — limited seats",
    time: "1d",
  },
  {
    id: "a3",
    title: "New store item: Travel Chess Set",
    subtitle: "On sale 20% off",
    time: "3d",
  },
];
</script>

<style scoped>
/* small helpers to keep UI tidy */
.card {
  border-radius: 0.75rem;
}
</style>
