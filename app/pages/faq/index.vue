<template>
  <main class="px-48 pt-4 pb-12 flex flex-col gap-6">
    <h1 class="text-3xl font-extrabold text-sky-700">
      Frequently Asked Questions
    </h1>

    <div
      v-for="(faq, index) in faqs"
      :key="index"
      class="border border-sky-100 rounded-lg bg-white shadow-sm overflow-hidden"
    >
      <button
        @click="toggle(index)"
        class="w-full flex justify-between items-center px-6 py-4 text-left font-medium text-slate-800 hover:bg-sky-50 transition cursor-pointer"
      >
        <span>{{ faq.question }}</span>
        <span
          class="text-sky-600 text-xl transition-transform duration-300"
          :class="activeIndex === index ? 'rotate-45' : ''"
        >
          +
        </span>
      </button>

      <Transition
        enter-active-class="transition-all duration-300 ease-out"
        enter-from-class="max-h-0 opacity-0"
        enter-to-class="max-h-40 opacity-100"
        leave-active-class="transition-all duration-200 ease-in"
        leave-from-class="max-h-40 opacity-100"
        leave-to-class="max-h-0 opacity-0"
      >
        <div
          v-if="activeIndex === index"
          class="px-6 py-4 text-slate-600 leading-relaxed"
        >
          {{ faq.answer }}
        </div>
      </Transition>
    </div>
  </main>
</template>

<script setup lang="ts">
const activeIndex = ref<number | null>(null);

const toggle = (index: number) => {
  activeIndex.value = activeIndex.value === index ? null : index;
};

const faqs = [
  {
    question: "What is ChessPortal PH?",
    answer:
      "ChessPortal PH is a platform that provides information about local chess ratings, chess tournaments, events, and activities in the Philippines.",
  },
  {
    question: "Do I need an account to view tournaments?",
    answer:
      "No, you can browse tournaments and events without an account. Some features may require sign-up.",
  },
  {
    question: "How can I register for a tournament?",
    answer:
      "Tournament registration details are provided on each event page. Follow the instructions listed there.",
  },
  {
    question: "Is ChessPortal PH free to use?",
    answer:
      "Yes, browsing and viewing events on ChessPortal PH is completely free.",
  },
];
</script>
