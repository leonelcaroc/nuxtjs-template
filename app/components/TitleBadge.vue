<template>
  <span :class="badgeClass" aria-hidden="true">
    {{ title }}
  </span>
</template>

<script setup lang="ts">
const props = defineProps<{
  title: string;
}>();

// make safe in case title is undefined/null
const safeTitle = computed(() => (props.title ?? "").toUpperCase());

const badgeClass = computed(() => {
  // base classes chosen to avoid increasing table row height:
  // - inline-flex keeps it inline with text
  // - items-center + h-5 give a consistent small height
  // - leading-none avoids extra line-height
  const base =
    "inline-flex items-center justify-center h-5 min-w-[2rem] px-2 text-[11px] font-semibold rounded-md leading-none align-middle";

  switch (safeTitle.value) {
    case "GM":
      return `${base} bg-red-500 text-white`;
    case "IM":
      return `${base} bg-orange-500 text-white`;
    case "FM":
      return `${base} bg-yellow-400 text-black`;
    case "NM":
      return `${base} bg-blue-500 text-white`;
    case "CM":
      return `${base} bg-green-500 text-white`;
    default:
      return `${base} bg-gray-200 text-gray-700`;
  }
});
</script>
