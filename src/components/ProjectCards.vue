<template>
  <section id="projects" class="projects-section py-7 px-3">
    <div class="section-container">
      <h2 class="section-title text-center">
        {{ t('sections.projects') }}
      </h2>
      <p class="section-subtitle text-center">{{ t('project.subtitle') }}</p>

      <!-- Em destaque: o primeiro largo, os outros três lado a lado -->
      <article v-if="main" class="card card--wide">
        <button type="button" class="shot" :aria-label="`${t('project.details')}: ${main.title}`" @click="openProject(main)">
          <img :src="main.cover" alt="" loading="lazy" />
        </button>
        <div class="body body--wide">
          <h3 class="so-leitor">{{ main.title }}</h3>
          <p class="desc desc--lg">{{ main.descriptions[0] }}</p>
          <ul class="tech">
            <li v-for="tag in main.tech" :key="tag">{{ tag }}</li>
          </ul>
          <div class="actions">
            <a v-if="main.liveUrl" :href="main.liveUrl" target="_blank" rel="noopener" class="btn btn--primary">
              {{ t('project.open') }} <i class="pi pi-arrow-up-right"></i>
            </a>
            <a v-if="main.githubUrl" :href="main.githubUrl" target="_blank" rel="noopener" class="btn btn--ghost">GitHub</a>
            <button type="button" class="btn btn--ghost" @click="openProject(main)">{{ t('project.details') }}</button>
          </div>
        </div>
      </article>

      <div class="featured">
        <article v-for="project in featured" :key="project.id" class="card">
          <button type="button" class="shot" :aria-label="`${t('project.details')}: ${project.title}`" @click="openProject(project)">
            <img :src="project.cover" alt="" loading="lazy" />
          </button>
          <div class="body">
            <h3 class="so-leitor">{{ project.title }}</h3>
            <p class="desc">{{ project.descriptions[0] }}</p>
            <ul class="tech">
              <li v-for="tag in project.tech" :key="tag">{{ tag }}</li>
            </ul>
            <div class="actions">
              <a v-if="project.liveUrl" :href="project.liveUrl" target="_blank" rel="noopener" class="btn btn--primary">
                {{ t('project.open') }} <i class="pi pi-arrow-up-right"></i>
              </a>
              <a v-if="project.githubUrl" :href="project.githubUrl" target="_blank" rel="noopener" class="btn btn--ghost btn--icon" aria-label="GitHub" title="GitHub"><i class="pi pi-github"></i></a>
              <button type="button" class="btn btn--ghost" @click="openProject(project)">{{ t('project.details') }}</button>
            </div>
          </div>
        </article>
      </div>

      <!-- Os restantes -->
      <h3 class="more">{{ t('project.more') }}</h3>
      <div class="grid">
        <article v-for="project in others" :key="project.id" class="card card--small">
          <img :src="project.cover" alt="" class="thumb" loading="lazy" />
          <div class="body body--small">
            <h3 class="so-leitor">{{ project.title }}</h3>
            <p class="desc desc--sm">{{ project.descriptions[0] }}</p>
            <ul class="tech tech--sm">
              <li v-for="tag in project.tech" :key="tag">{{ tag }}</li>
            </ul>
            <div class="links">
              <a v-if="project.liveUrl" :href="project.liveUrl" target="_blank" rel="noopener" class="link link--primary">
                {{ t('project.open') }} <i class="pi pi-arrow-up-right"></i>
              </a>
              <span v-if="project.note" class="link link--note">{{ project.note }}</span>
              <a v-if="project.githubUrl" :href="project.githubUrl" target="_blank" rel="noopener" class="link">GitHub</a>
              <!-- O cartão todo abre os detalhes; os links acima ficam por cima -->
              <button type="button" class="link link--details" @click="openProject(project)">{{ t('project.details') }}</button>
            </div>
          </div>
        </article>
      </div>
    </div>

    <Dialog v-model:visible="dialogVisible" modal dismissableMask :showHeader="false" class="project-dialog">
      <template v-if="selectedProject">
        <div class="dialog-hero">
          <Galleria :value="selectedProject.screens" :showThumbnails="false" :showItemNavigators="selectedProject.screens.length > 1" :showIndicators="selectedProject.screens.length > 1" :circular="true">
            <template #item="{ item }">
              <img :src="item.src" :alt="selectedProject.title" class="dialog-hero-img" />
            </template>
          </Galleria>
          <button type="button" class="dialog-close" :aria-label="t('project.close')" @click="dialogVisible = false">
            <i class="pi pi-times"></i>
          </button>
        </div>

        <div class="dialog-content">
          <div class="dialog-header-row">
            <img :src="selectedProject.logo" alt="" class="dialog-logo" />
            <div class="dialog-titles">
              <h2 class="dialog-title">{{ selectedProject.title }}</h2>
              <ul class="tech tech--sm">
                <li v-for="tag in selectedProject.tech" :key="tag">{{ tag }}</li>
              </ul>
            </div>
          </div>

          <div class="dialog-descriptions" :class="{ 'two-cols': selectedProject.descriptions.length > 1 }">
            <p v-for="(desc, i) in selectedProject.descriptions" :key="i">{{ desc }}</p>
          </div>

          <div class="dialog-actions">
            <span v-if="selectedProject.note" class="dialog-note">
              <i class="pi pi-clock"></i> {{ selectedProject.note }}
            </span>
            <a v-if="selectedProject.liveUrl" :href="selectedProject.liveUrl" target="_blank" rel="noopener" class="btn btn--primary">
              {{ t('project.open') }} <i class="pi pi-arrow-up-right"></i>
            </a>
            <a v-if="selectedProject.githubUrl" :href="selectedProject.githubUrl" target="_blank" rel="noopener" class="btn btn--ghost">
              <i class="pi pi-github"></i> GitHub
            </a>
          </div>
        </div>
      </template>
    </Dialog>
  </section>
