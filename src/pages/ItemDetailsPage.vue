<template>
  <div v-if="item">
    <h1>{{ item.title }}</h1>
    <p>{{ item.content }}</p>

    <router-link to="/items">← Back to list</router-link>
  </div>
  <div v-else>
    <p>Item not found.</p>
    <router-link to="/items">Back</router-link>
  </div>
</template>

<script setup>
import { computed } from 'vue'
import { useRoute } from 'vue-router'
import { items } from '../data/items'

const route = useRoute()
const item = computed(() =>
  items.find((i) => i.id === Number(route.params.id))
)
</script>
