<template>
  <div :class="['app', { dark: darkMode }]">
    <!-- 🇷🇼 Rwanda Flag Animated Header -->
    <header class="header">
      <div class="flag">
        <div class="blue"></div>
        <div class="yellow"></div>
        <div class="green"></div>
      </div>

      <h1>Rwanda Smart To-Do List</h1>

      <button class="dark-toggle" @click="toggleDark">
        {{ darkMode ? '☀️ Light Mode' : '🌙 Dark Mode' }}
      </button>
    </header>

    <!-- Input Section -->
    <div class="input-section">
      <input v-model="newTask" placeholder="Enter task..." />
      <input type="date" v-model="dueDate" />

      <select v-model="category">
        <option disabled value="">Category</option>
        <option>Work</option>
        <option>School</option>
        <option>Personal</option>
      </select>

      <button @click="addTask" style="color: red">Add</button>
    </div>

    <!-- Category Filters -->
    <div class="filters">
      <button v-for="cat in ['All', 'Work', 'School', 'Personal']" :key="cat" @click="filter = cat">
        {{ cat }}
      </button>
    </div>

    <!-- Task List with Animations -->
    <transition-group name="list" tag="ul">
      <li v-for="task in filteredTasks" :key="task.id" :class="{ done: task.completed }">
        <div class="task-info" @click="toggleTask(task.id)">
          <strong>{{ task.text }}</strong>
          <small> 📅 {{ task.date || 'No date' }} | 🎯 {{ task.category }} </small>
        </div>

        <button class="delete" @click="deleteTask(task.id)">❌</button>
      </li>
    </transition-group>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted } from 'vue'

const newTask = ref('')
const dueDate = ref('')
const category = ref('')
const filter = ref('All')
const darkMode = ref(false)

const tasks = ref([])

/* Load from LocalStorage */
onMounted(() => {
  const savedTasks = localStorage.getItem('tasks')
  const savedDark = localStorage.getItem('darkMode')

  if (savedTasks) tasks.value = JSON.parse(savedTasks)
  if (savedDark) darkMode.value = JSON.parse(savedDark)
})

/* Save to LocalStorage */
watch(
  tasks,
  () => {
    localStorage.setItem('tasks', JSON.stringify(tasks.value))
  },
  { deep: true },
)

watch(darkMode, () => {
  localStorage.setItem('darkMode', JSON.stringify(darkMode.value))
})

const addTask = () => {
  if (!newTask.value) return

  tasks.value.push({
    id: Date.now(),
    text: newTask.value,
    completed: false,
    date: dueDate.value,
    category: category.value || 'Personal',
  })

  newTask.value = ''
  dueDate.value = ''
  category.value = ''
}

const toggleTask = (id) => {
  const task = tasks.value.find((t) => t.id === id)
  task.completed = !task.completed
}

const deleteTask = (id) => {
  tasks.value = tasks.value.filter((t) => t.id !== id)
}

const toggleDark = () => {
  darkMode.value = !darkMode.value
}

const filteredTasks = computed(() => {
  if (filter.value === 'All') return tasks.value
  return tasks.value.filter((t) => t.category === filter.value)
})
</script>

<style>
:root {
  --blue: #00a1de;
  --yellow: #fad201;
  --green: #20603d;
}

.app {
  max-width: 700px;
  margin: auto;
  padding: 20px;
  font-family: Arial, sans-serif;
  transition: 0.3s;
}

.dark {
  background:gold;
  color: white;
}

/* Header */
.header {
  text-align: center;
}

/* 🇷🇼 Flag Animation */
.flag {
  display: flex;
  height: 10px;
  margin-bottom: 10px;
  border-radius: 10px;
  overflow: hidden;
}

.flag div {
  flex: 1;
  animation: pulse 2s infinite alternate;
}

.blue {
  background: var(--blue);
}
.yellow {
  background: var(--yellow);
}
.green {
  background: var(--green);
}

@keyframes pulse {
  from {
    opacity: 0.6;
  }
  to {
    opacity: 1;
  }
}

/* Inputs */
.input-section {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin: 20px 0;
}

input,
select {
  padding: 8px;
  border-radius: 6px;
  border: 2px solid var(--blue);
}

button {
  background: var(--blown);
  color: white;
  border: none;
  padding: 8px 14px;
  border-radius: 6px;
  cursor: pointer;
}

/* Filters */
.filters button {
  margin-right: 6px;
  background: var(--red);
}

/* Tasks */
ul {
  list-style: none;
  padding: 0;
}

li {
  display: flex;
  justify-content: space-between;
  padding: 12px;
  margin-bottom: 10px;
  background: #f3f3f3;
  border-left: 6px solid var(--blue);
  border-radius: 8px;
}

.dark li {
  background: gold;
}

.done {
  text-decoration: line-through;
  opacity: 0.6;
}

.task-info {
  cursor: pointer;
  display: flex;
  flex-direction: column;
}

/* Mobile Animations */
.list-enter-active,
.list-leave-active {
  transition: all 0.3s;
}

.list-enter-from,
.list-leave-to {
  opacity: 0;
  transform: translateY(20px);
}
</style>
