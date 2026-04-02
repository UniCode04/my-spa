<template>
  <div>
    <h1>Ласкаво просимо до My SPA</h1>
    <p>Це простий застосунок, створений за допомогою Vite, Vue 3 (Composition API) та Vue Router.</p>
    <p>Тут реалізовано клієнтський роутинг без перезавантаження сторінки.</p>
    <router-link to="/items" class="btn">Перейти до каталогу</router-link>
  </div>
</template>

<style scoped>
.btn {
  display: inline-block;
  margin-top: 15px;
  padding: 10px 15px;
  background-color: #42b983;
  color: white;
  text-decoration: none;
  border-radius: 5px;
}
</style>
