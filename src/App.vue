<template>
  <!-- Logo de la app -->
  <img src="./assets/logoapp.png" alt="App logo" class="w-2xs aspect-video mx-auto bg-gray-700 mb-5" />
  <!-- Contenedor de tareas -->
  <div class="relative max-w-md mx-auto bg-gray-700 rounded-xl">
    <!-- Sombra interior -->
    <div class="absolute inset-0 pointer-events-none z-20 rounded-xl shadow-[inset_0_20px_20px_-10px_#374151,inset_0_-20px_20px_-10px_#374151]"></div>
    <!-- Lista de tareas -->
    <div class="max-h-[65vh] overflow-y-auto py-4 no-scrollbar rounded-xl">
      <!-- Títulos -->
      <div class="flex flex-col space-y-1 w-full px-4">
        <!-- Tareas -->
        <TaskItem
          v-for="task in tasks"
          :key="task.id"
          :text="task.text"
          :done="task.done"
          @toggle="toggleTask(task.id)"
          @delete="deleteTask(task.id)" />
      </div>
    </div>
  </div>

  <button 
    class="absolute bottom-8 right-8 bg-blue-500 size-12 text-white rounded-xl flex justify-center items-center cursor-pointer hover:bg-blue-600 transition-colors duration-300 peer"
    @click="showNewTaskInput">
      <svg class="size-6" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512" width="1em" height="1em">
        <path fill="currentColor" fillRule="evenodd"
          d="m426.667 320l-.001 64h64.001v42.667l-64.001-.001l.001 64H384v-64h-64V384h64v-64zM192 128v149.333H42.667V128zm-42.666 42.667h-64v64h64zM256 192h213.334v42.667H256z">
        </path>
      </svg>
  </button>
  
  <!-- Cortina de nueva tarea -->
  <div v-if="boolNewTaskInput" class="fixed inset-0 bg-black/50 backdrop-blur-sm flex justify-center items-center z-40" @click="hideNewTaskInput">
    <!-- Nueva tarea -->
    <div class="flex relative bg-white w-full max-w-md p-5 rounded-xl shadow-xl z-30" @click.stop>
      <!-- Input de nueva tarea -->
      <input class="w-full p-2 pb-1 border-b outline-none font-medium text-gray-500 border-gray-300 focus:border-blue-500 focus:text-gray-700 transition-all duration-300" type="text" v-model="newTaskText" @keyup.enter="addTask" placeholder="New task text" ref="inpTaskRef" />
      <!-- Botón de agregar tarea -->
      <button @click="addTask">
        <svg class="size-8 ml-2 text-sky-500 cursor-pointer hover:scale-110 transition-transform duration-300" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" >
          <path fill="currentColor" d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10s10-4.48 10-10S17.52 2 12 2m5 11h-4v4h-2v-4H7v-2h4V7h2v4h4z">
          </path>
        </svg>
      </button>
    </div>
  </div>
</template>

<script>
import TaskItem from './components/TaskItem.vue';

export default {
  name: 'App',
  components: {
    TaskItem
  },
  data() {
    return {
      boolNewTaskInput: false,
      newTaskText: '',
      tasks: [
        {id: 0, text: 'Aprender Vue.js', done: true},
        {id: 1, text: 'Desarrollar una aplicación', done: true},
        {id: 2, text: 'Probar la aplicación', done: false},
        {id: 3, text: 'Desplegar la aplicación', done: false}
      ]
    }
  },
  methods: {
    toggleTask (id)
    {
      const task = this.tasks.find(t => t.id === id);
      if (task) {
        task.done = !task.done;
      }
    },
    deleteTask (id)
    {
      const task = this.tasks.find(t => t.id === id);
      if (task) { 
        this.tasks.splice(this.tasks.indexOf(task), 1);
      }
    },
    addTask ()
    {
      this.tasks.push({
        id: this.tasks.length ? this.tasks[this.tasks.length - 1].id + 1 : 0,
        text: this.newTaskText,
        done: false,
      });
      this.hideNewTaskInput();
    },
    showNewTaskInput ()
    {
      this.boolNewTaskInput = true;
      this.newTaskText = '';
      this.$nextTick(() => {
        this.$refs.inpTaskRef.focus();
      });
    },
    hideNewTaskInput ()
    {
      this.boolNewTaskInput = false;
    }
  }
}
</script>
<style>
/* Ocultar la barra de desplazamiento en navegadores WebKit (Chrome, Safari, etc.) */
.no-scrollbar::-webkit-scrollbar {
    display: none;
}

/* Ocultar la barra de desplazamiento en Firefox y IE/Edge */
.no-scrollbar {
    -ms-overflow-style: none;  /* IE y Edge */
    scrollbar-width: none;  /* Firefox */
}
</style>