</template>

<script setup>
import { ref, computed } from 'vue'
import { useI18n } from 'vue-i18n'
import Dialog from 'primevue/dialog'
import Galleria from 'primevue/galleria'

import caforaLogo from '@/images/cafora/logo.png'
import caforaScreen1 from '@/images/cafora/screen1.jpeg'
import caforaScreen2 from '@/images/cafora/screen2.jpeg'
import caforaScreen3 from '@/images/cafora/screen3.jpeg'

import mapMindLogo from '@/images/map-mind/logo.svg'
import mmScreen1 from '@/images/map-mind/screen1.jpeg'
import mmScreen2 from '@/images/map-mind/screen2.jpeg'

import wrappedLogo from '@/images/wrapped/logo.svg'
import wrappedScreen1 from '@/images/wrapped/screen1.jpeg'
import wrappedScreen2 from '@/images/wrapped/screen2.jpeg'
import wrappedScreen3 from '@/images/wrapped/screen3.jpeg'

import tempoRealLogo from '@/images/tempo-real/logo.svg'
import trScreen1 from '@/images/tempo-real/screen1.jpeg'
import trScreen2 from '@/images/tempo-real/screen2.jpeg'

import tutubaroesLogo from '@/images/tutubaroes/logo.svg'
import tbScreen1 from '@/images/tutubaroes/screen1.jpeg'
import tbScreen2 from '@/images/tutubaroes/screen2.jpeg'
import tbScreen3 from '@/images/tutubaroes/screen3.jpeg'

import cicloLogo from '@/images/ciclo/logo.png'
import ciScreen1 from '@/images/ciclo/screen1.jpeg'
import ciScreen2 from '@/images/ciclo/screen2.jpeg'

import flappyLogo from '@/images/flappy-duck/logo.png'
import fdScreen1 from '@/images/flappy-duck/screen1.jpeg'
import fdScreen2 from '@/images/flappy-duck/screen2.jpeg'

import juLogo from '@/images/ju-adventures/logo.png'
import juScreen1 from '@/images/ju-adventures/screen1.jpeg'
import juScreen2 from '@/images/ju-adventures/screen2.jpeg'

