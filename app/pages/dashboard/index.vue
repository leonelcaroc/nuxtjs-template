<!-- <template>
  <div class="flex h-screen bg-orange-50">
    <aside class="w-64 bg-white shadow-lg p-4 flex flex-col justify-between">
      <div>
        <h1 class="text-xl font-bold text-[#605E5D] mb-6">Property Admin</h1>

        <input type="text" placeholder="Search" />

        <nav class="space-y-2">
          <NuxtLink
            to="/"
            class="flex items-center gap-3 p-2 rounded-xl hover:bg-orange-100"
          >
            <span>🏠</span>
            <span>Dashboard</span>
          </NuxtLink>

          <NuxtLink
            to="/properties"
            class="flex items-center gap-3 p-2 rounded-xl hover:bg-orange-100"
          >
            <span>🏢</span>
            <span>Portfolio</span>
          </NuxtLink>

          <NuxtLink
            to="/tenants"
            class="flex items-center gap-3 p-2 rounded-xl hover:bg-orange-100"
          >
            <span>👥</span>
            <span>Tenants</span>
          </NuxtLink>

          <NuxtLink
            to="/contracts"
            class="flex items-center gap-3 p-2 rounded-xl hover:bg-orange-100"
          >
            <span>📄</span>
            <span>Finances</span>
          </NuxtLink>

          <NuxtLink
            to="/contracts"
            class="flex items-center gap-3 p-2 rounded-xl hover:bg-orange-100"
          >
            <span>📄</span>
            <span>Leasing</span>
          </NuxtLink>

          <NuxtLink
            to="/contracts"
            class="flex items-center gap-3 p-2 rounded-xl hover:bg-orange-100"
          >
            <span>📄</span>
            <span>Maintenance</span>
          </NuxtLink>
          <NuxtLink
            to="/contracts"
            class="flex items-center gap-3 p-2 rounded-xl hover:bg-orange-100"
          >
            <span>📄</span>
            <span>Calendar</span>
          </NuxtLink>

          <NuxtLink
            to="/contracts"
            class="flex items-center gap-3 p-2 rounded-xl hover:bg-orange-100"
          >
            <span>📄</span>
            <span>Documents</span>
          </NuxtLink>
          <NuxtLink
            to="/contracts"
            class="flex items-center gap-3 p-2 rounded-xl hover:bg-orange-100"
          >
            <span>📄</span>
            <span>Reports</span>
          </NuxtLink>

          <NuxtLink
            to="/settings"
            class="flex items-center gap-3 p-2 rounded-xl hover:bg-orange-100"
          >
            <span>⚙️</span>
            <span>Users Guide</span>
          </NuxtLink>
          <NuxtLink
            to="/settings"
            class="flex items-center gap-3 p-2 rounded-xl hover:bg-orange-100"
          >
            <span>⚙️</span>
            <span>FAQ</span>
          </NuxtLink>

          <NuxtLink
            to="/settings"
            class="flex items-center gap-3 p-2 rounded-xl hover:bg-orange-100"
          >
            <span>⚙️</span>
            <span>Contact Support</span>
          </NuxtLink>
          <NuxtLink
            to="/settings"
            class="flex items-center gap-3 p-2 rounded-xl hover:bg-orange-100"
          >
            <span>⚙️</span>
            <span>Settings</span>
          </NuxtLink>
        </nav>
      </div>

      <div class="text-sm text-gray-400">v1.0</div>
    </aside>

    <main class="flex-1 p-6 overflow-auto">
      <div class="flex justify-between items-center mb-6">
        <h2 class="text-2xl font-semibold text-gray-700">Dashboard</h2>
        <button
          class="bg-[#605E5D] text-white px-4 py-2 rounded-xl shadow hover:bg-[gray] cursor-pointer"
        >
          + Add Property
        </button>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4 mb-6">
        <div class="bg-white p-4 rounded-2xl shadow">
          <p class="text-gray-500">Total Properties</p>
          <h3 class="text-2xl font-bold">24</h3>
        </div>

        <div class="bg-white p-4 rounded-2xl shadow">
          <p class="text-gray-500">Occupied Units</p>
          <h3 class="text-2xl font-bold">18</h3>
        </div>

        <div class="bg-white p-4 rounded-2xl shadow">
          <p class="text-gray-500">Tenants</p>
          <h3 class="text-2xl font-bold">32</h3>
        </div>

        <div class="bg-white p-4 rounded-2xl shadow">
          <p class="text-gray-500">Monthly Revenue</p>
          <h3 class="text-2xl font-bold">₱120,000</h3>
        </div>
      </div>

      <div class="bg-white rounded-2xl shadow p-4">
        <h3 class="text-lg font-semibold mb-4 text-gray-700">
          Recent Properties
        </h3>

        <table class="w-full text-left">
          <thead>
            <tr class="text-gray-500 border-b">
              <th class="py-2">Name</th>
              <th>Location</th>
              <th>Status</th>
              <th>Units</th>
            </tr>
          </thead>

          <tbody>
            <tr class="border-b hover:bg-orange-50">
              <td class="py-2">Sunrise Apartments</td>
              <td>Manila</td>
              <td><span class="text-green-500">Active</span></td>
              <td>12</td>
            </tr>

            <tr class="border-b hover:bg-orange-50">
              <td class="py-2">Green Villa</td>
              <td>Cebu</td>
              <td><span class="text-yellow-500">Maintenance</span></td>
              <td>8</td>
            </tr>

            <tr class="hover:bg-orange-50">
              <td class="py-2">City Loft</td>
              <td>Davao</td>
              <td><span class="text-green-500">Active</span></td>
              <td>6</td>
            </tr>
          </tbody>
        </table>
      </div>
    </main>
  </div>
