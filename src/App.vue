<template>
  <main class="flex flex-col justify-center items-center min-h-[100vh]">
    <div class="m-4">
      <h1 class="text-4xl font-bold mb-8 text-center">Vue Todo List</h1>
      <div class="w-[400px]">
        <TodoInput @todoAdded="handleTodoAdded" />
        <TodoList
          :todos="filteredTodos"
          @statusUpdated="handleStatusUpdated"
          @todoDeleted="handleTodoDeleted"
          @filterChanged="handleFilterChanged"
        />
      </div>
    </div>
  </main>
</template>

<script setup>
import TodoInput from './components/TodoInput.vue'
import TodoList from './components/TodoList.vue'

import { useToast } from 'vue-toastification'

import { ref, onMounted, computed } from 'vue'

const id = ref(0)

const toast = useToast()

const todos = ref([])

const currentFilter = ref('All')

const filteredTodos = computed(() => {
  switch (currentFilter.value) {
    case 'Completed':
      return todos.value.filter((todo) => todo.status === 'Completed')
    case 'Uncomplete':
      return todos.value.filter((todo) => todo.status === 'Uncomplete')
    default:
      return todos.value
  }
})

onMounted(() => {
  const savedTodos = JSON.parse(localStorage.getItem('todos'))
  const savedId = JSON.parse(localStorage.getItem('lastId'))

  if (savedTodos) {
    todos.value = savedTodos
  }

  if (savedId) {
    id.value = savedId
  }
})

const handleTodoAdded = (todo) => {
  todos.value.push({
    id: generateNewId(),
    text: todo,
    status: 'Uncomplete',
  })

  saveTodosToLocalStorage()

  toast.success('Todo Item Added')
}

const generateNewId = () => {
  id.value++
  localStorage.setItem('lastId', JSON.stringify(id.value))
  return id.value
}

const handleStatusUpdated = ({ id, newStatus }) => {
  const todo = todos.value.find((todo) => todo.id === id)
  if (todo) {
    todo.status = newStatus
  }

  saveTodosToLocalStorage()

  toast.success('Todo Status Updated')
}

const handleTodoDeleted = (id) => {
  todos.value = todos.value.filter((todo) => todo.id !== id)

  saveTodosToLocalStorage()

  toast.success('Todo Item Deleted')
}

const saveTodosToLocalStorage = () => {
  localStorage.setItem('todos', JSON.stringify(todos.value))
}

const handleFilterChanged = (filter) => {
  console.log(filter)
  currentFilter.value = filter
}
</script>
