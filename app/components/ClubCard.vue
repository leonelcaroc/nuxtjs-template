<template>
  <div
    class="w-96 overflow-hidden rounded-xl bg-white shadow-sm transition hover:shadow-md"
  >
    <!-- Image -->
    <div class="aspect-[16/9] overflow-hidden">
      <img
        src="https://images.unsplash.com/photo-1630251788545-05a9006375b7?q=80&w=2070&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D"
        alt="Club"
        class="h-full w-full object-cover"
      />
    </div>

    <!-- Body -->
    <div class="flex flex-col gap-3 p-5">
      <h2 class="text-lg font-semibold text-gray-900">Kalayaan Chess Club</h2>

      <p class="text-sm text-gray-600 leading-relaxed">
        A card component has a figure, a body part, and inside body there are
        title and actions parts
      </p>

      <!-- Actions -->
      <div class="mt-2 flex justify-end">
        <button
          class="inline-flex items-center rounded-lg bg-blue-600 px-4 py-2 text-sm font-medium text-white hover:bg-blue-700 transition"
        >
          View
        </button>
      </div>
    </div>
  </div>
</template>
