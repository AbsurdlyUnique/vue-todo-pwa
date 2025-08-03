<script setup lang="ts">
import { CheckSquare } from "lucide-vue-next";
</script>

<template>
  <div class="tasks-placeholder">
    <div class="empty-state">
      <CheckSquare :size="48" class="empty-icon" aria-hidden="true" />
      <h3 class="empty-title">No tasks yet</h3>
      <p class="empty-description">Add your first task above to get started organizing your day</p>
    </div>
  </div>
</template>

<style scoped>
/* ===================================
   EMPTY STATE STYLES
   =================================== */
.tasks-placeholder {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 15rem;
}

.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: 1rem;
}

.empty-icon {
  color: #cbd5e1;
  opacity: 0.8;
}

.empty-title {
  color: #64748b;
  font-size: 1.25rem;
  font-weight: 600;
  margin: 0;
  letter-spacing: -0.025em;
}

.empty-description {
  color: #64748b;
  font-size: 0.875rem;
  font-weight: 400;
  margin: 0;
  max-width: 20rem;
  line-height: 1.5;
}

/* ===================================
   RESPONSIVE STYLES
   =================================== */

/* iPad and Tablet Styles */
@media (max-width: 1024px) and (min-width: 769px) {
  .tasks-placeholder {
    height: 13rem;
  }
}

/* Mobile and Small Tablet Styles */
@media (max-width: 768px) {
  .tasks-placeholder {
    height: 12rem;
  }
}

/* Small Mobile Styles */
@media (max-width: 480px) {
  .tasks-placeholder {
    height: 10rem;
  }
}
</style>