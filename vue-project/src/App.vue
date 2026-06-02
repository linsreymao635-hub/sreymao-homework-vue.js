<script setup>
import { ref, computed } from 'vue'

const taskTitle = ref('')
const taskPriority = ref('Low')
const tasks = ref([])

const addTask = () => {
  if (!taskTitle.value.trim()) return

  tasks.value.push({
    id: Date.now(),
    title: taskTitle.value,
    priority: taskPriority.value,
    done: false
  })

  taskTitle.value = ''
  taskPriority.value = 'Low'
}

const doneCount = computed(() => tasks.value.filter(task => task.done).length)
</script>

<template>
  <div class="container">
    <h2>Task Manager</h2>

    <div class="form">
      <input
        v-model="taskTitle"
        @keyup.enter="addTask"
        placeholder="Enter task"
      />

      <select v-model="taskPriority">
        <option>Low</option>
        <option>Medium</option>
        <option>High</option>
      </select>

      <button @click="addTask">
        Add Task
      </button>
    </div>

    <p class="summary">
      {{ doneCount }} of {{ tasks.length }} done
    </p>

    <table class="task-table">
      <thead>
        <tr>
          <th>Done</th>
          <th>Task</th>
          <th>Priority</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="task in tasks" :key="task.id">
          <td class="done-cell">
            <input type="checkbox" v-model="task.done" />
          </td>
          <td>
            <span :class="{ completed: task.done }">{{ task.title }}</span>
          </td>
          <td>
            <span
              class="badge"
              :class="{
                low: task.priority === 'Low',
                medium: task.priority === 'Medium',
                high: task.priority === 'High'
              }"
            >
              {{ task.priority }}
            </span>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<style scoped>
.container {
  max-width: 700px;
  margin: auto;
  padding: 20px;
}

.form {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-bottom: 20px;
}

.form input,
.form select,
.form button {
  padding: 10px;
  font-size: 1rem;
}

button {
  cursor: pointer;
}

.summary {
  margin-bottom: 16px;
  color: #555;
}

.task-table {
  width: 100%;
  border-collapse: collapse;
}

.task-table th,
.task-table td {
  border-bottom: 1px solid #e5e7eb;
  padding: 12px 10px;
  text-align: left;
}

.task-table th {
  color: #333;
  font-weight: 600;
  border-bottom: 2px solid #d1d5db;
}

.done-cell {
  width: 72px;
}

.badge {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 80px;
  padding: 6px 10px;
  border-radius: 999px;
  color: white;
  font-size: 0.9rem;
}

.low {
  background: #22c55e;
}

.medium {
  background: #f97316;
}

.high {
  background: #ef4444;
}

.completed {
  text-decoration: line-through;
  color: #6b7280;
}
</style>