import ticTacToeLogo from '@/images/tic-tac-toe/logo.svg'
import ttScreen1 from '@/images/tic-tac-toe/screen1.jpeg'
import ttScreen2 from '@/images/tic-tac-toe/screen2.jpeg'
import ttScreen3 from '@/images/tic-tac-toe/screen3.jpeg'

import timerLogo from '@/images/timer/logo.svg'
import tmScreen1 from '@/images/timer/screen1.jpeg'
import tmScreen2 from '@/images/timer/screen2.jpeg'
import tmScreen3 from '@/images/timer/screen3.jpeg'

import weatherLogo from '@/images/weather/logo.svg'
import wtScreen1 from '@/images/weather/screen1.jpeg'
import wtScreen2 from '@/images/weather/screen2.jpeg'
import wtScreen3 from '@/images/weather/screen3.jpeg'

const { t } = useI18n()
const dialogVisible = ref(false)
const selectedProject = ref(null)

import caforaCover from '@/images/covers/ca-fora.jpg'
import roletaCover from '@/images/covers/roleta.jpg'
import roletaLogo from '@/images/roleta/logo.png'
import roletaScreen1 from '@/images/roleta/screen1.jpeg'
import roletaScreen2 from '@/images/roleta/screen2.jpeg'
import mapmindCover from '@/images/covers/map-mind.jpg'
import wrappedCover from '@/images/covers/wrapped.jpg'
import tempoRealCover from '@/images/covers/tempo-real.jpg'
import tutubaroesCover from '@/images/covers/tutubaroes.jpg'
import cicloCover from '@/images/covers/ciclo.jpg'
import flappyCover from '@/images/covers/flappy-duck.jpg'
import juCover from '@/images/covers/ju-adventures.jpg'
import ticTacToeCover from '@/images/covers/tic-tac-toe.jpg'
import timerCover from '@/images/covers/timer.jpg'
import weatherCover from '@/images/covers/weather.jpg'

const screens = (...list) => list.map((src) => ({ src }))

