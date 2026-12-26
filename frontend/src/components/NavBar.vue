<template>
  <header class="site-header">
    <div class="site-bar">
      <RouterLink class="site-brand" :to="{ name: 'Landing' }">
        <img src="/assets/kaifeng-icon.png" alt="" width="32" height="32">
        <span>{{ t('app.brand') }}</span>
      </RouterLink>
      <nav class="site-links" :aria-label="t('kaifeng.navigation')">
        <RouterLink :to="{ name: 'Landing' }">{{ t('kaifeng.home') }}</RouterLink>
        <RouterLink :to="{ name: 'Planner' }">{{ t('home.nav.cta') }}</RouterLink>
        <RouterLink :to="{ name: 'History' }">{{ t('kaifeng.history') }}</RouterLink>
      </nav>
      <div class="site-actions">
        <select v-model="locale" class="locale-select" :aria-label="t('app.language.label')">
          <option value="zh-CN">{{ t('app.language.zh') }}</option>
          <option value="ja-JP">{{ t('app.language.ja') }}</option>
          <option value="en-US">{{ t('app.language.en') }}</option>
        </select>
        <button class="settings-button" type="button" @click="openSettingsDialog">{{ t('kaifeng.settings') }}</button>
      </div>
    </div>
    <a-modal
      v-model:open="settingsVisible"
      class="settings-modal"
      :title="t('settings.title')"
      :width="820"
      :confirm-loading="settingsSaving"
      :ok-text="t('settings.saveApply')"
      :cancel-text="t('settings.cancel')"
      @ok="saveSettingsNow"
    >
      <a-spin :spinning="settingsLoading">
        <section class="runtime-settings-panel">

          <a-form layout="vertical" class="runtime-settings-form">
            <div class="runtime-settings-grid">
              <a-form-item>
                <template #label>
                  <span class="field-label">{{ t('settings.labels.apiBaseUrl') }}</span>
                </template>
                <a-input
                  v-model:value="settingsForm.api_base_url"
                  :placeholder="t('settings.placeholders.apiBaseUrl')"
                  allow-clear
                />
              </a-form-item>

              <a-form-item>
                <template #label>
                  <span class="field-label">{{ t('settings.labels.amapJsKey') }}</span>
                </template>
                <a-input-password v-model:value="settingsForm.vite_amap_web_js_key" allow-clear />
              </a-form-item>

              <a-form-item>
                <template #label>
                  <span class="field-label">{{ t('settings.labels.amapWebKey') }}</span>
                </template>
                <a-input-password v-model:value="settingsForm.vite_amap_web_key" allow-clear />
              </a-form-item>

              <a-form-item>
                <template #label>
                  <span class="field-label">{{ t('settings.labels.googleMapsApiKey') }}</span>
                </template>
                <a-input-password
                  v-model:value="settingsForm.google_maps_api_key"
                  :placeholder="t('settings.placeholders.googleMapsApiKey')"
                  allow-clear
                />
              </a-form-item>

              <a-form-item>
                <template #label>
                  <span class="field-label">{{ t('settings.labels.googleMapsProxy') }}</span>
                </template>
                <a-input
                  v-model:value="settingsForm.google_maps_proxy"
                  :placeholder="t('settings.placeholders.googleMapsProxy')"
                  allow-clear
                />
              </a-form-item>

              <a-form-item>
                <template #label>
                  <span class="field-label">{{ t('settings.labels.openaiBaseUrl') }}</span>
                </template>
                <a-input
                  v-model:value="settingsForm.openai_base_url"
                  :placeholder="t('settings.placeholders.openaiBaseUrl')"
                  allow-clear
                />
              </a-form-item>

              <a-form-item>
                <template #label>
                  <span class="field-label">{{ t('settings.labels.openaiModel') }}</span>
                </template>
                <a-input
                  v-model:value="settingsForm.openai_model"
                  :placeholder="t('settings.placeholders.openaiModel')"
                  allow-clear
                />
              </a-form-item>

              <a-form-item>
                <template #label>
                  <span class="field-label">{{ t('settings.labels.openaiApiKey') }}</span>
                </template>
                <a-input-password v-model:value="settingsForm.openai_api_key" allow-clear />
              </a-form-item>
            </div>

            <a-form-item class="runtime-settings-full">
              <template #label>
                <span class="field-label">{{ t('settings.labels.xhsCookie') }}</span>
              </template>
              <a-textarea
                v-model:value="settingsForm.xhs_cookie"
                :rows="4"
                :placeholder="t('settings.placeholders.xhsCookie')"
                allow-clear
              />
            </a-form-item>
          </a-form>
        </section>
      </a-spin>
    </a-modal>
  </header>
