<script setup lang="ts">
import {ref} from "vue";

defineProps<{
  message: string
}>()

const newTask = ref("")

function formSubmit() {
  console.log(newTask.value)
}
</script>

<template>
  <div class="form-container">
    <div class="form-header">
      <h2 class="form-title">{{ message }}</h2>
      <p class="form-description">Add a new task to your list</p>
    </div>
    
    <form @submit.prevent="formSubmit" class="task-form">
      <div class="form-group">
        <label for="newTask" class="form-label">Task Description</label>
        <div class="input-wrapper">
          <input 
            id="newTask"
            v-model="newTask" 
            name="newTask" 
            type="text" 
            class="form-input" 
            placeholder="What needs to be done?"
            required
          >
        </div>
      </div>
      
      <div class="form-actions">
        <button type="submit" class="submit-button" :disabled="!newTask.trim()">
          <span class="button-text">Add Task</span>
        </button>
      </div>
    </form>
  </div>
</template>

<style scoped>
.form-container {
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  border: 1px solid #e2e8f0;
  padding: 2.5rem;
  border-radius: 1rem;
  box-shadow: 
    0 10px 25px -5px rgba(0, 0, 0, 0.1),
    0 4px 6px -2px rgba(0, 0, 0, 0.05);
  width: 100%;
  max-width: 32rem;
  position: relative;
}

.form-header {
  text-align: center;
  margin-bottom: 2rem;
  padding-bottom: 1.5rem;
  border-bottom: 1px solid #f1f5f9;
}

.form-title {
  font-size: 2rem;
  font-weight: 700;
  color: #0f172a;
  margin: 0 0 0.5rem 0;
  letter-spacing: -0.025em;
  line-height: 1.2;
}

.form-description {
  color: #64748b;
  font-size: 1rem;
  font-weight: 400;
  margin: 0;
  letter-spacing: -0.01em;
}

.task-form {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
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

.input-wrapper {
  position: relative;
}

.form-input {
  width: 100%;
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
  color: #94a3b8;
  font-weight: 400;
}

.form-input:focus {
  outline: none;
  border-color: #3b82f6;
  box-shadow: 
    0 0 0 3px rgba(59, 130, 246, 0.1),
    0 4px 6px -1px rgba(0, 0, 0, 0.1);
  transform: translateY(-1px);
}

.form-input:valid {
  border-color: #10b981;
}

.form-actions {
  display: flex;
  justify-content: center;
  margin-top: 1rem;
}

.submit-button {
  background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
  color: #ffffff;
  padding: 1rem 2rem;
  border-radius: 0.75rem;
  border: none;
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

.submit-button:disabled {
  background: #e2e8f0;
  color: #94a3b8;
  cursor: not-allowed;
  transform: none;
  box-shadow: none;
}

.button-text {
  position: relative;
  z-index: 1;
}

@media (max-width: 640px) {
  .form-container {
    padding: 2rem 1.5rem;
    margin: 1rem;
  }
  
  .form-title {
    font-size: 1.75rem;
  }
  
  .form-input {
    padding: 0.875rem 1rem;
  }
  
  .submit-button {
    padding: 0.875rem 1.75rem;
  }
}
</style>