// Por ordem: os três primeiros ficam em destaque
const projects = computed(() => [
  {
    id: 'ca-fora',
    cover: caforaCover,
    logo: caforaLogo,
    title: t('project.cafora.title'),
    descriptions: [t('project.cafora.desc1'), t('project.cafora.desc2')],
    tech: ['Nuxt', 'Vue', 'Postgres', 'Docker', t('project.cafora.server')],
    liveUrl: 'https://ca-fora.com/',
    githubUrl: '',
    screens: screens(caforaScreen1, caforaScreen2, caforaScreen3),
  },
  {
    id: 'map-mind',
    cover: mapmindCover,
    logo: mapMindLogo,
    title: t('project.mapmind.title'),
    descriptions: [t('project.mapmind.desc1'), t('project.mapmind.desc2')],
    tech: ['Vue 3', 'Vite', 'Android'],
    liveUrl: 'https://mapmind.helderzx.com/',
    githubUrl: '',
    screens: screens(mmScreen1, mmScreen2),
  },
  {
    id: 'wrapped',
    cover: wrappedCover,
    logo: wrappedLogo,
    title: t('project.wrapped.title'),
    descriptions: [t('project.wrapped.desc1'), t('project.wrapped.desc2')],
    tech: ['Vue 3', 'Tailwind', 'JSZip'],
    liveUrl: 'https://whatsapp-wrapped.helderzx.com/',
    githubUrl: 'https://github.com/HelderZX/whatsapp-wrapped',
    screens: screens(wrappedScreen1, wrappedScreen2, wrappedScreen3),
  },
  {
    id: 'roleta',
    cover: roletaCover,
    logo: roletaLogo,
    title: t('project.roleta.title'),
    descriptions: [t('project.roleta.desc1'), t('project.roleta.desc2')],
    tech: ['Nuxt', 'Vue', 'Supabase', 'Tailwind'],
    liveUrl: 'https://roleta.helderzx.com/',
    githubUrl: '',
    screens: screens(roletaScreen1, roletaScreen2),
  },
  {
    id: 'tempo-real',
    cover: tempoRealCover,
    logo: tempoRealLogo,
    title: t('project.temporeal.title'),
    descriptions: [t('project.temporeal.desc1'), t('project.temporeal.desc2')],
    tech: ['SvelteKit', 'MapLibre', 'PWA'],
    liveUrl: 'https://temporeal.helderzx.com/',
    githubUrl: '',
    screens: screens(trScreen1, trScreen2),
  },
  {
    id: 'tutubaroes',
    cover: tutubaroesCover,
    logo: tutubaroesLogo,
    title: t('project.tutubaroes.title'),
    descriptions: [t('project.tutubaroes.desc1'), t('project.tutubaroes.desc2')],
    tech: ['HTML', 'CSS', 'JavaScript'],
    liveUrl: 'https://sharks.helderzx.com/',
    githubUrl: 'https://github.com/HelderZX/shark',
    screens: screens(tbScreen1, tbScreen2, tbScreen3),
  },
  {
    id: 'ciclo',
    cover: cicloCover,
    logo: cicloLogo,
    title: t('project.ciclo.title'),
    descriptions: [t('project.ciclo.desc1'), t('project.ciclo.desc2')],
    tech: ['React Native', 'Expo'],
    liveUrl: '',
    githubUrl: '',
    note: t('project.ciclo.soon'),
    screens: screens(ciScreen1, ciScreen2),
  },
  {
    id: 'flappy-duck',
    cover: flappyCover,
    logo: flappyLogo,
    title: t('project.flappyduck.title'),
    descriptions: [t('project.flappyduck.desc1'), t('project.flappyduck.desc2')],
    tech: ['GameMaker', 'JavaScript', 'Canvas', 'Android'],
    liveUrl: 'https://flappy-duck.helderzx.com/',
    githubUrl: 'https://github.com/HelderZX/flappy-duck',
    screens: screens(fdScreen1, fdScreen2),
  },
  {
    id: 'ju-adventures',
    cover: juCover,
    logo: juLogo,
    title: t('project.juadventures.title'),
    descriptions: [t('project.juadventures.desc1'), t('project.juadventures.desc2')],
    tech: ['GameMaker', 'JavaScript', 'Canvas'],
    liveUrl: 'https://ju-adventures.helderzx.com/',
    githubUrl: 'https://github.com/HelderZX/ju-adventures',
    screens: screens(juScreen1, juScreen2),
  },
  {
    id: 'tic-tac-toe',
    cover: ticTacToeCover,
    logo: ticTacToeLogo,
    title: t('project.tictactoe.title'),
    descriptions: [t('project.tictactoe.desc1'), t('project.tictactoe.desc2')],
    tech: ['HTML', 'CSS', 'JavaScript', 'React Native', 'Expo'],
    liveUrl: 'https://helderzx.github.io/tic-tac-toe/',
    githubUrl: 'https://github.com/HelderZX/tic-tac-toe',
    screens: screens(ttScreen1, ttScreen2, ttScreen3),
  },
  {
    id: 'timer',
    cover: timerCover,
    logo: timerLogo,
    title: t('project.timer.title'),
    descriptions: [t('project.timer.desc')],
    tech: ['HTML', 'CSS', 'JavaScript'],
    liveUrl: 'https://helderzx.github.io/clock/',
    githubUrl: 'https://github.com/HelderZX/clock',
    screens: screens(tmScreen1, tmScreen2, tmScreen3),
  },
  {
    id: 'weather',
    cover: weatherCover,
    logo: weatherLogo,
    title: t('project.weather.title'),
    descriptions: [t('project.weather.desc')],
    tech: ['JavaScript', 'OpenWeatherMap'],
    liveUrl: 'https://weather.helderzx.com/',
    githubUrl: 'https://github.com/HelderZX/weather',
    screens: screens(wtScreen1, wtScreen2, wtScreen3),
  },
])

const main = computed(() => projects.value[0])
const featured = computed(() => projects.value.slice(1, 4))
const others = computed(() => projects.value.slice(4))

