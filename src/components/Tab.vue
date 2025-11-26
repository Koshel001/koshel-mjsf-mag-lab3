<!-- Tab.vue -->
<script setup lang="ts">
import { inject } from 'vue'

interface Props {
  title: string
  slug: string
}

const props = defineProps<Props>()

const activeTab = inject<any>('activeTab')
</script>

<template>
  <div v-if="activeTab.value === props.slug">
    <slot />
  </div>
</template>
