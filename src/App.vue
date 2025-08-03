<script setup lang="ts">
import {ref} from "vue";
import TaskFormComponent from "./components/TaskFormComponent.vue";

const message = ref("Hello, World!")
</script>

<template>
  <div class="app-container">
    <header class="app-header">
      <div class="header-content">
        <h1 class="app-title">Todo Application</h1>
        <p class="app-subtitle">Organize your tasks efficiently</p>
      </div>
    </header>
    <main class="main-content">
      <div class="content-wrapper">
        <TaskFormComponent :message="message"/>
      </div>
    </main>
    <footer class="app-footer">
      <div class="footer-content">
        <p>&copy; 2025 Todo App - Built with Vue.js</p>
      </div>
    </footer>
  </div>
</template>

<style scoped>
.app-container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background: linear-gradient(135deg, #f8fafc 0%, #f1f5f9 100%);
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
}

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

.main-content {
  flex: 1;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 4rem 2rem;
  position: relative;
}

.content-wrapper {
  width: 100%;
  max-width: 32rem;
  position: relative;
}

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

@media (max-width: 640px) {
  .app-title {
    font-size: 2.25rem;
  }
  
  .app-subtitle {
    font-size: 1rem;
  }
  
  .main-content {
    padding: 2rem 1rem;
  }
  
  .app-header {
    padding: 2rem 1rem 1.5rem;
  }
}
</style>