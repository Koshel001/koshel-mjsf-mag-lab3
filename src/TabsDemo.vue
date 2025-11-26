<!-- TabsDemo.vue -->
<template>
  <Tabs v-model="current" variant="underline">
    <Tab title="Профіль" slug="profile">Вміст профілю...</Tab>
    <Tab title="Налаштування" slug="settings">Форма налаштувань...</Tab>
    <Tab title="Контакти" slug="contacts">Контактна інформація...</Tab>
  </Tabs>

  <!-- Друга група вкладок для тесту -->
  <Tabs v-model="second" variant="pills" class="mt-10">
    <Tab title="A" slug="a">AAA</Tab>
    <Tab title="B" slug="b">BBB</Tab>
    <Tab title="C" slug="c">CCC</Tab>
  </Tabs>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import Tabs from './components/Tabs.vue'
import Tab from './components/Tab.vue'

const current = ref('profile')
const second = ref('b')
</script>
