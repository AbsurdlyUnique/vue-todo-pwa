<script setup lang="ts">
import {ref} from "vue";

const emit = defineEmits<{
  addTask: [newTask: string]
}>();

const newTask = ref("")

function formSubmit() {
  emit("addTask", newTask.value)
}
</script>

<template>
  <form @submit.prevent="formSubmit" class="task-form" role="form" aria-label="Add new task form">
    <div class="form-group">
      <label for="newTask" class="form-label">Add a new task</label>
      <div class="input-row">
        <input 
          id="newTask"
          v-model="newTask" 
          name="newTask" 
          type="text" 
          class="form-input" 
          placeholder="What needs to be done?"
          aria-describedby="task-help"
          aria-required="true"
          autocomplete="off"
          required
        >
        <button 
          type="submit" 
          class="submit-button" 
          :disabled="!newTask.trim()"
          :aria-label="newTask.trim() ? `Add task: ${newTask}` : 'Add task (enter task description first)'"
        >
          <span class="button-text">Add Task</span>
        </button>
      </div>
      <div id="task-help" class="sr-only">
        Enter a description for your new task and press Add Task button or Enter key to add it to your list.
      </div>
    </div>
  </form>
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

.task-form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.form-label {
  color: #374151;
  font-weight: 600;
  font-size: 0.875rem;
  letter-spacing: -0.01em;
}

.input-row {
  display: flex;
  gap: 1rem;
  align-items: stretch;
}

.form-input {
  flex: 1;
  padding: 1rem 1.25rem;
  background-color: #ffffff;
  border: 2px solid #e2e8f0;
  border-radius: 0.75rem;
  color: #0f172a;
  font-size: 1rem;
  font-weight: 400;
  transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
  box-shadow: 0 1px 2px 0 rgba(0, 0, 0, 0.05);
  box-sizing: border-box;
}

.form-input::placeholder {
  color: #6b7280;
  font-weight: 400;
}

.form-input:focus {
  outline: 2px solid #3b82f6;
  outline-offset: 2px;
  border-color: #3b82f6;
  box-shadow: 
    0 0 0 3px rgba(59, 130, 246, 0.1),
    0 4px 6px -1px rgba(0, 0, 0, 0.1);
  transform: translateY(-1px);
}

.form-input:focus-visible {
  outline: 2px solid #3b82f6;
  outline-offset: 2px;
}

.form-input:valid {
  border-color: #10b981;
}

.submit-button {
  background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
  color: #ffffff;
  padding: 1rem 1.5rem;
  border: none;
  border-radius: 0.75rem;
  cursor: pointer;
  font-weight: 600;
  font-size: 1rem;
  letter-spacing: -0.01em;
  transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
  box-shadow: 
    0 4px 6px -1px rgba(0, 0, 0, 0.1),
    0 2px 4px -1px rgba(0, 0, 0, 0.06);
  position: relative;
  overflow: hidden;
  white-space: nowrap;
}

.submit-button:hover:not(:disabled) {
  background: linear-gradient(135deg, #1e293b 0%, #334155 100%);
  transform: translateY(-2px);
  box-shadow: 
    0 10px 15px -3px rgba(0, 0, 0, 0.1),
    0 4px 6px -2px rgba(0, 0, 0, 0.05);
}

.submit-button:active:not(:disabled) {
  transform: translateY(0);
  box-shadow: 
    0 4px 6px -1px rgba(0, 0, 0, 0.1),
    0 2px 4px -1px rgba(0, 0, 0, 0.06);
}

.submit-button:focus {
  outline: 3px solid #3b82f6;
  outline-offset: 2px;
  box-shadow: 
    0 0 0 1px #ffffff,
    0 4px 6px -1px rgba(0, 0, 0, 0.1),
    0 2px 4px -1px rgba(0, 0, 0, 0.06);
}

.submit-button:focus-visible {
  outline: 3px solid #3b82f6;
  outline-offset: 2px;
  box-shadow: 
    0 0 0 1px #ffffff,
    0 4px 6px -1px rgba(0, 0, 0, 0.1),
    0 2px 4px -1px rgba(0, 0, 0, 0.06);
}

.submit-button:disabled {
  background: #e2e8f0;
  color: #94a3b8;
  cursor: not-allowed;
  transform: none;
  box-shadow: none;
}

.submit-button:disabled:focus {
  outline: 2px solid #94a3b8;
  outline-offset: 2px;
}

.button-text {
  position: relative;
  z-index: 1;
}

@media (max-width: 640px) {
  .input-row {
    flex-direction: column;
    gap: 0.75rem;
  }
  
  .form-input {
    padding: 0.875rem 1rem;
  }
  
  .submit-button {
    padding: 0.875rem 1.75rem;
  }
}
</style>