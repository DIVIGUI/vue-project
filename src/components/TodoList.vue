<script setup>
import { ref } from 'vue'

const newTodo = ref('')
const todos = ref([])

function addTodo() {
  if (newTodo.value.trim()) {
    todos.value.push({
      id: Date.now(),
      text: newTodo.value.trim(),
      completed: false
    })
    newTodo.value = ''
  }
}

function removeTodo(id) {
  todos.value = todos.value.filter(todo => todo.id !== id)
}

function toggleTodo(todo) {
  todo.completed = !todo.completed
}
</script>

<template>
  <div class="todo-list">
    <h2>Todo List</h2>
    <form @submit.prevent="addTodo" class="input-group">
      <input
        v-model="newTodo"
        placeholder="Add a new task..."
        type="text"
      />
      <button type="submit">Add</button>
    </form>

    <ul v-if="todos.length">
      <li
        v-for="todo in todos"
        :key="todo.id"
        :class="{ completed: todo.completed }"
      >
        <input
          type="checkbox"
          :checked="todo.completed"
          @change="toggleTodo(todo)"
        />
        <span>{{ todo.text }}</span>
        <button @click="removeTodo(todo.id)" class="delete-btn">Delete</button>
      </li>
    </ul>

    <p v-else class="empty">No tasks yet. Add one above!</p>
  </div>
</template>

<style scoped>
.todo-list {
  max-width: 500px;
  margin: 0 auto;
  padding: 20px;
}

h2 {
  text-align: center;
  color: #42b883;
}

.input-group {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

input[type="text"] {
  flex: 1;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 16px;
}

button {
  padding: 10px 20px;
  background-color: #42b883;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 16px;
}

button:hover {
  background-color: #35a572;
}

ul {
  list-style: none;
  padding: 0;
}

li {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px;
  background: #f9f9f9;
  margin-bottom: 8px;
  border-radius: 4px;
}

li.completed span {
  text-decoration: line-through;
  color: #999;
}

li span {
  flex: 1;
}

.delete-btn {
  padding: 5px 10px;
  background-color: #e74c3c;
  font-size: 14px;
}

.delete-btn:hover {
  background-color: #c0392b;
}

.empty {
  text-align: center;
  color: #999;
}
</style>
