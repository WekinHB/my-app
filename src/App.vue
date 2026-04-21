<template>
  <nav>
    <RouterLink to="/">首页</RouterLink> |
    <RouterLink to="/about">关于</RouterLink>
  </nav>
  <RouterView />
  <MyHeader title="我的网站" @headerClick="onHeaderClick" />
  <h1>{{ msg }}</h1>
  <button @click="count++">点击了 {{ count }} 次</button>
</template>

<script setup>
import MyHeader from './components/MyHeader.vue';
import { ref } from 'vue'
const msg = ref('你好 Vue3')
const count = ref(0)
const onHeaderClick = (data) => {
  msg.value = data
}
</script>

<style scoped>
h1 {
  color: purple;
}
</style>