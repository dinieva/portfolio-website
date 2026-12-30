<script setup lang="ts">
import { computed } from 'vue';
import { useSkillsIconsStore } from '../stores/skills';

const skillsStore = useSkillsIconsStore();

const telegramUrl = 'https://t.me/no_idea_tbh';
const resumePdfUrl = `${import.meta.env.BASE_URL}Rezeda_Dinieva_CV.pdf`;

// Сопоставление названия чипсов с title из stores/skills.ts
const iconAliasMap: Record<string, string> = {
  'Angular (16–22)': 'Angular',
  'TypeScript': 'TypeScript',
  'JavaScript (ES6+)': 'JS',
  'HTML5': 'HTML 5',
  'CSS3 / SCSS': 'CSS 3',
  'Vue 3.js': 'Vue.js',
  'Pinia': 'Pinia',
  'Git': 'Git',
  'RxJS': 'RxJS',
  'Nx Monorepo': 'Nx',
  'Transloco': 'Transloco',
  'Figma': 'Figma',
  'Firebase': 'Firebase',
};

const iconsMap = computed(() => {
  return new Map(skillsStore.skillsIcons.map((item) => [item.title, item.icon]));
});

const getSkillIcon = (skillTitle: string): string | undefined => {
  const storeTitle = iconAliasMap[skillTitle] || skillTitle;
  return iconsMap.value.get(storeTitle);
};

const directions = [
  {
    number: '01',
    title: 'Архитектура и масштабируемость',
    description:
      'Проектирую изолированные бизнес-домены в монорепозиториях Nx с разделением на слои (feature, data-access, ui). Устраняю циклические зависимости, выстраиваю строгую типизацию и понятные контракты взаимодействия с API.',
  },
  {
    number: '02',
    title: 'UI-kit и производительность',
    description:
      'Создаю переиспользуемые компоненты на базе @angular/cdk и Angular Material. Оптимизирую рендеринг за счёт ChangeDetectionStrategy.OnPush, Angular Signals, @defer и эффективных структур данных (Map, Set), предотвращая лишние перерисовки и утечки памяти.',
  },
  {
    number: '03',
    title: 'Качество кода и интеграции',
    description:
      'Покрываю бизнес-логику, реактивные потоки и компоненты юнит-тестами на Vitest, настраиваю проверки в CI/CD. Имею опыт внедрения мультиязычности (Transloco), транзакционной работы с БД (Firebase RTDB) и интеграции AI API в веб-интерфейсы.',
  },
];

const skillGroups = [
  {
    category: 'Core & Frontend',
    items: ['Angular (16–22)', 'TypeScript', 'JavaScript (ES6+)', 'HTML5', 'CSS3 / SCSS', 'Vue 3.js'],
  },
  {
    category: 'State & Reactivity',
    items: ['Angular Signals', 'rxResource', 'RxJS', 'Pinia'],
  },
  {
    category: 'Архитектура и UI',
    items: ['Nx Monorepo', 'DDD', '@angular/cdk', 'Angular Material', 'Transloco'],
  },
  {
    category: 'Тестирование, инструменты и AI',
    items: [
      'Vitest',
      'Unit-тестирование',
      'Git',
      'GitLab CI/CD',
      'Firebase',
      'REST API',
      'Figma',
      'Cursor / AI-инструменты',
      'Google AI API',
    ],
  },
];
</script>

