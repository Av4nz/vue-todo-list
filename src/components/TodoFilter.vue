<template>
  <button
  v-for="filter in filters"
  :key="filter"
  @click="selectFilter(filter)"
    :class="[
      'px-3 border border-black rounded-md shadow cursor-pointer',
      selectedFilter === filter ? 'bg-blue-500 text-white' : 'bg-white hover:bg-gray-200',
    ]"
  >
    {{ filter }}
  </button>
</template>

<script setup>
import { ref } from 'vue'

const emit = defineEmits(['filterChanged'])

const filters = ["All", "Completed", "Uncomplete"]
const selectedFilter = ref("All")

const selectFilter = (filter) => {
  selectedFilter.value = filter
  emit('filterChanged', filter)
}
</script>
