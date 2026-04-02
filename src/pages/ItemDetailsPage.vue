<template>
  <div v-if="item">
    <router-link to="/items" class="back-link">← Повернутися до списку</router-link>
    <h1>{{ item.title }}</h1>
    <p class="description">{{ item.description }}</p>
    <hr>
    <div class="content">
      <p>{{ item.content }}</p>
    </div>
  </div>
  <div v-else>
    <h1>Елемент не знайдено</h1>
    <router-link to="/items">Повернутися до списку</router-link>
  </div>
</template>

<script setup>
import { computed } from 'vue'
import { useRoute } from 'vue-router'
import { items } from '../data/items.js'

const route = useRoute()
// Знаходимо елемент за ID з параметрів URL (приводимо до числа)
const item = computed(() => items.find(i => i.id === Number(route.params.id)))
</script>

<style scoped>
.back-link {
  display: inline-block;
  margin-bottom: 15px;
  color: #666;
  text-decoration: none;
}
.description {
  font-style: italic;
  color: #555;
}
.content {
  margin-top: 20px;
  line-height: 1.6;
}
</style>
