<script setup lang="ts">
import { NOT_FOUND } from '../api'
import TopBar from '../components/TopBar.vue'
</script>

<template>
  <TopBar />
  <main id="main" tabindex="-1" class="px-5 py-10 md:px-10">
    <h1 tabindex="-1">Page not found</h1>
    <p role="alert" class="alert mt-4 inline-block">{{ NOT_FOUND }}</p>
    <p class="mt-4"><RouterLink to="/">Back to your workspaces</RouterLink></p>
  </main>
</template>
