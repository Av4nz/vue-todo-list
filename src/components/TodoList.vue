<template>
  <div class="flex flex-col">
    <div class="flex justify-between items-center">
      <h2 class="text-2xl font-semibold">Todo List</h2>
      <div class="flex gap-2">
        <TodoFilter @filterChanged="handleFilterChange"/>
      </div>

    </div>

    <hr class="text-black/30 mb-4" />
    <ul>
      <li v-for="todo in todos" :key="todo.id">
        <TodoItem
          :text="todo.text"
          :status="todo.status"
          :id="todo.id"
          @updateStatus="handleStatusUpdate"
          @deleteTodo="handleDeleteTodo"
        />
      </li>
    </ul>
  </div>
</template>

<script setup>
import TodoItem from './TodoItem.vue'
import TodoFilter from './TodoFilter.vue'

import { defineProps } from 'vue'

defineProps({
  todos: {
    type: Array,
    required: true,
  },
})

const emit = defineEmits(['statusUpdated', 'todoDeleted', 'filterChanged'])

const handleStatusUpdate = ({ id, newStatus }) => {
  emit('statusUpdated', { id, newStatus })
}

const handleDeleteTodo = (id) => {
  emit('todoDeleted', id)
}

const handleFilterChange = (filter) => {
  emit('filterChanged', filter)
}

</script>
