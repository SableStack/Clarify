<template>
  <div id="app" class="bg-gray-50 min-h-screen font-inter text-gray-800 antialiased">
    
    <header class="bg-white shadow-sm sticky top-0 z-10">
      <div class="max-w-8xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-16">
          <div class="flex items-center">
            <h1 class="text-2xl font-extrabold text-blue-600 tracking-tight">
              Clarify <span class="text-gray-900">Dashboard</span>
            </h1>
          </div>
          <div class="flex items-center space-x-4">
            <button class="flex items-center px-3 py-1.5 border border-gray-300 text-sm font-medium rounded-md text-gray-700 hover:bg-gray-100 transition duration-150">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 mr-1" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="4" width="18" height="18" rx="2" ry="2"></rect><line x1="16" y1="2" x2="16" y2="6"></line><line x1="8" y1="2" x2="8" y2="6"></line><line x1="3" y1="10" x2="21" y2="10"></line></svg>
              Sync Calendar
            </button>
            <div class="flex items-center space-x-2">
                <img src="https://i.pravatar.cc/150?img=1" alt="User Avatar" class="h-8 w-8 rounded-full border-2 border-blue-500">
                <span class="text-sm font-medium hidden sm:inline">User Name</span>
            </div>
          </div>
        </div>
      </div>
    </header>

    <main class="max-w-8xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
      
      <section class="grid grid-cols-1 lg:grid-cols-3 gap-8 mb-10">
        
        <div class="lg:col-span-2">
          <TaskPipeline />
        </div>

        <div class="lg:col-span-1">
          <WhyReminder />
        </div>
      </section>

      <section>
        <div class="bg-white p-6 rounded-xl shadow-lg border border-gray-200">
            <h2 class="text-3xl font-bold text-gray-900 mb-6 border-b pb-3 flex items-center">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-7 w-7 mr-2 text-blue-600" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 2v20M17 5H9.5a3.5 3.5 0 0 0 0 7h5a3.5 3.5 0 0 1 0 7H6"/></svg>
                Goal Mapping Interface (The 5-Year Vision)
            </h2>
            <GoalBuilder />
        </div>
      </section>

    </main>

  </div>
</template>

<script setup>
// Importing placeholder components for a full Vue setup
import TaskPipeline from './components/TaskPipeline.vue'
import WhyReminder from './components/WhyReminder.vue'
import GoalBuilder from './components/GoalBuilder.vue'

// Since this is a simple static setup, no complex logic is needed here.
// The real complexity will live inside the GoalBuilder and TaskPipeline components.
</script>

<style>
/* Basic styling for Inter font (replace with your actual font import in index.html or CSS file) */
.font-inter {
    font-family: 'Inter', sans-serif;
}
</style>