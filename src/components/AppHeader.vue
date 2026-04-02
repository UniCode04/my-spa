<template>
  <header class="header">
    <div class="logo">My SPA Vue</div>
    <nav class="nav">
      <router-link to="/">Головна</router-link>
      <router-link to="/items">Каталог</router-link>
    </nav>
  </header>
</template>

<style scoped>
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 2rem;
  background-color: #2c3e50;
  color: white;
}
.nav a {
  color: #42b983;
  text-decoration: none;
  margin-left: 15px;
  font-weight: bold;
}
.nav a.router-link-active {
  color: #fff;
  border-bottom: 2px solid #42b983;
}
</style>
