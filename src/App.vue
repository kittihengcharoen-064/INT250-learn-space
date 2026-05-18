<script setup>
import { ref, reactive } from 'vue'
import AppNavbar from './components/AppNavbar.vue'
import StarCard from './components/StarCard.vue'
import CourseCard from './components/CourseCard.vue'
import CourseModal from './components/CourseModal.vue'
import ToastNotification from './components/ToastNotification.vue'

// Stats Data
const stats = [
  { label: 'Active Courses', value: 3 },
  { label: 'Pending Assignments', value: 2 },
  { label: 'Completed Tasks', value: 8 },
  { label: 'Overall Progress', value: '72%' }
]

// Courses Data
const courses = [
  {
    id: 1,
    code: 'INT250',
    status: 'In Progress',
    title: 'CSS Framework',
    description: 'Learn how to build responsive and interactive web applications using Vue.js and Tailwind CSS.',
    progress: 72
  },
  {
    id: 2,
    code: 'INT161',
    status: 'In Progress',
    title: 'Object-Oriented Programming',
    description: 'Practice Java programming, object-oriented design, and software development principles.',
    progress: 58
  }
]

// Modal State
const isModalOpen = ref(false)
const selectedCourse = ref(null)

const openCourseDetails = (course) => {
  selectedCourse.value = course
  isModalOpen.value = true
}

const closeModal = () => {
  isModalOpen.value = false
}

// Toast State
const isToastVisible = ref(false)
let toastTimeout = null

const submitAssignment = (course) => {
  isToastVisible.value = true
  
  if (toastTimeout) clearTimeout(toastTimeout)
  toastTimeout = setTimeout(() => {
    isToastVisible.value = false
  }, 4000)
}
</script>

<template>
  <div class="min-h-screen bg-gray-50 text-gray-900 font-sans selection:bg-purple-100 selection:text-purple-900">
    <AppNavbar />

    <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8 space-y-12">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-gradient-to-br from-purple-600 to-indigo-700 rounded-[2.5rem] p-8 md:p-12 text-white shadow-2xl shadow-purple-200">
        <div class="relative z-10 max-w-2xl">
          <p class="text-purple-100 font-medium mb-4 flex items-center gap-2">
            Welcome back, Student 👋
          </p>
          <h2 class="text-4xl md:text-5xl font-extrabold mb-6 leading-tight">
            Continue your learning journey today.
          </h2>
          <p class="text-purple-100 text-lg mb-10 leading-relaxed opacity-90">
            Track your courses, review assignments, and monitor your learning progress in one place.
          </p>
          <button class="px-8 py-4 bg-white text-purple-700 font-bold rounded-2xl hover:bg-purple-50 transition-all transform hover:scale-105 active:scale-95 shadow-lg">
            View My Courses
          </button>
        </div>
        
        <!-- Decorative background elements -->
        <div class="absolute -right-20 -top-20 w-80 h-80 bg-white/10 rounded-full blur-3xl"></div>
        <div class="absolute -right-10 -bottom-10 w-60 h-60 bg-purple-400/20 rounded-full blur-2xl"></div>
      </section>

      <!-- Stats Section -->
      <section>
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
          <StarCard 
            v-for="stat in stats" 
            :key="stat.label" 
            :label="stat.label" 
            :value="stat.value" 
          />
        </div>
      </section>

      <!-- My Courses Section -->
      <section class="space-y-8">
        <div>
          <h2 class="text-3xl font-extrabold text-gray-900 tracking-tight">My Courses</h2>
          <p class="text-gray-500 mt-2 text-lg">Review your course progress and assignment status.</p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
          <CourseCard 
            v-for="course in courses" 
            :key="course.id" 
            :course="course"
            @view-details="openCourseDetails"
            @submit-assignment="submitAssignment"
          />
        </div>
      </section>
    </main>

    <!-- Modal -->
    <CourseModal 
      :is-open="isModalOpen" 
      :course="selectedCourse" 
      @close="closeModal" 
    />

    <!-- Toast -->
    <ToastNotification 
      :show="isToastVisible"
      title="Assignment submitted"
      message="Great work! Your assignment is now submitted successfully."
      @close="isToastVisible = false"
    />
  </div>
</template>

<style>
/* Global smooth scrolling */
html {
  scroll-behavior: smooth;
}
</style>
