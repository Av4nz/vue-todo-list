<template>
  <div class="flex flex-col mb-12">
    <h2 class="text-2xl font-semibold">Add New Todo Item</h2>
    <hr class="text-black/30 mb-4" />
    <form action="" class="flex flex-col" @submit.prevent="onSubmit">
      <label for="todo" class="font-semibold text-left mb-1">Todo</label>
      <input
        type="text"
        name="todo"
        id="todo"
        v-model="todo"
        class="border border-gray-500 rounded-md py-1 px-2 mb-4"
        placeholder="Enter Todo Item..."
      />
      <button
        class="bg-black p-2 hover:bg-black/90 rounded-lg transition-colors ease-in-out duration-150 cursor-pointer font-semibold text-white"
      >
        Add New Todo
      </button>
    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import { useToast } from 'vue-toastification';

const todo = ref('');

const emit = defineEmits(['todoAdded'])

const toast = useToast();

const onSubmit = () => {
  if(!todo.value) {
    toast.error('The field must be filled!');
    return;
  }

  emit('todoAdded', todo.value)

  todo.value = '';
}

</script>
