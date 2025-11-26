<!-- Tabs.vue -->
<script setup lang="ts">
import { ref, watch, provide, useSlots, computed } from 'vue'

interface Props {
  modelValue: string
  variant?: 'underline' | 'pills' | 'boxed'
}

const props = defineProps<Props>()
const emit = defineEmits(['update:modelValue'])
const slots = useSlots()

const activeTab = ref(props.modelValue)

watch(
    () => props.modelValue,
    (v) => (activeTab.value = v)
)

function setActiveTab(slug: string) {
  activeTab.value = slug
  emit('update:modelValue', slug)
}

provide('activeTab', activeTab)
provide('setActiveTab', setActiveTab)

// Получаем вкладки из слотов
const tabs = computed(() => {
  const defaultSlot = slots.default?.() || []
  return defaultSlot.map((vnode: any) => ({
    title: vnode.props?.title || '',
    slug: vnode.props?.slug || ''
  }))
})
</script>

<template>
  <div class="w-full">
    <!-- Заголовки вкладок -->
    <div
        class="flex gap-4 border-b"
        :class="{
        'border-gray-300': variant === 'underline',
        'border-transparent': variant !== 'underline'
      }"
    >
      <button
          v-for="tab in tabs"
          :key="tab.slug"
          @click="setActiveTab(tab.slug)"
          class="py-2 px-4 transition"
          :class="[
    variant === 'underline' &&
      (activeTab.value === tab.slug
        ? 'border-b-2 border-blue-600 text-blue-600'
        : 'text-gray-600'),

    variant === 'pills' &&
      (activeTab.value === tab.slug
        ? 'bg-blue-600 text-white rounded-full'
        : 'bg-gray-200 text-gray-700 rounded-full'),

    variant === 'boxed' &&
      (activeTab.value === tab.slug
        ? 'bg-white border-b-0 rounded-t-lg border border-gray-300'
        : 'bg-gray-100 text-gray-600 border border-transparent rounded-t-lg'),
  ]"
      >
        {{ tab.title }}
      </button>

    </div>

    <!-- Контент -->
    <div class="py-4">
      <slot />
    </div>
  </div>
</template>
