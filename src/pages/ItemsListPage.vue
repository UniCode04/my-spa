<template>
  <div>
    <h1>Каталог статей</h1>
    <ul class="item-list">
      <li v-for="item in items" :key="item.id" class="item-card">
        <h2>{{ item.title }}</h2>
        <p>{{ item.description }}</p>
        <router-link :to="`/items/${item.id}`">Читати детальніше</router-link>
      </li>
    </ul>
  </div>
</template>

<script setup>
import { items } from '../data/items.js'
</script>

<style scoped>
.item-list {
  list-style: none;
  padding: 0;
}
.item-card {
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 15px;
  margin-bottom: 15px;
}
.item-card a {
  color: #42b983;
  font-weight: bold;
}
</style>