<template>
  <section class="about-page w-full max-w-5xl mx-auto py-8 sm:py-12 px-4 sm:px-8 pr-16 sm:pr-20 text-left">
    <!-- 1. Вводный блок "Обо мне" -->
    <div class="about-intro mb-12 sm:mb-16">
      <div class="inline-flex 
                    items-center
                    px-4
                    py-1.5
                    rounded-full
                    text-xs
                    sm:text-sm
                    font-medium
                    text-indigo-200
                    border
                    border-indigo-400/40
                    bg-special1/50
                    mb-8">
            Middle Frontend Developer
      </div>

      <h1 class="text-3xl sm:text-4xl font-bold text-gray-100 leading-tight mb-6 mt-1">Обо мне</h1>

      <div class="space-y-4 text-gray-300 text-base sm:text-lg leading-relaxed max-w-4xl">
        <p>Frontend-разработчик с опытом коммерческой и проектной разработки. Специализируюсь на создании и развитии масштабируемых SPA-приложений на Angular и TypeScript.</p>
        <p>Проектирую модульную архитектуру в монорепозиториях (Nx, DDD), разрабатываю переиспользуемые библиотеки компонентов (UI-kit), 
            перевожу легаси-код на современный реактивный стек (Angular Signals, RxJS) и оптимизирую производительность интерфейсов. 
        </p>
      </div>
    </div>

    <!-- 2. Ключевые направления работы -->
    <div class="mb-12 sm:mb-16">
      <h2 class="text-xl sm:text-2xl font-bold text-gray-100 mb-6">Ключевые направления работы</h2>

      <div class="about-directions grid grid-cols-1 lg:grid-cols-3 gap-6 items-stretch">
        <article v-for="item in directions" :key="item.number" class="flex 
                                                                        flex-col 
                                                                        p-6 
                                                                        rounded-2xl 
                                                                        bg-special1/60 
                                                                        border 
                                                                        border-indigo-400/20 
                                                                        shadow-lg 
                                                                        transition-all 
                                                                        duration-200 
                                                                        hover:bg-special1 
                                                                        hover:border-fuchsia-500/40 
                                                                        hover:-translate-y-1">
            <span class="text-xs font-mono font-semibold text-fuchsia-400 mb-3">{{ item.number }}</span>
            <h3 class="text-lg font-bold text-gray-100 mb-3 leading-snug">{{ item.title }}</h3>
            <p class="text-sm text-gray-300 leading-relaxed">{{ item.description }}</p>
        </article>
      </div>
    </div>

    <!-- 3. Технологический стек -->
    <div class="mb-14 sm:mb-16">
      <h2 class="text-xl sm:text-2xl font-bold text-gray-100 mb-8">Технологический стек</h2>

      <div class="flex flex-col gap-6">
        <div v-for="group in skillGroups" :key="group.category" class="about-skills 
                                                                        flex 
                                                                        flex-col
                                                                        md:flex-row
                                                                        md:items-center
                                                                        gap-3
                                                                        md:gap-6
                                                                        pb-8
                                                                        border-b 
                                                                        border-indigo-400/20 
                                                                        last:border-b-0 
                                                                        last:pb-0
                                                                        mb-2
                                                                        skill-row">
          <span class="text-sm font-semibold text-indigo-200 md:w-64 shrink-0">{{ group.category }}</span>

          <div class="flex flex-wrap gap-3">
                <span v-for="skill in group.items" :key="skill" class="inline-flex 
                                                                    items-center 
                                                                    gap-2 
                                                                    rounded-full 
                                                                    bg-special1/60 
                                                                    border 
                                                                    border-indigo-400/25 
                                                                    px-4 
                                                                    py-1 
                                                                    text-xs 
                                                                    sm:text-sm 
                                                                    text-gray-200 
                                                                    transition-colors 
                                                                    hover:border-fuchsia-400/50 
                                                                    hover:bg-special1">
                    <img v-if="getSkillIcon(skill)" :src="getSkillIcon(skill)" :alt="skill" class="w-4 h-4 object-contain shrink-0"/>
                    <span>{{ skill }}</span>
                </span>
          </div>
        </div>
      </div>
    </div>

    <!-- 4. Блок "призыв к действию" -->
    <div class="p-6 
            sm:p-8 
            rounded-2xl 
            bg-special1/70 
            border 
            border-indigo-400/25 
            shadow-lg 
            flex 
            flex-col 
            lg:flex-row 
            lg:items-center 
            justify-between gap-6">
        <div class="max-w-xl">
            <h2 class="text-xl sm:text-2xl font-bold text-gray-100 mb-2 leading-snug">Открыта к предложениям по работе и интересным задачам на Angular / TypeScript</h2>
            <p class="text-sm sm:text-base text-gray-300">Быстрее всего отвечаю в Telegram — напишите, чтобы обсудить проект или вакансию.</p>
        </div>

      <div class="flex flex-wrap items-center gap-3 shrink-0">
        <a :href="telegramUrl" target="_blank" rel="noopener noreferrer" class="inline-flex 
                                                                                items-center 
                                                                                gap-2 px-6 
                                                                                py-3.5 
                                                                                text-sm 
                                                                                sm:text-base 
                                                                                font-semibold 
                                                                                text-gray-100 
                                                                                bg-fuchsia-600 
                                                                                hover:bg-fuchsia-500 
                                                                                rounded-xl 
                                                                                shadow-lg 
                                                                                transition-all 
                                                                                duration-200 
                                                                                hover:-translate-y-0.5">
          <svg class="w-5 h-5 fill-current" viewBox="0 0 24 24" aria-hidden="true">
            <path
              d="M11.944 0A12 12 0 0 0 0 12a12 12 0 0 0 12 12 12 12 0 0 0 12-12A12 12 0 0 0 12 0a12 12 0 0 0-.056 0zm4.962 7.224c.1-.002.321.023.465.14a.506.506 0 0 1 .171.325c.016.093.036.306.02.472-.18 1.898-.962 6.502-1.36 8.627-.168.9-.499 1.201-.82 1.23-.696.065-1.225-.46-1.9-.902-1.056-.693-1.653-1.124-2.678-1.8-1.185-.78-.417-1.21.258-1.91.177-.184 3.247-2.977 3.307-3.23.007-.032.014-.15-.056-.212s-.174-.041-.249-.024c-.106.024-1.793 1.14-5.061 3.345-.48.33-.913.49-1.302.48-.428-.008-1.252-.241-1.865-.44-.752-.245-1.349-.374-1.297-.789.027-.216.325-.437.893-.663 3.498-1.524 5.83-2.529 6.998-3.014 3.332-1.386 4.025-1.627 4.476-1.635z"
            />
          </svg>
          <span>Написать в Telegram</span>
        </a>

        <a :href="resumePdfUrl"
          download="Rezeda_Dinieva_Frontend_CV.pdf"
          class="inline-flex items-center gap-2 px-5 py-3.5 text-sm sm:text-base font-medium text-gray-100 bg-special hover:bg-special1 border border-indigo-400/30 rounded-xl transition-colors"
        >
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24" aria-hidden="true">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 4v12m0 0l-4-4m4 4l4-4M4 20h16" />
          </svg>
          <span>Скачать резюме (PDF)</span>
        </a>
      </div>
    </div>
  </section>
</template>
<style scoped>
.about-page {
  padding-top: 40px;
  padding-bottom: 48px;
}

.about-intro {
  margin-bottom: 48px;
}

.about-directions {
  margin-bottom: 56px;
}

.about-skills {
  //margin-bottom: 56px;
}

.skill-row {
  padding-bottom: 28px;
}

.skill-row:last-child {
  border-bottom: none;
}
</style>
