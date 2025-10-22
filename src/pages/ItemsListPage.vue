<template>
  <div>
    <h1>Items List</h1>
    <ul>
      <li v-for="item in items" :key="item.id">
        <router-link :to="`/items/${item.id}`">
          <strong>{{ item.title }}</strong> — {{ item.description }}
        </router-link>
      </li>
    </ul>
  </div>
</template>

<script setup>
import { items } from '../data/items'
</script>
