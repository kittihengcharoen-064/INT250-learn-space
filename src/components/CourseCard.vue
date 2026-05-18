<script setup>
defineProps({
  course: {
    type: Object,
    required: true
  }
});

defineEmits(['view-details', 'submit-assignment']);
</script>

<template>
  <div class="bg-white rounded-2xl p-6 shadow-sm border border-gray-100 flex flex-col h-full transition-all hover:shadow-md">
    <div class="flex justify-between items-start mb-4">
      <span class="px-3 py-1 bg-purple-100 text-purple-700 text-xs font-bold rounded-full uppercase tracking-wider">
        {{ course.code }}
      </span>
      <span class="text-green-600 text-xs font-medium bg-green-50 px-2 py-1 rounded-md border border-green-100">
        {{ course.status }}
      </span>
    </div>
    
    <h3 class="text-xl font-bold text-gray-900 mb-2">{{ course.title }}</h3>
    <p class="text-gray-500 text-sm mb-6 line-clamp-2 flex-grow">
      {{ course.description }}
    </p>

    <div class="mb-6">
      <div class="flex justify-between text-xs font-medium text-gray-500 mb-2">
        <span>Progress</span>
        <span>{{ course.progress }}%</span>
      </div>
      <div class="w-full bg-gray-100 rounded-full h-2">
        <div 
          class="bg-purple-600 h-2 rounded-full transition-all duration-500" 
          :style="{ width: course.progress + '%' }"
        ></div>
      </div>
    </div>

    <div class="flex flex-col sm:flex-row gap-3">
      <button 
        @click="$emit('view-details', course)"
        class="flex-1 px-4 py-2 text-sm font-semibold text-purple-600 border border-purple-200 rounded-xl hover:bg-purple-50 transition-colors"
      >
        View Course Details
      </button>
      <button 
        @click="$emit('submit-assignment', course)"
        class="flex-1 px-4 py-2 text-sm font-semibold text-white bg-purple-600 rounded-xl hover:bg-purple-700 transition-colors shadow-sm"
      >
        Submit Assignment
      </button>
    </div>
  </div>
</template>
