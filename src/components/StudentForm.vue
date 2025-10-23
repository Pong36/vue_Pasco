
<script setup>
import { ref } from 'vue'

const name = ref('')
const course = ref('')
const emit = defineEmits(['add-student'])

function submitForm() {
  if (!name.value || !course.value) return alert('Please fill all fields')
  emit('add-student', { name: name.value, course: course.value })
  name.value = ''
  course.value = ''
}
</script>

<template>
  <form @submit.prevent="submitForm">
    <input v-model="name" placeholder="Enter Student Name" />
    <input v-model="course" placeholder="Enter Course" />
    <button type="submit">Add </button>
  </form>
</template>

<style scoped>
form {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 1rem;
}
input {
  padding: 5px;
}
</style>
