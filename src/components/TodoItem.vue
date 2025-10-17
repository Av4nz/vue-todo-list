<template>
  <div
    class="flex bg-white py-2 px-4 rounded-xl shadow-md border border-black/40 justify-between mb-4 items-center"
  >
    <h3>
      {{ text }}
    </h3>
    <div class="">
      <span
        :class="[
          'px-3 py-1 rounded-full cursor-pointer',
          status === 'Completed' ? 'bg-green-300/70' : 'bg-gray-300/70',
        ]"
        @click="toggleStatus"
      >
        {{ status }}
      </span>
      <button class="ml-2 bg-red-600 hover:bg-red-600/80 text-white px-2 rounded cursor-pointer font-semibold" @click="handleDelete">X</button>
    </div>
  </div>
</template>

<script setup>
import { defineProps } from 'vue'

const props = defineProps({
  text: {
    type: String,
    required: true,
  },
  status: {
    type: String,
    required: true,
  },
  id: {
    type: Number,
    required: true,
  },
})

const emit = defineEmits(['updateStatus', 'deleteTodo'])

const toggleStatus = () => {
  const newStatus = props.status === 'Completed' ? 'Uncomplete' : 'Completed'
  emit('updateStatus', { id: props.id, newStatus })
}

const handleDelete = () => {
  emit('deleteTodo', props.id)
}
</script>
