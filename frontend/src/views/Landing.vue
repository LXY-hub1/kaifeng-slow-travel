<template>
  <main class="landing-page">
    <header class="kaifeng-hero">
      <div class="hero-copy">
        <p class="hero-location">{{ t('kaifeng.destination') }}</p>
        <h1>{{ t('kaifeng.headline') }}</h1>
        <p>{{ t('kaifeng.intro') }}</p>
        <RouterLink class="kaifeng-action" :to="{ name: 'Planner' }">{{ t('kaifeng.cta') }}</RouterLink>
      </div>
    </header>

    <section class="trip-ideas" aria-labelledby="trip-ideas-title">
      <h2 id="trip-ideas-title">{{ t('kaifeng.presetsLabel') }}</h2>
      <div class="idea-grid">
        <RouterLink v-for="preset in presets" :key="preset.id" class="idea-card"
          :to="{ name: 'Planner', query: { preset: preset.id } }">
          <span class="idea-duration">{{ t('common.dayCount', { count: preset.days }) }}</span>
          <strong>{{ t(preset.labelKey) }}</strong>
          <span class="idea-description">{{ t(preset.descriptionKey) }}</span>
          <span class="idea-link">{{ t('kaifeng.cta') }} <span aria-hidden="true">→</span></span>
        </RouterLink>
      </div>
    </section>
  </main>
</template>

<script setup lang="ts">
import { useI18n } from 'vue-i18n'
import { presets } from '@/services/kaifeng'

const { t } = useI18n()
</script>

<style scoped>
.landing-page {
  min-height: 100vh;
  background: #f3e8d7;
  color: #ecf3fa;
  position: relative;
  isolation: isolate;
  overflow-x: hidden; /* 防止水平溢出导致的出界感 */
}

.kaifeng-hero {
  position: relative;
  min-height: clamp(370px, 57svh, 660px);
  display: flex;
  align-items: center;
  padding: 68px max(24px, calc((100vw - 1136px) / 2)) 76px;
  background: linear-gradient(95deg, #211713ed, #21171374 66%, #21171330),
    url('/assets/kaifeng-longting.jpg') center 53% / cover;
  color: #fff5e6;
}
.hero-copy { max-width: 640px; }
.hero-location { font-weight: 650; letter-spacing: .12em; color: #ffddba; }
.hero-copy h1 {
  margin: 10px 0 18px;
  font-family: 'Noto Serif SC', 'Songti SC', SimSun, Georgia, serif;
  font-size: clamp(36px, 6vw, 68px);
  line-height: 1.08;
  font-weight: 800;
  color: inherit;
}
.hero-copy > p:not(.hero-location) { font-size: clamp(16px, 2vw, 20px); margin-bottom: 28px; }
.kaifeng-action {
  display: inline-flex;
  border: 1px solid #c36b52;
  border-radius: 8px;
  padding: 13px 22px;
  background: #a52f23;
  color: #fff9ec;
  font-weight: 700;
}
.kaifeng-action:hover { background: #82221b; color: #fff; }
.trip-ideas { max-width: 1184px; margin: auto; padding: 38px 24px 64px; color: #2f211a; }
.trip-ideas h2 { font: 700 clamp(25px, 5vw, 38px)/1.2 'Songti SC', SimSun, Georgia, serif; margin: 0 0 20px; }
.idea-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 16px; }
.idea-card { display: grid; gap: 8px; min-height: 176px; padding: 20px; background: #fffbf3; border: 1px solid #dfc8ad; border-radius: 12px; color: #30211b; }
.idea-card:is(:hover, :focus-visible) { border-color: #9e3928; color: #30211b; box-shadow: 0 5px 18px #61301a21; }
.idea-duration, .idea-link { color: #982d22; font-weight: 650; }
.idea-card strong { font-size: 22px; }
.idea-description { color: #5c4940; }
.idea-link { align-self: end; }
@media (max-width: 680px) { .idea-grid { grid-template-columns: 1fr; } }
</style>