function openProject(project) {
  selectedProject.value = project
  dialogVisible.value = true
}
</script>

<style scoped>
.projects-section {
  background: #161616;
  --curva: cubic-bezier(0.2, 0.8, 0.2, 1);
}

.section-container {
  max-width: 1120px;
  margin: 0 auto;
}

.section-title {
  font-family: 'Space Grotesk', sans-serif;
  font-size: 1.8rem;
  font-weight: 500;
  letter-spacing: 1px;
  text-transform: uppercase;
  color: #fff;
  margin-bottom: 0.5rem;
}

.section-subtitle {
  color: #a3a3a3;
  font-size: 0.95rem;
  margin: 0 0 2.5rem;
}

/* Cartões */
.card {
  position: relative;
  display: flex;
  flex-direction: column;
  background: #1c1c1c;
  border: 1px solid #2a2a2a;
  border-radius: 20px;
  overflow: hidden;
  transition: border-color 0.24s var(--curva), transform 0.24s var(--curva);
}

.card--wide {
  display: grid;
  grid-template-columns: minmax(0, 1.45fr) minmax(0, 1fr);
  margin-bottom: 1.5rem;
}

.featured {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1.5rem;
}

@media (hover: hover) {
  .card:hover {
    border-color: var(--p-primary-400);
    transform: translateY(-2px);
  }
  .card:hover .shot img,
  .card:hover .thumb {
    transform: scale(1.02);
  }
}

/* Imagem do projeto: a imagem larga da loja, de ponta a ponta */
.shot {
  display: block;
  padding: 0;
  background: #202020;
  border: 0;
  cursor: pointer;
  overflow: hidden;
}

.shot img {
  display: block;
  width: 100%;
  aspect-ratio: 1024 / 500;
  object-fit: cover;
  transition: transform 0.4s var(--curva);
}

.shot:focus-visible {
  outline: 2px solid var(--p-primary-400);
  outline-offset: -2px;
}

/* O nome já está escrito na imagem; fica para quem usa leitor de ecrã */
.so-leitor {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip: rect(0 0 0 0);
  white-space: nowrap;
}

.body {
  display: flex;
  flex-direction: column;
  gap: 0.9rem;
  padding: 1.5rem 1.6rem 1.6rem;
  flex: 1;
}

.body--wide {
  padding: 2.2rem 2.2rem 2rem;
  gap: 1rem;
}








.desc {
  margin: 0;
  font-size: 0.95rem;
  line-height: 1.6;
  color: #c9c9c9;
}

.desc--lg {
  font-size: 1rem;
}

.desc--sm {
  font-size: 0.875rem;
  line-height: 1.55;
  color: #c2c2c2;
  display: -webkit-box;
  -webkit-line-clamp: 3;
  line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

/* Tecnologias */
.tech {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin: 0;
  padding: 0;
  list-style: none;
}

.tech li {
  font-size: 0.8rem;
  color: #d4d4d4;
  background: #262626;
  border-radius: 999px;
  padding: 0.35rem 0.75rem;
}

.tech--sm {
  gap: 0.4rem;
}

.tech--sm li {
  font-size: 0.75rem;
  padding: 0.3rem 0.65rem;
}

/* Botões */
.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.6rem;
  margin-top: auto;
  padding-top: 0.4rem;
}

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  min-height: 44px;
  padding: 0 1.15rem;
  border-radius: 10px;
  font: 600 0.95rem 'Inter', sans-serif;
  text-decoration: none !important;
  cursor: pointer;
  transition: background 0.18s var(--curva), border-color 0.18s var(--curva), color 0.18s var(--curva), transform 0.18s var(--curva);
}

.btn--icon {
  width: 44px;
  padding: 0;
}

.featured .btn:not(.btn--icon) {
  padding: 0 1rem;
}

.btn i {
  font-size: 0.8rem;
}

.btn--icon i {
  font-size: 1.1rem;
}

.btn:active {
  transform: scale(0.97);
}

