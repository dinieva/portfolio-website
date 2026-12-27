<script setup lang="ts">
import { RouterView } from "vue-router";

import IconHome from "./components/icons/IconHome.vue";
import IconPerson from "./components/icons/IconPerson.vue";
import IconCases from "./components/icons/IconCases.vue";

import LogoComponent from "./components/LogoComponent.vue";
import LinksComponent from "./components/LinksComponent.vue";
import NavComponent from "./components/NavComponent.vue";
</script>

<template>
  <div
    class="mx-auto flex flex-col justify-between min-h-screen max-w-screen-xl items-center p-4 overflow-hidden"
  >
    <header class="flex flex-row justify-start w-[100%]">
      <div class="flex-1 w-64"><LogoComponent /></div>

      <div class="flex-1 hidden md:block"><LinksComponent /></div>
    </header>

    <nav
      class="nav-items pointer-events-none fixed flex flex-col right-3 items-center justify-center min-h-screen z-50"
    >
      <nav-component path="/" label="Главная">
        <template #icon> <IconHome /></template>
      </nav-component>

      <nav-component path="/about" label="Обо мне">
        <template #icon><IconPerson /></template>
      </nav-component>

      <nav-component path="/cases" label="Портфолио">
        <template #icon><IconCases /></template>
      </nav-component>
    </nav>

    <router-view v-slot="{ Component, route }">
      <transition name="fade" mode="out-in">
        <div :key="route.name" class="w-[100%]">
          <component :is="Component"></component>
        </div>
      </transition>
    </router-view>

    <footer class="p-5">
      <LinksComponent class="md:hidden" />
    </footer>
  </div>
</template>

<style scoped>

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.5s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