</template>

<script setup lang="ts">
import { reactive, ref } from 'vue'
import { message } from 'ant-design-vue'
import { useI18n } from 'vue-i18n'
import type { RuntimeSettings } from '@/types'
import { getRuntimeSettings, saveRuntimeSettings } from '@/services/api'

const { t, locale } = useI18n()
const settingsVisible = ref(false)
const settingsLoading = ref(false)
const settingsSaving = ref(false)
const settingsForm = reactive<RuntimeSettings>({
  api_base_url: '',
  vite_amap_web_key: '',
  vite_amap_web_js_key: '',
  google_maps_api_key: '',
  google_maps_proxy: '',
  xhs_cookie: '',
  openai_api_key: '',
  openai_base_url: '',
  openai_model: '',
})

const applyRuntimeSettings = (settings: RuntimeSettings) => {
  settingsForm.api_base_url = settings.api_base_url || ''
  settingsForm.vite_amap_web_key = settings.vite_amap_web_key || ''
  settingsForm.vite_amap_web_js_key = settings.vite_amap_web_js_key || ''
  settingsForm.google_maps_api_key = settings.google_maps_api_key || ''
  settingsForm.google_maps_proxy = settings.google_maps_proxy || ''
  settingsForm.xhs_cookie = settings.xhs_cookie || ''
  settingsForm.openai_api_key = settings.openai_api_key || ''
  settingsForm.openai_base_url = settings.openai_base_url || ''
  settingsForm.openai_model = settings.openai_model || ''
}

const openSettingsDialog = async () => {
  settingsVisible.value = true
  settingsLoading.value = true
  try {
    const settings = await getRuntimeSettings()
    applyRuntimeSettings(settings)
  } catch (error: any) {
    message.error(error?.message || t('settings.messages.loadFailed'))
  } finally {
    settingsLoading.value = false
  }
}

const saveSettingsNow = async () => {
  settingsSaving.value = true
  try {
    const payload: RuntimeSettings = {
      api_base_url: settingsForm.api_base_url,
      vite_amap_web_key: settingsForm.vite_amap_web_key,
      vite_amap_web_js_key: settingsForm.vite_amap_web_js_key,
      google_maps_api_key: settingsForm.google_maps_api_key,
      google_maps_proxy: settingsForm.google_maps_proxy,
      xhs_cookie: settingsForm.xhs_cookie,
      openai_api_key: settingsForm.openai_api_key,
      openai_base_url: settingsForm.openai_base_url,
      openai_model: settingsForm.openai_model,
    }
    const saved = await saveRuntimeSettings(payload)
    applyRuntimeSettings(saved)
    message.success(t('settings.messages.saved'))
    settingsVisible.value = false
  } catch (error: any) {
    message.error(error?.message || t('settings.messages.saveFailed'))
  } finally {
    settingsSaving.value = false
  }
}
</script>

<style scoped>
.site-header { position: sticky; top: 0; z-index: 100; background: #fff8ec; color: #38261c; border-bottom: 1px solid #e5cfb6; }
.site-bar { max-width: 1184px; margin: auto; min-height: 64px; padding: 0 24px; display: flex; align-items: center; justify-content: space-between; gap: 16px; }
.site-brand { display: flex; align-items: center; flex: none; gap: 9px; color: #38261c; font-weight: 750; font-size: 17px; }
.site-brand img { border-radius: 7px; }
.site-links { display: flex; align-items: center; gap: 6px; }
.site-links a { padding: 8px 12px; border-radius: 7px; color: #4e392c; font-weight: 620; text-align: center; }
.site-links a:is(:hover, .router-link-exact-active) { background: #f5ddd0; color: #912b22; }
.site-actions { display: flex; gap: 8px; }
.locale-select, .settings-button { min-height: 36px; padding: 0 8px; border: 1px solid #dac3aa; border-radius: 7px; color: #38261c; background: #fffaf2; }
.settings-button:hover { border-color: #a52f23; color: #912b22; }
.runtime-settings-form :deep(.ant-form-item) { margin-bottom: 12px; }
@media (max-width: 680px) {
  .site-bar { flex-wrap: wrap; padding: 8px 12px; gap: 5px 8px; }
  .site-links { order: 3; width: 100%; justify-content: stretch; }
  .site-links a { flex: 1; padding: 7px 4px; }
  .site-brand { font-size: 14px; }
  .site-brand img { width: 26px; height: 26px; }
  .site-actions { gap: 5px; }
}
</style>