</template>

<script setup>
definePageMeta({
  layout: false,
});
</script>

<style scoped></style> -->

<template>
  <div class="flex h-screen bg-orange-50">
    <!-- Sidebar -->
    <aside class="w-64 bg-white shadow-lg p-4 flex flex-col justify-between">
      <div>
        <h1 class="text-xl font-bold text-[#605E5D] mb-6">Property Admin</h1>

        <input
          type="text"
          placeholder="Search"
          class="w-full mb-4 px-3 py-2 border rounded-lg"
        />

        <nav class="space-y-2">
          <NuxtLink
            to="/"
            class="flex items-center gap-3 p-2 rounded-xl hover:bg-orange-100"
          >
            <span>🏠</span><span>Dashboard</span>
          </NuxtLink>

          <NuxtLink
            to="/properties"
            class="flex items-center gap-3 p-2 rounded-xl hover:bg-orange-100"
          >
            <span>🏢</span><span>Portfolio</span>
          </NuxtLink>

          <NuxtLink
            to="/tenants"
            class="flex items-center gap-3 p-2 rounded-xl hover:bg-orange-100"
          >
            <span>👥</span><span>Tenants</span>
          </NuxtLink>

          <NuxtLink
            to="/contracts"
            class="flex items-center gap-3 p-2 rounded-xl hover:bg-orange-100"
          >
            <span>📄</span><span>Finances</span>
          </NuxtLink>

          <NuxtLink
            to="/contracts"
            class="flex items-center gap-3 p-2 rounded-xl hover:bg-orange-100"
          >
            <span>📄</span><span>Leasing</span>
          </NuxtLink>

          <NuxtLink
            to="/contracts"
            class="flex items-center gap-3 p-2 rounded-xl hover:bg-orange-100"
          >
            <span>📄</span><span>Maintenance</span>
          </NuxtLink>

          <NuxtLink
            to="/contracts"
            class="flex items-center gap-3 p-2 rounded-xl hover:bg-orange-100"
          >
            <span>📄</span><span>Calendar</span>
          </NuxtLink>

          <NuxtLink
            to="/contracts"
            class="flex items-center gap-3 p-2 rounded-xl hover:bg-orange-100"
          >
            <span>📄</span><span>Documents</span>
          </NuxtLink>

          <NuxtLink
            to="/contracts"
            class="flex items-center gap-3 p-2 rounded-xl hover:bg-orange-100"
          >
            <span>📄</span><span>Reports</span>
          </NuxtLink>

          <NuxtLink
            to="/settings"
            class="flex items-center gap-3 p-2 rounded-xl hover:bg-orange-100"
          >
            <span>⚙️</span><span>Users Guide</span>
          </NuxtLink>

          <NuxtLink
            to="/settings"
            class="flex items-center gap-3 p-2 rounded-xl hover:bg-orange-100"
          >
            <span>⚙️</span><span>FAQ</span>
          </NuxtLink>

          <NuxtLink
            to="/settings"
            class="flex items-center gap-3 p-2 rounded-xl hover:bg-orange-100"
          >
            <span>⚙️</span><span>Contact Support</span>
          </NuxtLink>

          <NuxtLink
            to="/settings"
            class="flex items-center gap-3 p-2 rounded-xl hover:bg-orange-100"
          >
            <span>⚙️</span><span>Settings</span>
          </NuxtLink>
        </nav>
      </div>

      <div class="text-sm text-gray-400">v1.0</div>
    </aside>

    <!-- Main Content -->
    <main class="flex-1 p-6 overflow-auto">
      <!-- Header -->
      <div class="flex justify-between items-center mb-6">
        <div>
          <h2 class="text-2xl font-semibold text-gray-700">
            Welcome Leyren 👋
          </h2>
          <p class="text-gray-500 text-sm">{{ formattedDate }}</p>
        </div>

        <button
          class="bg-[#605E5D] text-white px-4 py-2 rounded-xl shadow hover:bg-gray-600"
        >
          + Add Property
        </button>
      </div>

      <!-- KPI -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4 mb-6">
        <div class="bg-white p-4 rounded-2xl shadow">
          <p class="text-gray-500">Total Income</p>
          <h3 class="text-2xl font-bold text-green-600">₱1,200,000</h3>
          <p class="text-sm text-green-500">▲ +12%</p>
        </div>

        <div class="bg-white p-4 rounded-2xl shadow">
          <p class="text-gray-500">Total Expenses</p>
          <h3 class="text-2xl font-bold text-red-500">₱450,000</h3>
          <p class="text-sm text-red-400">▲ +5%</p>
        </div>

        <div class="bg-white p-4 rounded-2xl shadow">
          <p class="text-gray-500">Total Sold</p>
          <h3 class="text-2xl font-bold">18</h3>
        </div>

        <div class="bg-white p-4 rounded-2xl shadow">
          <p class="text-gray-500">Active Listings</p>
          <h3 class="text-2xl font-bold">42</h3>
        </div>
      </div>

      <!-- Chart + Popular -->
      <div class="grid grid-cols-1 lg:grid-cols-3 gap-6 mb-6">
        <div class="lg:col-span-2 bg-white p-4 rounded-2xl shadow">
          <div class="flex justify-between mb-4">
            <h3 class="text-lg font-semibold">Quick Stats</h3>

            <div class="flex gap-2 text-sm">
              <button class="px-2 py-1 bg-orange-100 rounded">1M</button>
              <button class="px-2 py-1 hover:bg-orange-100 rounded">3M</button>
              <button class="px-2 py-1 hover:bg-orange-100 rounded">6M</button>
              <button class="px-2 py-1 hover:bg-orange-100 rounded">1Y</button>
            </div>
          </div>

          <!-- ✅ AREA CHART -->
          <apexchart
            type="area"
            height="240"
            :options="chartOptions"
            :series="chartSeries"
          />
        </div>

        <div class="bg-white p-4 rounded-2xl shadow">
          <h3 class="text-lg font-semibold mb-4">Popular Units Sold</h3>

          <div class="space-y-3">
            <div class="flex justify-between">
              <span>🏠 House</span><span class="font-bold">45</span>
            </div>
            <div class="flex justify-between">
              <span>🏢 Apartment</span><span class="font-bold">32</span>
            </div>
            <div class="flex justify-between">
              <span>🏡 Villa</span><span class="font-bold">18</span>
            </div>
          </div>
        </div>
      </div>

      <!-- My Units -->
      <div class="bg-white p-4 rounded-2xl shadow mb-6">
        <h3 class="text-lg font-semibold mb-4">My Units</h3>

        <div class="grid md:grid-cols-2 gap-4">
          <div class="border rounded-xl overflow-hidden">
            <img
              src="https://via.placeholder.com/400x200"
              class="w-full h-40 object-cover"
            />
            <div class="p-3">
              <h4 class="font-semibold">Sunrise Apartment</h4>
              <p class="text-sm text-gray-500">Manila</p>
              <p class="text-green-600 font-bold">₱25,000 / month</p>
            </div>
          </div>

          <div class="border rounded-xl overflow-hidden">
            <img
              src="https://via.placeholder.com/400x200"
              class="w-full h-40 object-cover"
            />
            <div class="p-3">
              <h4 class="font-semibold">Green Villa</h4>
              <p class="text-sm text-gray-500">Cebu</p>
              <p class="text-blue-600 font-bold">₱3,500,000</p>
            </div>
          </div>
        </div>
      </div>

      <!-- Building Condition -->
      <div class="bg-white p-4 rounded-2xl shadow">
        <h3 class="text-lg font-semibold mb-4">Building Condition</h3>

        <div class="space-y-4">
          <div>
            <p class="text-sm">On Repair (40%)</p>
            <div class="w-full bg-gray-200 h-2 rounded">
              <div class="bg-orange-400 h-2 rounded w-[40%]"></div>
            </div>
          </div>

          <div>
            <p class="text-sm">Awaiting Repair (25%)</p>
            <div class="w-full bg-gray-200 h-2 rounded">
              <div class="bg-yellow-400 h-2 rounded w-[25%]"></div>
            </div>
          </div>

          <div>
            <p class="text-sm">On Request (15%)</p>
            <div class="w-full bg-gray-200 h-2 rounded">
              <div class="bg-blue-400 h-2 rounded w-[15%]"></div>
            </div>
          </div>
        </div>

        <button
          class="mt-4 w-full bg-orange-100 text-orange-600 py-2 rounded-xl"
        >
          View Maintenance Details
        </button>
      </div>
    </main>
  </div>
</template>

<script setup>
definePageMeta({
  layout: false,
});

const formattedDate = new Date().toLocaleDateString("en-PH", {
  weekday: "long",
  day: "numeric",
  month: "long",
  year: "numeric",
});

const chartSeries = [
  {
    name: "Income",
    data: [15000, 20000, 25000, 50000, 50000, 65000, 90000],
  },
  {
    name: "Expenses",
    data: [40000, 30000, 15000, 30000, 35000, 30000, 50000],
  },
];

const chartOptions = {
  chart: {
    toolbar: { show: false },
  },

  stroke: {
    curve: "smooth",
    width: 3,
  },

  colors: ["#22c55e", "#ef4444"],

  fill: {
    type: "gradient",
    gradient: {
      shadeIntensity: 1,
      type: "vertical",
      gradientToColors: ["#86efac", "#fca5a5"],
      opacityFrom: 0.6,
      opacityTo: 0.05,
      stops: [0, 100],
    },
  },

  xaxis: {
    categories: ["Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul"],
  },

  dataLabels: { enabled: false },

  grid: {
    borderColor: "#f1f1f1",
  },

  legend: {
    position: "top",
  },
};
</script>
