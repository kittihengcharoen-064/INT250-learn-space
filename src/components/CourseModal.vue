<script setup>
defineProps({
  isOpen: Boolean,
  course: Object
});

defineEmits(['close']);
</script>

<template>
  <Transition
    enter-active-class="transition duration-300 ease-out"
    enter-from-class="opacity-0"
    enter-to-class="opacity-100"
    leave-active-class="transition duration-200 ease-in"
    leave-from-class="opacity-100"
    leave-to-class="opacity-0"
  >
    <div v-if="isOpen" class="fixed inset-0 z-50 flex items-center justify-center p-4">
      <!-- Backdrop -->
      <div 
        @click.self="$emit('close')" 
        class="fixed inset-0 bg-black/40 backdrop-blur-sm"
      ></div>

      <!-- Modal Container -->
      <Transition
        enter-active-class="transition duration-300 ease-out"
        enter-from-class="translate-y-12 scale-95 opacity-0"
        enter-to-class="translate-y-0 scale-100 opacity-100"
        leave-active-class="transition duration-200 ease-in"
        leave-from-class="translate-y-0 scale-100 opacity-100"
        leave-to-class="translate-y-12 scale-95 opacity-0"
      >
        <div v-if="isOpen && course" class="relative bg-white rounded-3xl shadow-2xl w-full max-w-xl overflow-hidden">
          <!-- Close button top-right -->
          <button 
            @click="$emit('close')"
            class="absolute top-4 right-4 text-gray-400 hover:text-gray-600 transition-colors p-2"
          >
            <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
            </svg>
          </button>

          <div class="p-8">
            <span class="px-3 py-1 bg-purple-100 text-purple-700 text-xs font-bold rounded-full uppercase tracking-wider mb-4 inline-block">
              {{ course.code }}
            </span>
            <h2 class="text-3xl font-extrabold text-gray-900 mb-4">{{ course.title }}</h2>
            <p class="text-gray-600 leading-relaxed mb-8">
              {{ course.description }}
            </p>

            <div class="mb-10">
              <div class="flex justify-between text-sm font-bold text-gray-700 mb-3">
                <span>Course Completion</span>
                <span class="text-purple-600">{{ course.progress }}%</span>
              </div>
              <div class="w-full bg-gray-100 rounded-full h-3">
                <div 
                  class="bg-purple-600 h-3 rounded-full transition-all duration-700" 
                  :style="{ width: course.progress + '%' }"
                ></div>
              </div>
            </div>

            <div class="flex flex-col sm:flex-row gap-4 pt-4 border-t border-gray-100">
              <button 
                @click="$emit('close')"
                class="flex-1 px-6 py-3 font-bold text-gray-600 bg-gray-50 rounded-2xl hover:bg-gray-100 transition-colors"
              >
                Close
              </button>
              <button 
                class="flex-1 px-6 py-3 font-bold text-white bg-purple-600 rounded-2xl hover:bg-purple-700 transition-colors shadow-lg shadow-purple-200"
              >
                Start Learning
              </button>
            </div>
          </div>
        </div>
      </Transition>
    </div>
  </Transition>
</template>
