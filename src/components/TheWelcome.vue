<script setup lang="ts">
  import { RouterLink } from 'vue-router';
  const portfolioAnchor = '/cases';
  const githubUrl = 'https://github.com/dinieva';
  const telegramUrl = 'https://t.me/no_idea_tbh';
</script>

<template >
  <div
    class="justify-between items-center flex gap-10 flex-col lg:flex-row w-full"
  >
    <div class="flex-1 flex flex-col items-center lg:items-start justify-center">
      <div class="flex flex-col items-center lg:items-start text-center lg:text-left animate-down">
        <p class="text-[18px] text-gray-300 font-normal mb-2">Привет! Меня зовут</p>
        <h1 class="text-3xl sm:text-[44px] leading-tight font-bold text-white mb-[16px]">Резеда Диниева</h1>
        <div class=" inline-flex items-center px-4 py-1.5 rounded-full text-sm sm:text-base font-medium text-indigo-200 border border-indigo-400/30 bg-transparent mb-[36px]">
          <span class="typewriter-text">
            Frontend-разработчик (Angular / TypeScript)
          </span>
        </div>

          <!-- Ряд кнопок -->
        <div class="flex flex-wrap items-center justify-center lg:justify-start gap-[12px]">
          <RouterLink to="/cases" class="inline-flex items-center gap-2 px-6 py-3 text-sm sm:text-base font-semibold text-white bg-fuchsia-600 hover:bg-fuchsia-500 rounded-xl shadow-lg shadow-fuchsia-600/30 transition-all duration-200 hover:-translate-y-0.5">
            <span>Смотреть проекты</span>
            <span aria-hidden="true">→</span>
          </RouterLink>

          <a :href="githubUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-4 py-3 text-sm sm:text-base font-medium text-white bg-white/5 hover:bg-white/15 border border-white/15 rounded-xl transition-colors">
            <svg class="w-5 h-5 fill-current" viewBox="0 0 24 24" aria-hidden="true">
              <path
                fill-rule="evenodd"
                clip-rule="evenodd"
                d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.53 1.032 1.53 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z"
              />
            </svg>
            <span>GitHub</span>
          </a>

          <a :href="telegramUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-4 py-3 text-sm sm:text-base font-medium text-white bg-white/5 hover:bg-white/15 border border-white/15 rounded-xl transition-colors">
            <svg class="w-5 h-5 fill-current" viewBox="0 0 24 24" aria-hidden="true">
              <path
                d="M11.944 0A12 12 0 0 0 0 12a12 12 0 0 0 12 12 12 12 0 0 0 12-12A12 12 0 0 0 12 0a12 12 0 0 0-.056 0zm4.962 7.224c.1-.002.321.023.465.14a.506.506 0 0 1 .171.325c.016.093.036.306.02.472-.18 1.898-.962 6.502-1.36 8.627-.168.9-.499 1.201-.82 1.23-.696.065-1.225-.46-1.9-.902-1.056-.693-1.653-1.124-2.678-1.8-1.185-.78-.417-1.21.258-1.91.177-.184 3.247-2.977 3.307-3.23.007-.032.014-.15-.056-.212s-.174-.041-.249-.024c-.106.024-1.793 1.14-5.061 3.345-.48.33-.913.49-1.302.48-.428-.008-1.252-.241-1.865-.44-.752-.245-1.349-.374-1.297-.789.027-.216.325-.437.893-.663 3.498-1.524 5.83-2.529 6.998-3.014 3.332-1.386 4.025-1.627 4.476-1.635z"
              />
            </svg>
            <span>Telegram</span>
          </a>
        </div>
      </div>
    </div>
    <div class="flex flex-col items-center justify-center">
      <div
        class="bg-blue-300 rounded-full border-gray-300 lg:h-[500px] lg:w-[500px] hover:shadow-2xl relative h-[250px] w-[250px] flex flex-wrap animate-up"
      >
        <picture>
          <source
            srcset="../assets/photo-3.jpg"
            media="(min-width: 1000px)"
            class="object-cover shadow-3xl rounded-full absolute top-0 right-2 h-[100%] w-[100%] animate-up delay-1000"
          />
          <img
            src="../assets/photo-1.jpg"
            alt="Картинка с размерами"
            class="object-cover shadow-3xl rounded-full absolute top-0 right-2 h-[100%] w-[100%] animate-up delay-1000"
          />
        </picture>
      </div>
    </div>
  </div>
</template>

<style scoped>
  .typewriter-text {
    display: inline-block;
    overflow: hidden;
    white-space: nowrap;
    border-right: 2px solid #e879f9;
    max-width: 0;
    animation:
      typing 2.2s steps(43, end) forwards,
      blink 0.75s step-end infinite;
  }

  @keyframes typing {
    from {
      max-width: 0;
    }
    to {
      max-width: 100%;
    }
  }

  @keyframes blink {
    0%, 100% {
      border-color: transparent;
    }
    50% {
      border-color: #e879f9;
    }
  }
</style>