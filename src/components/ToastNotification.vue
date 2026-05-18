<script setup>
import { onMounted } from 'vue';

const props = defineProps({
  show: Boolean,
  message: String,
  title: String
});

const emit = defineEmits(['close']);

onMounted(() => {
  // We can't use setTimeout here easily if the prop changes, 
  // so auto-hide logic is better handled in the parent 
  // or via a watcher if needed.
});
</script>

<template>
  <Transition
    enter-active-class="transition duration-500 ease-out"
    enter-from-class="translate-y-full opacity-0 -translate-x-10"
    enter-to-class="translate-y-0 opacity-100 translate-x-0"
    leave-active-class="transition duration-300 ease-in"
    leave-from-class="opacity-100 scale-100"
    leave-to-class="opacity-0 scale-90"
  >
    <div v-if="show" class="fixed bottom-6 left-6 z-50 max-w-sm w-full bg-white rounded-2xl shadow-2xl border border-teal-50 p-4 flex items-start gap-4 ring-1 ring-black/5">
      <div class="flex-shrink-0 bg-teal-50 w-10 h-10 rounded-xl flex items-center justify-center">
        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-teal-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
        </svg>
      </div>
      
      <div class="flex-grow">
        <h4 class="text-gray-900 font-bold text-sm">{{ title }}</h4>
        <p class="text-gray-500 text-xs mt-1 leading-relaxed">{{ message }}</p>
      </div>

      <button @click="emit('close')" class="flex-shrink-0 text-gray-300 hover:text-gray-500 p-1">
        <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </div>
  </Transition>
</template>
