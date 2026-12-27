<template>
  <RouterLink 
      :to="path"
      :aria-label="label"
      exact-active-class="bg-fuchsia-600 text-white shadow-lg shadow-fuchsia-600/40 scale-110"
      class="pointer-events-auto
              group 
              relative 
              mt-6 first:mt-0
              flex items-center justify-center 
              p-2.5 
              rounded-xl 
              text-gray-300 
              bg-white/5 
              border 
              border-white/10 
              transition-all 
              duration-200 
              hover:bg-white/15 hover:text-white hover:scale-110"
  >
    <!-- Иконка -->
    <span class="w-6 h-6 flex items-center justify-center">
      <slot name="icon"></slot>
    </span>

    <!-- Всплывающая подсказка слева от иконки при наведении -->
    <span role="tooltip" 
          class="pointer-events-none 
                absolute 
                right-full 
                mr-3 
                px-3 
                py-1.5 
                rounded-lg 
                text-xs 
                font-medium 
                text-white 
                bg-gray-900 
                border border-white/15 
                shadow-xl 
                whitespace-nowrap 
                opacity-0 
                translate-x-2 
                transition-all 
                duration-200 
                group-hover:opacity-100 
                group-hover:translate-x-0">
         {{ label }}
    </span>
  </RouterLink>
    
</template>

<script setup lang="ts">
import { RouterLink } from 'vue-router'
defineProps<{
  path: string;
  label: string;
}>();
</script>

<style scoped>
</style>

