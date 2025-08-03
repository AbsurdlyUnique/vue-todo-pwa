<script setup lang="ts">
import {ref, computed} from "vue";
import { useHead } from "@vueuse/head";
import TaskFormComponent from "./components/TaskFormComponent.vue";
import TaskList from "./components/TaskList.vue";
import EmptyState from "./components/EmptyState.vue";
import type {Task} from "./types";

const tasks = ref<Task[]>([])

function addTask(newTask: string) {
  tasks.value.push({id: crypto.randomUUID(), title: newTask, completed: false})
}

function deleteTask(taskId: string) {
  tasks.value = tasks.value.filter(task => task.id !== taskId)
}

function updateTask(taskId: string, newTitle: string) {
  const task = tasks.value.find(t => t.id === taskId)
  if (task) {
    task.title = newTitle
  }
}

// Vue Meta configuration
const pageTitle = computed(() => {
  const taskCount = tasks.value.length
  return taskCount > 0 
    ? `Todo App (${taskCount} ${taskCount === 1 ? 'task' : 'tasks'})`
    : 'Todo App - Organize your tasks'
})

useHead({
  title: pageTitle,
  meta: [
    {
      name: 'description',
      content: 'A simple and efficient todo application built with Vue.js. Organize your tasks and boost your productivity.'
    },
    {
      name: 'keywords',
      content: 'todo, tasks, productivity, vue, javascript, task manager'
    },
    {
      name: 'author',
      content: 'Todo App'
    },
    {
      property: 'og:title',
      content: pageTitle
    },
    {
      property: 'og:description',
      content: 'A simple and efficient todo application built with Vue.js'
    },
    {
      property: 'og:type',
      content: 'website'
    },
    {
      name: 'twitter:card',
      content: 'summary'
    },
    {
      name: 'twitter:title',
      content: pageTitle
    },
    {
      name: 'twitter:description',
      content: 'A simple and efficient todo application built with Vue.js'
    }
  ]
})
</script>

<template>
  <div class="app-container">
    <a href="#main-content" class="skip-link">Skip to main content</a>
    <header class="app-header" role="banner">
      <div class="header-content">
        <h1 class="app-title">Todo Application</h1>
        <p class="app-subtitle">Organize your tasks efficiently</p>
      </div>
    </header>
    <main id="main-content" class="main-content" role="main">
      <div class="content-wrapper">
        <!-- Task Form Section -->
        <section class="form-section" aria-labelledby="form-heading">
          <h2 id="form-heading" class="sr-only">Add New Task</h2>
          <TaskFormComponent @add-task="addTask"/>
        </section>
        
        <!-- Task List Section -->
        <section class="tasks-section" aria-labelledby="tasks-heading">
          <div class="tasks-header">
            <h2 id="tasks-heading" class="tasks-title">Your Tasks</h2>
            <span class="tasks-count" aria-label="Task count">{{tasks.length }} {{ tasks.length === 1 ? 'task' : 'tasks' }}</span>
          </div>
          <div class="tasks-container" role="region" aria-labelledby="tasks-heading" aria-live="polite">
            <EmptyState v-if="tasks.length === 0" />
            <TaskList 
              v-else 
              :tasks="tasks" 
              @delete-task="deleteTask"
              @update-task="updateTask"
            />
          </div>
        </section>
      </div>
    </main>
    <footer class="app-footer" role="contentinfo">
      <div class="footer-content">
        <p>&copy; 2025 Todo App - Built with Vue.js</p>
      </div>
    </footer>
  </div>
</template>

<style scoped>
/* ===================================
   ACCESSIBILITY UTILITIES
   =================================== */
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}

.skip-link {
  position: absolute;
  top: -40px;
  left: 6px;
  background: #0f172a;
  color: #ffffff;
  padding: 8px 16px;
  text-decoration: none;
  border-radius: 4px;
  font-weight: 600;
  font-size: 0.875rem;
  z-index: 1000;
  transition: top 0.3s;
}

.skip-link:focus {
  top: 6px;
  outline: 2px solid #ffffff;
  outline-offset: 2px;
}

