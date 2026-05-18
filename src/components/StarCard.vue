<script setup>
defineProps({
  label: String,
  value: [String, Number]
});
</script>

<template>
  <div class="bg-white p-6 rounded-2xl shadow-sm border border-gray-100 transition-all hover:shadow-md">
    <p class="text-gray-500 text-sm font-medium">{{ label }}</p>
    <p class="text-2xl font-bold text-gray-900 mt-1">{{ value }}</p>
  </div>
</template>
