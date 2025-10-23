<script setup>
import { ref, onMounted } from 'vue'
import StudentForm from '../components/StudentForm.vue'
import StudentList from '../components/StudentList.vue'

const students = ref(JSON.parse(localStorage.getItem('students') || '[]'))
const apiData = ref([])

function addStudent(student) {
  students.value.push(student)
  saveToLocal()
}

function deleteStudent(index) {
  students.value.splice(index, 1)
  saveToLocal()
}

function saveToLocal() {
  localStorage.setItem('students', JSON.stringify(students.value))
}

onMounted(async () => {
  const res = await fetch('https://jsonplaceholder.typicode.com/users')
  apiData.value = await res.json()
})
</script>

<template>
  <h2> Names </h2>
  <StudentForm @add-student="addStudent" />
  <StudentList :students="students" @delete-student="deleteStudent" />

  <h3>API Data</h3>
  <ul>
    <li v-for="user in apiData" :key="user.id">{{ user.name }} - {{ user.email }}</li>
  </ul>
</template>
