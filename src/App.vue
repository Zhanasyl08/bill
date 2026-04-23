<script setup>
import { ref } from "vue";
import MainPage from "./pages/MainPage.vue";
import HeaderPage from "./components/HeaderPage.vue";

const money = ref(100000000000);
</script>

<template>
  <HeaderPage :money="money" />
  <MainPage :money="money" />
</template>
