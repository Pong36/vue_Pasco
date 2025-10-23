<script setup>
const props = defineProps({
  students: { type: Array, required: true }
})
const emit = defineEmits(['delete-student'])
</script>

<template>
  <table border="10" cellpadding="10">
    <thead>
      <tr>
        <th>Name</th>
        <th>Course</th>
        <th>Action</th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="(student, i) in students" :key="i">
        <td>{{ i + 1 }}</td>
        <td>{{ student.name }}</td>
        <td>{{ student.course }}</td>
        <td><button @click="emit('delete-student', i)">❌ Delete</button></td>
      </tr>
    </tbody>
  </table>
</template>
