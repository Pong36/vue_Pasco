<template>
  <nav>
    <router-link to="/">Home</router-link> |
    <router-link to="/about">About</router-link>
  </nav>
  <router-view />
</template>

<style scoped>
nav {
  display: flex;
  gap: 1rem;
  background: #333;
  color: white;
  padding: 1rem;
}
a {
  color: #fff;
  text-decoration: none;
}
</style>
