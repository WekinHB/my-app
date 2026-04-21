<template>
  <header>
    <h1>{{ title }}</h1>
    <button @click="headerClick"></button>
  </header>
</template>

<script setup>
defineProps({
  title: String
})

const emit = defineEmits([
  'headerClick'])

const headerClick = () => {
  emit('headerClick', '我被点击了')
}
</script>

<style scoped>
header {
  background-color: #333;
  color: white;
  padding: 16px;
}
</style>