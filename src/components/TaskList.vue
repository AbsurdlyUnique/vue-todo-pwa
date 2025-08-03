<script setup lang="ts">
import { ref } from "vue";
import type { Task } from "../types";
import { Edit, Trash2 } from "lucide-vue-next";

interface Props {
  tasks: Task[]
}

const { tasks } = defineProps<Props>();

const emit = defineEmits<{
  deleteTask: [taskId: string]
  updateTask: [taskId: string, newTitle: string]
}>();

const editingTaskId = ref<string | null>(null)
const editingTaskTitle = ref("")

function startEditTask(task: Task) {
  editingTaskId.value = task.id
  editingTaskTitle.value = task.title
}

function saveEditTask() {
  if (editingTaskId.value && editingTaskTitle.value.trim()) {
    emit('updateTask', editingTaskId.value, editingTaskTitle.value.trim())
  }
  cancelEditTask()
}

function cancelEditTask() {
  editingTaskId.value = null
  editingTaskTitle.value = ""
}

function deleteTask(taskId: string) {
  emit('deleteTask', taskId)
}
</script>

<template>
  <div class="task-list">
    <!-- Task list items -->
    <div v-for="task in tasks" :key="task.id" class="task-item">
      <div class="task-content">
        <input 
          type="checkbox" 
          :id="`task-${task.id}`"
          v-model="task.completed"
          class="task-checkbox"
        />
        <div class="task-text-container" v-if="editingTaskId !== task.id">
          <label :for="`task-${task.id}`" class="task-label">
            {{ task.title }}
          </label>
        </div>
        <div class="task-edit-container" v-else>
          <input 
            v-model="editingTaskTitle"
            @keyup.enter="saveEditTask"
            @keyup.escape="cancelEditTask"
            class="task-edit-input"
            type="text"
            :aria-label="`Edit task: ${task.title}`"
          />
        </div>
        <div class="task-actions">
          <template v-if="editingTaskId !== task.id">
            <button 
              @click="startEditTask(task)"
              class="task-action-btn edit-btn"
              :aria-label="`Edit task: ${task.title}`"
            >
              <Edit :size="16" />
            </button>
            <button 
              @click="deleteTask(task.id)"
              class="task-action-btn delete-btn"
              :aria-label="`Delete task: ${task.title}`"
            >
              <Trash2 :size="16" />
            </button>
          </template>
          <template v-else>
            <button 
              @click="saveEditTask"
              class="task-action-btn save-btn"
              aria-label="Save changes"
            >
              Save
            </button>
            <button 
              @click="cancelEditTask"
              class="task-action-btn cancel-btn"
              aria-label="Cancel editing"
            >
              Cancel
            </button>
          </template>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* ===================================
   TASK ITEM STYLES
   =================================== */
.task-item {
  background: rgba(255, 255, 255, 0.8);
  border: 1px solid #e2e8f0;
  border-radius: 0.5rem;
  padding: 1rem;
  margin-bottom: 0.75rem;
  transition: all 0.2s ease;
}

.task-item:hover {
  background: rgba(255, 255, 255, 0.95);
  border-color: #cbd5e1;
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
}

.task-content {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.task-text-container {
  flex: 1;
}

.task-edit-container {
  flex: 1;
}

.task-edit-input {
  width: 100%;
  padding: 0.5rem;
  border: 2px solid #3b82f6;
  border-radius: 0.25rem;
  font-size: 1rem;
  font-weight: 500;
  color: #1e293b;
  background: #ffffff;
}

.task-edit-input:focus {
  outline: 2px solid #3b82f6;
  outline-offset: 2px;
}

.task-actions {
  display: flex;
  gap: 0.5rem;
  align-items: center;
}

.task-action-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 0.5rem;
  border: none;
  border-radius: 0.25rem;
  cursor: pointer;
  transition: all 0.2s ease;
  font-size: 0.75rem;
  font-weight: 500;
}

.edit-btn {
  background: #f8fafc;
  color: #64748b;
  border: 1px solid #e2e8f0;
}

.edit-btn:hover {
  background: #3b82f6;
  color: #ffffff;
  border-color: #3b82f6;
}

.delete-btn {
  background: #f8fafc;
  color: #64748b;
  border: 1px solid #e2e8f0;
}

.delete-btn:hover {
  background: #ef4444;
  color: #ffffff;
  border-color: #ef4444;
}

.save-btn {
  background: #10b981;
  color: #ffffff;
  border: 1px solid #10b981;
  padding: 0.5rem 0.75rem;
}

.save-btn:hover {
  background: #059669;
  border-color: #059669;
}

.cancel-btn {
  background: #6b7280;
  color: #ffffff;
  border: 1px solid #6b7280;
  padding: 0.5rem 0.75rem;
}

.cancel-btn:hover {
  background: #4b5563;
  border-color: #4b5563;
}

.task-action-btn:focus {
  outline: 2px solid #3b82f6;
  outline-offset: 2px;
}

.task-checkbox {
  width: 1.25rem;
  height: 1.25rem;
  border: 2px solid #cbd5e1;
  border-radius: 0.25rem;
  cursor: pointer;
  transition: all 0.2s ease;
}

.task-checkbox:checked {
  background-color: #3b82f6;
  border-color: #3b82f6;
}

.task-checkbox:focus {
  outline: 2px solid #3b82f6;
  outline-offset: 2px;
}

.task-label {
  flex: 1;
  font-size: 1rem;
  font-weight: 500;
  color: #1e293b;
  cursor: pointer;
  transition: all 0.2s ease;
}

.task-checkbox:checked + .task-text-container .task-label {
  text-decoration: line-through;
  color: #64748b;
}
</style>