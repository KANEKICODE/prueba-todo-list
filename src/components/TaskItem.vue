<template>
  <div class="flex justify-center items-center" @mouseenter="isHovered = true" @mouseleave="isHovered = false">
    <label class="flex justify-start items-center px-4 py-2 mr-0 space-x-4 min-w-100 max-w-3/5 rounded-l-2 cursor-pointer transition-all transition-discrete select-none z-10" :class="isHovered ? 'rounded-l bg-blue-50': 'rounded-lg bg-white'">
      <!-- Checkbox nativo oculto -->
      <input type="checkbox" :checked="done" @change="$emit('toggle')" class="appearance-none peer hidden" />

      <!-- Checkbox personalizado (el círculo) -->
      <div class="size-6 aspect-square border-2 border-blue-400 flex items-center justify-center transition-all duration-400 peer-checked:bg-sky-500 peer-checked:border-sky-500"
        :class="done ? 'rounded-[50%]' : 'rounded-md'">
        <!-- Icono de check (SVG) -->
        <svg v-if="done" class="size-4 text-white" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="4" stroke-linecap="round" stroke-linejoin="round">
          <polyline points="20 6 9 17 4 12"></polyline>
        </svg>
      </div>

      <!-- Texto de la tarea -->
      <span class="text-gray-700 font-semibold transition-all duration-400" :class="{ 'line-through text-gray-400': done }">{{ text }}</span>

    </label>
    <!-- Icono de basura -->
      <div class="bg-red-500 block relative justify-center items-center px-1 py-2 ml-0 rounded-r cursor-pointer transition-all duration-300 z-0" :class="isHovered ? 'opacity-100 translate-x-0' : 'opacity-0 -translate-x-8 pointer-events-none'" @click="$emit('delete')">
        <svg class="size-6 text-white" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor">
          <path fillRule="evenodd" d="M16.5 4.478v.227a48.816 48.816 0 0 1 3.878.512.75.75 0 1 1-.256 1.478l-.209-.035-1.005 13.07a3 3 0 0 1-2.991 2.77H8.084a3 3 0 0 1-2.991-2.77L4.087 6.66l-.209.035a.75.75 0 0 1-.256-1.478A48.567 48.567 0 0 1 7.5 4.705v-.227c0-1.564 1.213-2.9 2.816-2.951a52.662 52.662 0 0 1 3.369 0c1.603.051 2.815 1.387 2.815 2.951Zm-6.136-1.452a51.196 51.196 0 0 1 3.273 0C14.39 3.05 15 3.684 15 4.478v.113a49.488 49.488 0 0 0-6 0v-.113c0-.794.609-1.428 1.364-1.452Zm-.355 5.945a.75.75 0 1 0-1.5.058l.347 9a.75.75 0 1 0 1.499-.058l-.346-9Zm5.48.058a.75.75 0 1 0-1.498-.058l-.347 9a.75.75 0 0 0 1.5.058l.345-9Z" clipRule="evenodd" />
        </svg>
      </div>
  </div>
</template>

<script>
export default {
  name: 'TaskItem',
  props: {
    text: String,
    done: Boolean
  },
  data() {
    return {
      isHovered: false
    }
  },
  emits: ['toggle', 'delete']
}
</script>


<style scoped>
</style>