.btn--primary {
  background: var(--p-primary-400);
  border: 1px solid var(--p-primary-400);
  color: #161616 !important;
}

.btn--ghost {
  background: transparent;
  border: 1px solid #3a3a3a;
  color: #d4d4d4 !important;
  font-weight: 500;
}

@media (hover: hover) {
  .btn--primary:hover {
    background: var(--p-primary-300);
    border-color: var(--p-primary-300);
  }
  .btn--ghost:hover {
    border-color: var(--p-primary-400);
    color: #fff !important;
  }
}

/* Mais projetos */
.more {
  font-family: 'Space Grotesk', sans-serif;
  font-size: 1.25rem;
  font-weight: 600;
  color: #e5e5e5;
  margin: 3rem 0 1.25rem;
}

.grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1.25rem;
}

.card--small {
  border-radius: 16px;
}

.thumb {
  display: block;
  width: 100%;
  aspect-ratio: 1024 / 500;
  object-fit: cover;
  border-bottom: 1px solid #2a2a2a;
  transition: transform 0.4s var(--curva);
}

.body--small {
  padding: 1.1rem 1.25rem 0.6rem;
  gap: 0.65rem;
}

.links {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0 1.1rem;
  margin-top: auto;
}

.link {
  position: relative;
  z-index: 1;
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  min-height: 44px;
  font: 600 0.875rem 'Inter', sans-serif;
  color: #c2c2c2 !important;
  text-decoration: none !important;
  background: none;
  border: 0;
  padding: 0;
  cursor: pointer;
}

.link i {
  font-size: 0.75rem;
}

.link--primary {
  color: var(--p-primary-400) !important;
}

.link--note {
  color: #a3a3a3 !important;
  font-weight: 500;
  cursor: default;
}

/* O botão Detalhes estica-se pelo cartão todo; Abrir e GitHub ficam por cima */
.link--details {
  position: static;
}

.link--details::after {
  content: '';
  position: absolute;
  inset: 0;
  z-index: 0;
  border-radius: inherit;
}

.link--details:focus-visible::after {
  outline: 2px solid var(--p-primary-400);
  outline-offset: -2px;
}

@media (hover: hover) {
  .link:hover {
    color: #fff !important;
  }
  .link--primary:hover {
    color: var(--p-primary-300) !important;
  }
}

.card--small:active {
  transform: scale(0.98);
}

