<template>
  <header class="header">
    <nav>
      <router-link to="/">Home</router-link> |
      <router-link to="/items">Items</router-link>
    </nav>
  </header>
</template>

<style scoped>
.header {
  background-color: #333;
  color: #fff;
  padding: 10px;
}
nav a {
  color: #fff;
  text-decoration: none;
  margin: 0 5px;
}
nav a.router-link-exact-active {
  text-decoration: underline;
}
</style>