/* ===================================
   BASE LAYOUT & CONTAINER STYLES
   =================================== */
.app-container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background: linear-gradient(135deg, #f8fafc 0%, #f1f5f9 100%);
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
}

.main-content {
  flex: 1;
  padding: 2rem;
  position: relative;
}

.content-wrapper {
  width: 100%;
  max-width: 64rem;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 2.5rem;
}

/* ===================================
   HEADER SECTION STYLES
   =================================== */
.app-header {
  background: rgba(255, 255, 255, 0.8);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid #e2e8f0;
  padding: 3rem 2rem 2rem;
  text-align: center;
  position: relative;
}

.header-content {
  max-width: 48rem;
  margin: 0 auto;
}

.app-title {
  color: #0f172a;
  font-size: 3rem;
  font-weight: 800;
  margin: 0 0 0.5rem 0;
  letter-spacing: -0.05em;
  line-height: 1.1;
}

.app-subtitle {
  color: #64748b;
  font-size: 1.125rem;
  font-weight: 400;
  margin: 0;
  letter-spacing: -0.025em;
}

/* ===================================
   FOOTER SECTION STYLES
   =================================== */
.app-footer {
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(10px);
  color: #64748b;
  text-align: center;
  padding: 2rem;
  font-size: 0.875rem;
  border-top: 1px solid #e2e8f0;
}

.footer-content {
  max-width: 48rem;
  margin: 0 auto;
}

.footer-content p {
  margin: 0;
  font-weight: 500;
}

/* ===================================
   FORM SECTION STYLES
   =================================== */
.form-section {
  width: 100%;
}

/* ===================================
   TASKS SECTION STYLES
   =================================== */
.tasks-section {
  width: 100%;
}

.tasks-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
  padding: 0 0.5rem;
}

.tasks-title {
  font-size: 1.5rem;
  font-weight: 600;
  color: #0f172a;
  margin: 0;
  letter-spacing: -0.025em;
}

.tasks-count {
  background: #f8fafc;
  color: #64748b;
  padding: 0.5rem 1rem;
  border: 1px solid #e2e8f0;
  font-size: 0.875rem;
  font-weight: 600;
}

.tasks-container {
  background: #ffffff;
  background-image: 
    radial-gradient(circle, #cbd5e1 1.5px, transparent 1.5px);
  background-size: 16px 16px;
  border: 2px solid #e2e8f0;
  border-radius: 0.75rem;
  min-height: 18rem;
  padding: 1.5rem;
  position: relative;
}


/* ===================================
   RESPONSIVE STYLES
   =================================== */

/* iPad and Tablet Styles */
@media (max-width: 1024px) and (min-width: 769px) {
  .content-wrapper {
    max-width: 56rem;
    gap: 2rem;
  }
  
  .main-content {
    padding: 1.5rem;
  }
  
  .tasks-container {
    min-height: 16rem;
    padding: 1.25rem;
  }
  
  .tasks-placeholder {
    height: 13rem;
  }
}

/* Mobile and Small Tablet Styles */
@media (max-width: 768px) {
  .app-title {
    font-size: 2.25rem;
  }
  
  .app-subtitle {
    font-size: 1rem;
  }
  
  .main-content {
    padding: 1rem;
  }
  
  .app-header {
    padding: 2rem 1rem 1.5rem;
  }
  
  .content-wrapper {
    max-width: 100%;
    gap: 1.5rem;
  }
  
  .tasks-title {
    font-size: 1.25rem;
  }
  
  .tasks-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.5rem;
  }
  
  .tasks-container {
    min-height: 14rem;
    padding: 1rem;
  }
  
  .tasks-placeholder {
    height: 12rem;
  }
}

/* Small Mobile Styles */
@media (max-width: 480px) {
  .app-title {
    font-size: 2rem;
  }
  
  .content-wrapper {
    gap: 1rem;
  }
  
  .tasks-container {
    min-height: 12rem;
    padding: 0.75rem;
  }
  
  .tasks-placeholder {
    height: 10rem;
  }
}
</style>