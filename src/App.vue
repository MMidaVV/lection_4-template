<script setup>
import HeaderComp from './components/HeaderComp.vue';
import FooterComp from './components/FooterComp.vue';
import MainComp from './components/MainComp.vue';
import TaskComp from './components/TaskComp.vue';
</script>

<template>
  <div class="app">
    <HeaderComp />
    <MainComp>
      <TaskComp />
    </MainComp>
    <FooterComp />
  </div>
</template>

<style scoped>
  .app {
    width: 100%;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 50px;
  }
</style>