/* Tablet */
@media (max-width: 960px) {
  .card--wide {
    grid-template-columns: 1fr;
  }
  .body--wide {
    padding: 1.5rem 1.6rem 1.6rem;
  }
  .grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

/* Os três destaques só cabem lado a lado com os botões numa linha a partir daqui */
@media (max-width: 999px) {
  .featured {
    grid-template-columns: 1fr;
  }
}

/* Telemóvel: tudo numa coluna; os pequenos dois a dois */
@media (max-width: 640px) {
  .featured {
    gap: 1rem;
  }
  .card--wide {
    margin-bottom: 1rem;
  }
  .body,
  .body--wide {
    padding: 1.1rem 1.1rem 1.2rem;
    gap: 0.75rem;
  }
  .actions .btn--primary {
    flex: 1;
  }
  .grid {
    gap: 0.75rem;
  }
  .body--small {
    padding: 0.75rem 0.75rem 0.85rem;
    gap: 0.5rem;
  }
  .desc--sm {
    font-size: 0.8rem;
  }
  .tech--sm li {
    font-size: 0.7rem;
    padding: 0.2rem 0.5rem;
  }
  /* No telemóvel o cartão pequeno inteiro abre os detalhes */
  .links .link:not(.link--details) {
    display: none;
  }
  .link--details {
    min-height: 0;
    font-size: 0;
  }
}

@media (prefers-reduced-motion: reduce) {
  .card,
  .shot img,
  .thumb,
  .btn {
    transition: none;
  }
  .card:hover,
  .card--small:active,
  .btn:active {
    transform: none;
  }
  .card:hover .shot img,
  .card:hover .thumb {
    transform: none;
  }
}
</style>

<style>
/* ── Janela de um projeto ── */
.project-dialog.p-dialog {
  background: #181818 !important;
  border: 1px solid #2a2a2a !important;
  border-radius: 20px !important;
  overflow: hidden;
  width: min(1000px, 94vw) !important;
  box-shadow: 0 40px 120px rgba(0, 0, 0, 0.6) !important;
}

.project-dialog .p-dialog-content {
  background: transparent !important;
  padding: 0 !important;
  color: #ccc !important;
}

.dialog-hero {
  position: relative;
  background: #202020;
  padding: 24px 24px 0;
}

.dialog-hero-img {
  width: 100%;
  display: block;
  aspect-ratio: 1920 / 869;
  object-fit: cover;
  object-position: left top;
  border-radius: 12px 12px 0 0;
}

.dialog-close {
  position: absolute;
  top: 12px;
  right: 12px;
  z-index: 2;
  width: 44px;
  height: 44px;
  border-radius: 50%;
  border: 1px solid #3a3a3a;
  background: #181818;
  color: #e5e5e5;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: border-color 0.18s, color 0.18s;
}

@media (hover: hover) {
  .dialog-close:hover {
    border-color: var(--p-primary-400);
    color: #fff;
  }
}

.dialog-content {
  padding: 1.5rem 2rem 1.8rem;
}

.dialog-header-row {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1.2rem;
}

.dialog-titles {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  min-width: 0;
}

.dialog-logo {
  width: 52px;
  height: 52px;
  object-fit: contain;
  border-radius: 13px;
  flex-shrink: 0;
}

.dialog-title {
  font-family: 'Space Grotesk', sans-serif;
  font-size: 1.6rem;
  font-weight: 600;
  color: #fff;
  margin: 0;
  line-height: 1.1;
}

.dialog-descriptions p {
  font-size: 0.95rem;
  color: #c9c9c9;
  line-height: 1.65;
  margin: 0 0 0.6rem;
}

.dialog-descriptions.two-cols {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 1.75rem;
}

.dialog-descriptions.two-cols p {
  margin: 0;
}

.dialog-actions {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.75rem;
  margin-top: 1.4rem;
}

.dialog-actions:empty {
  display: none;
}

.dialog-note {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.9rem;
  color: #a3a3a3;
}

@media (max-width: 640px) {
  .dialog-hero {
    padding: 14px 14px 0;
  }
  .dialog-content {
    padding: 1.1rem 1.2rem 1.3rem;
  }
  .dialog-title {
    font-size: 1.3rem;
  }
  .dialog-descriptions.two-cols {
    display: block;
  }
  .dialog-descriptions.two-cols p {
    margin: 0 0 0.6rem;
  }
}

/* Galleria */
.project-dialog .p-galleria {
  background: transparent !important;
  border: 0 !important;
  border-radius: 0 !important;
}

.project-dialog .p-galleria-indicator-list {
  padding: 0.75rem 0 !important;
  background: #181818 !important;
  border-top: 1px solid #2a2a2a;
  margin: 0 -24px;
}

.project-dialog .p-galleria-indicator-button {
  width: 8px !important;
  height: 8px !important;
  border-radius: 4px !important;
  background: #4a4a4a !important;
  transition: width 0.24s cubic-bezier(0.2, 0.8, 0.2, 1), background 0.24s !important;
}

.project-dialog .p-galleria-indicator-active .p-galleria-indicator-button {
  width: 22px !important;
  background: var(--p-primary-400) !important;
}

.project-dialog .p-galleria-prev-button,
.project-dialog .p-galleria-next-button {
  color: #f2f2f2 !important;
  background: rgba(22, 22, 22, 0.85) !important;
  border-radius: 50% !important;
  width: 44px !important;
  height: 44px !important;
  margin: 0 0.75rem !important;
}

.p-dialog-mask {
  backdrop-filter: blur(4px);
}

@media (max-width: 640px) {
  .project-dialog .p-galleria-indicator-list {
    margin: 0 -14px;
  }
}
</style>
