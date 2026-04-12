<template>
  <MarkdownToPdf />
</template>

<script setup>
import MarkdownToPdf from './components/MarkdownToPdf.vue'
</script>

<style>
@tailwind base;
@tailwind components;
@tailwind utilities;

body {
  margin: 0;
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
}
</style>
