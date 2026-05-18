<script setup>
import { ref } from 'vue'
import UserDropdown from './UserDropdown.vue'

const isDropdownOpen = ref(false)
const toggleDropdown = () => {
  isDropdownOpen.value = !isDropdownOpen.value
}
</script>

<template>
  <nav class="bg-white border-b border-gray-100 sticky top-0 z-40">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex justify-between h-16 items-center">
        <!-- Logo Area -->
        <div class="flex items-center gap-3">
          <div class="bg-purple-600 w-10 h-10 rounded-lg flex items-center justify-center text-white font-bold text-xl">
            LS
          </div>
          <div class="hidden sm:block">
            <h1 class="text-gray-900 font-bold text-lg leading-tight">LearnSpace</h1>
            <p class="text-gray-500 text-xs">Student Dashboard</p>
          </div>
        </div>

        <!-- Links (Desktop) -->
        <div class="hidden md:flex items-center space-x-8">
          <a href="#" class="text-purple-600 font-medium border-b-2 border-purple-600 px-1 py-5">Dashboard</a>
          <a href="#" class="text-gray-500 hover:text-gray-700 font-medium px-1 py-5">Courses</a>
          <a href="#" class="text-gray-500 hover:text-gray-700 font-medium px-1 py-5">Assignments</a>
          <a href="#" class="text-gray-500 hover:text-gray-700 font-medium px-1 py-5">Progress</a>
        </div>

        <!-- User Menu -->
        <div class="relative">
          <button 
            @click="toggleDropdown"
            class="flex items-center gap-2 text-gray-700 hover:bg-gray-50 px-3 py-2 rounded-lg transition-colors"
          >
            <span class="font-medium text-sm">ST Student</span>
            <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 text-gray-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
            </svg>
          </button>
          
          <UserDropdown :is-open="isDropdownOpen" @close="isDropdownOpen = false" />
        </div>
      </div>
    </div>
  </nav>
</template>
