<template>
  <div
    class="card mt-5 bg-special1 w-full max-w-80 mx-auto text-left shadow-lg shadow-shadow p-4 rounded-xl flex flex-col h-full transition-transform duration-200 hover:-translate-y-1"
  >
    <!-- Превью проекта с увеличением по клику -->
    <button
      type="button"
      @click="openPreview"
      class="group relative block w-full h-40 mb-4 overflow-hidden rounded-lg bg-black/20 cursor-zoom-in focus:outline-none focus:ring-2 focus:ring-white/40"
      :aria-label="`Увеличить скриншот проекта ${portfolioItem.title}`"
    >
      <img
        :src="portfolioItem.imgPath"
        :alt="portfolioItem.title"
        class="w-full h-full object-cover object-top transition-transform duration-300 group-hover:scale-105"
      />
      <div
        class="absolute inset-0 flex items-center justify-center bg-gray-900 bg-opacity-60 backdrop-blur-sm opacity-0 transition-opacity duration-200 group-hover:opacity-100"
      >
        <span
          class="inline-flex items-center gap-1.5 px-4 py-2 text-xs font-semibold text-white bg-gray-900 border border-white rounded-full shadow-lg"
        >
          <svg
            class="w-4 h-4"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            viewBox="0 0 24 24"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              d="M21 21l-4.35-4.35M11 19a8 8 0 100-16 8 8 0 000 16zm0-11v6m-3-3h6"
            />
          </svg>
          Увеличить
        </span>
      </div>
    </button>

    <!-- Заголовок -->
    <h3 class="text-lg font-bold mb-2">
      «{{ portfolioItem.title.trim() }}»
    </h3>

    <!-- Описание  -->
    <div class="mb-3">
      <p
        class="text-sm text-gray-400 leading-relaxed"
        :class="{ 'line-clamp-3': !isExpanded }"
      >
        {{ portfolioItem.descr }}
      </p>

      <p
        v-if="isExpanded && portfolioItem.details"
        class="mt-2 text-sm text-gray-300 leading-relaxed border-t border-white/10 pt-2"
      >
        {{ portfolioItem.details }}
      </p>

      <button
        v-if="hasMoreText"
        type="button"
        @click="isExpanded = !isExpanded"
        class="mt-1.5 text-xs font-medium text-white/80 hover:text-white cursor-pointer"
      >
        {{ isExpanded ? 'Свернуть ▲' : 'Подробнее ▾' }}
      </button>
    </div>

    <!-- Низ карточки: стек  -->
    <div class="mt-auto pt-3 border-t border-white/10 flex flex-col gap-3">
      <p class="text-xs italic text-gray-300 min-h-12">
        {{ portfolioItem.technology }}
      </p>

      <div class="flex items-center gap-2">
        <a
          :href="portfolioItem.link"
          target="_blank"
          rel="noopener noreferrer"
          class="flex-1 inline-flex items-center justify-center gap-1.5 px-3 py-2 text-sm font-medium text-white bg-white/10 hover:bg-white/20 rounded-lg transition-colors"
        >
          <span>Открыть сайт</span>
          <span aria-hidden="true">↗</span>
        </a>

        <a
          v-if="portfolioItem.githubLink"
          :href="portfolioItem.githubLink"
          target="_blank"
          rel="noopener noreferrer"
          class="px-3 py-2 text-sm font-medium text-gray-300 hover:text-white border border-white/15 hover:border-white/40 rounded-lg transition-colors"
          title="Код на GitHub"
        >
          GitHub
        </a>
      </div>
    </div>

    <!-- Модальное окно для увеличенного просмотра изображения -->
    <Teleport to="body">
      <div
        v-if="isPreviewOpen"
        @click.self="closePreview"
        class="fixed inset-0 z-50 flex items-center justify-center bg-gray-900 bg-opacity-90 p-4 backdrop-blur-xs"
      >
        <div class="relative max-w-4xl w-full flex flex-col items-center">
          <!-- Верхняя панель модалки -->
          <div class="w-full flex items-center justify-between mb-3 text-white">
            <span class="text-sm font-medium">«{{ portfolioItem.title.trim() }}»</span>
            <div class="flex items-center gap-3">
              <a
                :href="portfolioItem.link"
                target="_blank"
                rel="noopener noreferrer"
                class="text-xs px-3 py-1.5 rounded-lg bg-white/15 hover:bg-white/25 transition-colors"
              >
                Открыть сайт ↗
              </a>
              <button
                type="button"
                @click="closePreview"
                class="p-1.5 rounded-lg text-gray-300 hover:text-white hover:bg-white/10 transition-colors cursor-pointer"
                aria-label="Закрыть"
              >
                ✕
              </button>
            </div>
          </div>

          <!-- Увеличенное изображение -->
          <img
            :src="portfolioItem.imgPath"
            :alt="portfolioItem.title"
            class="max-h-[80vh] w-auto rounded-lg shadow-2xl object-contain border border-white/15"
          />
        </div>
      </div>
    </Teleport>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onUnmounted } from 'vue';

interface PortfolioItem {
  title: string;
  imgPath: string;
  link: string;
  descr: string;
  technology: string;
  details?: string;
  githubLink?: string;
}

const props = defineProps<{
  portfolioItem: PortfolioItem;
}>();

const isExpanded = ref(false);
const isPreviewOpen = ref(false);

const hasMoreText = computed(() => {
  return Boolean(props.portfolioItem.details) || props.portfolioItem.descr.length > 110;
});

const handleKeydown = (e: KeyboardEvent) => {
  if (e.key === 'Escape') {
    closePreview();
  }
};

const openPreview = () => {
  isPreviewOpen.value = true;
  window.addEventListener('keydown', handleKeydown);
};

const closePreview = () => {
  isPreviewOpen.value = false;
  window.removeEventListener('keydown', handleKeydown);
};

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown);
});
</script>
