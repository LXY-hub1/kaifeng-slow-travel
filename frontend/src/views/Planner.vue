<template>
  <main class="planner-page">
    <header class="planner-heading">
      <p>{{ t('kaifeng.destination') }}</p>
      <h1>{{ t('home.nav.cta') }}</h1>
    </header>
    <section class="form-section">
      <div class="form-panel" :style="{ minHeight: panelHeight === 'auto' ? 'auto' : panelHeight + 'px' }" ref="panelRef">
        <a-form v-show="!loading" :model="formData" layout="vertical" @finish="handleSubmit">
          <div class="step">
            <div class="step-head">
              <h3>{{ t('home.step1') }}</h3>
            </div>

            <div class="preset-list" :aria-label="t('kaifeng.presetsLabel')" role="group">
              <button v-for="preset in presets" :key="preset.days" type="button" @click="applyPreset(preset)">
                {{ t(preset.labelKey) }}
              </button>
            </div>

            <!-- 日期与天数 -->
            <div class="grid grid-date">
              <a-form-item name="start_date" :rules="formRules.startDate">
                <template #label>
                  <span class="field-label">{{ t('home.startDateLabel') }}</span>
                </template>
                <a-date-picker
                  v-model:value="formData.start_date"
                  style="width: 100%"
                  size="large"
                  class="field-input"
                  :placeholder="t('home.startDatePlaceholder')"
                />
              </a-form-item>

              <a-form-item>
                <template #label>
                  <span class="field-label">{{ t('home.travelDaysLabel') }}</span>
                </template>
                <a-radio-group v-model:value="formData.days" class="choice-group" :aria-label="t('home.travelDaysLabel')">
                  <a-radio-button v-for="days in 7" :key="days" :value="days">
                    {{ t('common.dayCount', { count: days }) }}
                  </a-radio-button>
                </a-radio-group>
              </a-form-item>
            </div>
            <p v-if="computedEndDate" class="end-date" aria-live="polite">{{ t('kaifeng.endDate', { date: computedEndDate.format('YYYY-MM-DD') }) }}</p>
          </div>

          <div class="step">
            <a-form-item name="preferences">
              <template #label>
                <span class="field-label">{{ t('home.interestsLabel') }}</span>
              </template>
              <div class="interest-grid">
                <div class="interest-group" role="group" :aria-label="t('home.interestsLabel')">
                  <button
                    v-for="item in interestOptions"
                    :key="item.value"
                    type="button"
                    class="interest-pill"
                    :class="{ active: formData.preferences.includes(item.value) }"
                    :aria-pressed="formData.preferences.includes(item.value)"
                    @click="togglePreference(item.value)"
                  >{{ t(item.labelKey) }}</button>
                </div>
              </div>
            </a-form-item>
          </div>

          <details class="planner-options">
            <summary>{{ t('kaifeng.morePreferences') }}</summary>
            <div class="grid grid2">
              <a-form-item name="transportation">
                <template #label>
                  <span class="field-label">{{ t('home.transportationLabel') }}</span>
                </template>
                <a-radio-group v-model:value="formData.transportation" class="choice-group" :aria-label="t('home.transportationLabel')">
                  <a-radio-button value="公共交通">{{ t('home.transportation.public') }}</a-radio-button>
                  <a-radio-button value="自驾">{{ t('home.transportation.drive') }}</a-radio-button>
                  <a-radio-button value="步行">{{ t('home.transportation.walk') }}</a-radio-button>
                  <a-radio-button value="混合">{{ t('home.transportation.mixed') }}</a-radio-button>
                </a-radio-group>
              </a-form-item>

              <a-form-item name="accommodation">
                <template #label>
                  <span class="field-label">{{ t('home.accommodationLabel') }}</span>
                </template>
                <a-radio-group v-model:value="formData.accommodation" class="choice-group" :aria-label="t('home.accommodationLabel')">
                  <a-radio-button value="经济型酒店">{{ t('home.accommodation.budget') }}</a-radio-button>
                  <a-radio-button value="舒适型酒店">{{ t('home.accommodation.comfort') }}</a-radio-button>
                  <a-radio-button value="豪华酒店">{{ t('home.accommodation.luxury') }}</a-radio-button>
                  <a-radio-button value="民宿">{{ t('home.accommodation.homestay') }}</a-radio-button>
                </a-radio-group>
              </a-form-item>
            </div>

            <a-form-item name="free_text_input">
              <div class="field-textarea">
                <a-textarea
                  v-model:value="formData.free_text_input"
                  :placeholder="t('home.specialNeedsPlaceholder')"
                  :rows="4"
                  size="large"
                  class="special-textarea"
                />
              </div>
            </a-form-item>
          </details>

          <a-form-item>
            <button type="submit" class="btn btn-danger btn-round submit-btn" :class="{ loading }" :disabled="loading">
              <span v-if="!loading">{{ t('home.submit') }}</span>
              <span v-else class="loading-row">
                <i class="spinner"></i>
                {{ t('home.submitting') }}
              </span>
            </button>
          </a-form-item>
        </a-form>

        <!-- Node Loading Stepper -->
        <div v-show="loading" class="stepper-wrapper">
          <div class="stepper-header">
            <h2 class="stepper-title">{{ t('home.loading.planCode', { code: planCode }) }}</h2>
            <p class="stepper-subtitle">{{ t('home.loading.preparing') }}</p>
          </div>
          
          <div class="stepper-container">
            <!-- Step 1: Searching Attractions -->
            <div class="step-node" :class="{ active: loadingProgress >= 0 && loadingProgress <= 30, completed: loadingProgress > 30 }">
              <div class="node-icon">
                <i v-if="loadingProgress >= 0 && loadingProgress <= 30" class="spinner-small"></i>
                <svg v-else width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"></path><circle cx="12" cy="10" r="3"></circle></svg>
              </div>
              <p class="node-text">{{ loadingProgress > 30 ? t('home.loading.searchedAttractions') : t('home.loading.searchingAttractions') }}</p>
            </div>
            <div class="step-divider" :class="{ completed: loadingProgress > 30 }"></div>

            <!-- Step 2: Weather -->
            <div class="step-node" :class="{ active: loadingProgress > 30 && loadingProgress <= 50, completed: loadingProgress > 50 }">
              <div class="node-icon">
                <i v-if="loadingProgress > 30 && loadingProgress <= 50" class="spinner-small"></i>
                <svg v-else width="20px" height="20px" viewBox="0 0 24 24" fill="currentColor" xmlns="http://www.w3.org/2000/svg">
                  <path d="M10.5 1.5V3.1M3.6 10H2M5.4512 4.95137L4.31982 3.82M15.5498 4.95137L16.6812 3.82M19 10H17.4M6.50007 10.0001C6.50007 7.79093 8.29093 6.00007 10.5001 6.00007C12.0061 6.00007 13.3177 6.83235 14.0001 8.06206M6 22C3.79086 22 2 20.2091 2 18C2 15.7909 3.79086 14 6 14C6.46419 14 6.90991 14.0791 7.32442 14.2245C8.04061 12.3396 9.86387 11 12 11C14.1361 11 15.9594 12.3396 16.6756 14.2245C17.0901 14.0791 17.5358 14 18 14C20.2091 14 22 15.7909 22 18C22 20.2091 20.2091 22 18 22C13.3597 22 9.87921 22 6 22Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
                </svg>
              </div>
              <p class="node-text">{{ loadingProgress > 50 ? t('home.loading.queriedWeather') : t('home.loading.queryingWeather') }}</p>
            </div>
            <div class="step-divider" :class="{ completed: loadingProgress > 50 }"></div>

            <!-- Step 3: Hotels -->
            <div class="step-node" :class="{ active: loadingProgress > 50 && loadingProgress <= 70, completed: loadingProgress > 70 }">
              <div class="node-icon">
                <i v-if="loadingProgress > 50 && loadingProgress <= 70" class="spinner-small"></i>
                <svg v-else fill="currentColor" width="25px" height="25px" viewBox="0 0 24 24" version="1.1" xml:space="preserve" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
                    <g id="Layer_Grid"/><g id="Layer_2">
                    <path d="M21,8c0-2.2-1.8-4-4-4H7C4.8,4,3,5.8,3,8v3.8c-0.6,0.5-1,1.3-1,2.2v2.7V17v2c0,0.6,0.4,1,1,1s1-0.4,1-1v-1h16v1   c0,0.6,0.4,1,1,1s1-0.4,1-1v-2v-0.3V14c0-0.9-0.4-1.7-1-2.2V8z M5,8c0-1.1,0.9-2,2-2h10c1.1,0,2,0.9,2,2v3h-1v-1c0-1.7-1.3-3-3-3   h-1c-0.8,0-1.5,0.3-2,0.8C11.5,7.3,10.8,7,10,7H9c-1.7,0-3,1.3-3,3v1H5V8z M16,10v1h-3v-1c0-0.6,0.4-1,1-1h1C15.6,9,16,9.4,16,10z    M11,10v1H8v-1c0-0.6,0.4-1,1-1h1C10.6,9,11,9.4,11,10z M20,16H4v-2c0-0.6,0.4-1,1-1h3h3h2h3h3c0.6,0,1,0.4,1,1V16z"/></g>
                </svg>
              </div>
              <p class="node-text">{{ loadingProgress > 70 ? t('home.loading.recommendedHotels') : t('home.loading.recommendingHotels') }}</p>
            </div>
            <div class="step-divider" :class="{ completed: loadingProgress > 70 }"></div>

            <!-- Step 4: Planning -->
            <div class="step-node" :class="{ active: loadingProgress > 70 && loadingProgress < 100, completed: loadingProgress >= 100 }">
              <div class="node-icon">
                <i v-if="loadingProgress > 70 && loadingProgress < 100" class="spinner-small"></i>
                <svg v-else width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="9 11 12 14 22 4"></polyline><path d="M21 12v7a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11"></path></svg>
              </div>
              <p class="node-text">{{ loadingProgress >= 100 ? t('home.loading.done') : t('home.loading.generatingPlan') }}</p>
            </div>
          </div>
          
          <div class="stepper-footer">
            <h3>{{ loadingStatus }}</h3>
            <p v-if="loadingProgress < 100">{{ t('home.loading.workingTogether') }}</p>
            <p v-else>{{ t('home.loading.donePrepare') }}</p>
          </div>
        </div>
      </div>
    </section>

  </main>
</template>

<script setup lang="ts">
import { computed, onUnmounted, reactive, ref, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { useI18n } from 'vue-i18n'
import { message } from 'ant-design-vue'
import { generateTripPlan } from '@/services/api'
import { getCurrentLocale } from '@/i18n'
import { KAIFENG, presets } from '@/services/kaifeng'
import type { TripFormData, TripTaskEvent } from '@/types'
import type { Dayjs } from 'dayjs'

type PlannerFormData = {
  days: number
  start_date: Dayjs | null
  transportation: string
  accommodation: string
  preferences: string[]
  free_text_input: string
}

const router = useRouter()
const route = useRoute()
const { t } = useI18n()

const loading = ref(false)
const loadingProgress = ref(0)
const loadingStatus = ref('')
const panelRef = ref<HTMLElement | null>(null)
const panelHeight = ref<number | string>('auto')
const planCode = ref('')
const getStageStatusText = (stage: TripTaskEvent['stage']) => {
  if (stage === 'submitted' || stage === 'initializing') return t('home.loading.initializing')
  if (stage === 'attraction_search') return t('home.loading.searchingAttractions')
  if (stage === 'weather_search') return t('home.loading.queryingWeather')
  if (stage === 'hotel_search') return t('home.loading.recommendingHotels')
  if (stage === 'planning') return t('home.loading.generatingPlan')
  if (stage === 'graph_building') return t('home.loading.generatingPlan')
  if (stage === 'completed') return t('home.loading.done')
  return t('home.loading.initializing')
}

const interestOptions = [
  { value: '宋文化', labelKey: 'kaifeng.song' },
  { value: '古城夜游', labelKey: 'kaifeng.night' },
  { value: '开封美食', labelKey: 'kaifeng.food' },
  { value: '亲子慢游', labelKey: 'kaifeng.family' },
]
const formRules = computed(() => ({
  startDate: [{ required: true, message: t('home.startDateRequired') }],
}))

const formData = reactive<PlannerFormData>({
  days: 2,
  start_date: null,
  transportation: '公共交通',
  accommodation: '经济型酒店',
  preferences: [],
  free_text_input: '',
})

const computedEndDate = computed(() => formData.start_date?.add(formData.days - 1, 'day'))

const applyPreset = (preset: (typeof presets)[number]) => {
  formData.days = preset.days
  formData.preferences = [...preset.preferences]
}

const togglePreference = (value: string) => {
  const index = formData.preferences.indexOf(value)
  if (index === -1) formData.preferences.push(value)
  else formData.preferences.splice(index, 1)
}

watch(() => route.query.preset, (key) => {
  const preset = presets.find(item => item.id === key)
  if (preset) applyPreset(preset)
}, { immediate: true })

let plannerActive = true
onUnmounted(() => { plannerActive = false })

const handleSubmit = async () => {
  if (loading.value) return
  if (!formData.start_date) {
    message.error(t('home.messages.selectDate'))
    return
  }
  if (panelRef.value) {
    panelHeight.value = panelRef.value.offsetHeight
  }

  loading.value = true
  loadingProgress.value = 5
  loadingStatus.value = t('home.loading.initializing')
  planCode.value = ''

  try {
    sessionStorage.removeItem('tripPlan')
    sessionStorage.removeItem('graphData')
    sessionStorage.removeItem('planId')

    const endDate = formData.start_date.add(formData.days - 1, 'day')
    const requestData: TripFormData = {
      city: KAIFENG,
      cities: [{ city: KAIFENG, days: formData.days }],
      start_date: formData.start_date.format('YYYY-MM-DD'),
      end_date: endDate.format('YYYY-MM-DD'),
      travel_days: formData.days,
      transportation: formData.transportation,
      accommodation: formData.accommodation,
      preferences: formData.preferences,
      free_text_input: formData.free_text_input,
      language: getCurrentLocale(),
    }

    const response = await generateTripPlan(requestData, {
      onTaskCreated: (task) => {
        planCode.value = task.plan_id || task.task_id
        loadingProgress.value = 5
        loadingStatus.value = t('home.loading.initializing')
      },
      onTaskEvent: (event) => {
        if (event.plan_id) planCode.value = event.plan_id
        if (Number.isFinite(event.progress)) {
          loadingProgress.value = Math.max(0, Math.min(100, event.progress))
        }
        loadingStatus.value = event.message || getStageStatusText(event.stage)
      }
    })

    if (!plannerActive) return
    loadingProgress.value = 100
    loadingStatus.value = t('home.loading.done')

    if (response.success && response.data) {
      const planId = response.plan_id || planCode.value
      sessionStorage.setItem('tripPlan', JSON.stringify(response.data))
      if (response.graph_data) sessionStorage.setItem('graphData', JSON.stringify(response.graph_data))
      if (planId) sessionStorage.setItem('planId', planId)
      message.success(t('home.messages.generateSuccess'))
      await router.push({ name: 'Result', query: planId ? { plan_id: planId } : {} })
    } else {
      sessionStorage.removeItem('tripPlan')
      sessionStorage.removeItem('graphData')
      sessionStorage.removeItem('planId')
      message.error(response.message || t('home.messages.generateFailed'))
    }
  } catch (error: any) {
    if (!plannerActive) return
    sessionStorage.removeItem('tripPlan')
    sessionStorage.removeItem('graphData')
    sessionStorage.removeItem('planId')
    message.error(error.message || t('home.messages.generateRetry'))
  } finally {
    loading.value = false
    loadingProgress.value = 0
    loadingStatus.value = ''
    panelHeight.value = 'auto'
  }
}
</script>

<style scoped>
.planner-options { margin: 0 0 16px; border-top: 1px solid #71564b; }
.planner-options summary { padding: 11px 0; color: #ffe6ca; cursor: pointer; font-weight: 650; }
.planner-page { min-height: 100vh; background: #f3e8d7; }
.planner-heading { width: min(1000px, calc(100% - 36px)); margin: 0 auto; padding-top: 38px; color: #2f211a; }
.planner-heading p { margin: 0 0 8px; color: #8d3527; }
.planner-heading h1 { margin: 0; font: 700 clamp(32px, 6vw, 52px)/1.1 'Songti SC', SimSun, Georgia, serif; }
.preset-list { display: flex; flex-wrap: wrap; gap: 8px; }
.preset-list button { border: 1px solid #a87964; border-radius: 6px; background: #3d2c27; color: #ffe6ca; padding: 8px 12px; }
.preset-list button:hover { background: #60372c; }
.end-date { color: #efc9aa; margin-top: -8px; }
.choice-group { display: flex; flex-wrap: wrap; gap: 6px; }
.choice-group :deep(.ant-radio-button-wrapper) {
  border: 1px solid #a87964; border-radius: 6px; height: auto; min-height: 38px;
  line-height: 1.25; padding: 10px 12px; background: #3d2c27; color: #fff3dd;
}
.choice-group :deep(.ant-radio-button-wrapper::before) { display: none; }
.choice-group :deep(.ant-radio-button-wrapper-checked) { background: #a12f23; color: #fff; border-color: #edac8e; }
.form-section {
  margin-top: 0;
  padding: 34px 20px 48px;
  position: relative;
  z-index: 3;
}

.form-panel {
  max-width: 1000px;
  margin: 0 auto;
  border: 1.2px solid rgba(236, 243, 250, 0.2);
  border-radius: 22px;
  background: #30241f;
  backdrop-filter: blur(18px);
  box-shadow: 0 16px 50px #3a231a32;
  padding: 20px;
  transition: 0.25s;
}

.step {
  margin-bottom: 8px;
}

.step-head {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 10px;
}

.step-head h3 {
  margin: 0;
  font-size: 16px;
  font-weight: 600;
  color: rgba(240, 246, 252, 0.94);
}

.grid {
  display: grid;
  gap: 12px;
}

.grid4 {
  grid-template-columns: 1.5fr 1fr 1fr 0.8fr;
}

.grid-date {
  grid-template-columns: 1fr 0.6fr;
  margin-top: 12px;
}

.grid2 {
  grid-template-columns: 1fr 1fr;
}

.field-label {
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: rgba(228, 236, 245, 0.72);
}

.field-input.ant-input,
.field-input.ant-input-lg,
.field-input.ant-input-number,
.field-input.ant-input-number-lg,
.field-input.ant-picker,
.field-select :deep(.ant-select-selector),
.field-textarea :deep(textarea),
.field-textarea :deep(.ant-input),
.field-textarea.ant-input,
.special-textarea.ant-input {
  border: 1.2px solid rgba(236, 243, 250, 0.2) !important;
  border-radius: 12px !important;
  background: rgba(14, 27, 38, 0.66) !important;
  background-color: rgba(14, 27, 38, 0.66) !important;
  background-image: none !important;
  color: #ecf3fa !important;
}

/* 浏览器自动填充（Autofill）背景色修复 */
:deep(.field-input.ant-input:-webkit-autofill),
:deep(.field-input.ant-input:-webkit-autofill:hover),
:deep(.field-input.ant-input:-webkit-autofill:focus),
:deep(.field-input.ant-input:-webkit-autofill:active),
:deep(.field-input .ant-picker-input > input:-webkit-autofill),
:deep(.field-textarea textarea:-webkit-autofill),
:deep(.special-textarea:-webkit-autofill) {
  -webkit-box-shadow: 0 0 0 1000px #0e1b26 inset !important;
  -webkit-text-fill-color: #ecf3fa !important;
  transition: background-color 5000s ease-in-out 0s !important;
}

.field-input.ant-input-number :deep(.ant-input-number-input),
.field-input.ant-input-number :deep(.ant-input-number-handler-wrap) {
  color: #ecf3fa !important;
}

.field-input.ant-input::placeholder,
:deep(.field-input .ant-picker-input > input::placeholder),
.field-textarea :deep(textarea::placeholder),
.field-textarea.ant-input::placeholder {
  color: rgba(228, 236, 245, 0.4) !important;
}

.field-input.ant-input:hover,
.field-input.ant-picker:hover,
.field-select:hover :deep(.ant-select-selector),
.field-textarea :deep(textarea:hover),
.field-textarea.ant-input:hover {
  border-color: rgba(236, 243, 250, 0.42) !important;
}

.field-input.ant-input:focus,
.field-input.ant-picker-focused,
.field-textarea :deep(textarea:focus),
.field-textarea.ant-input:focus {
  border-color: rgba(215, 110, 66, 0.88) !important;
  box-shadow: 0 0 0 3px rgba(215, 110, 66, 0.2) !important;
  background: rgba(14, 27, 38, 0.66) !important;
  outline: none !important;
}

:deep(.field-input .ant-picker-input > input),
.field-select :deep(.ant-select-selection-item),
:deep(.field-input .ant-picker-suffix),
:deep(.field-input .ant-picker-clear),
.field-select :deep(.ant-select-arrow) {
  color: #ecf3fa !important;
}

.interest-grid {
  width: 100%;
}

.interest-group {
  display: grid !important;
  grid-template-columns: repeat(6, 1fr);
  gap: 8px;
  width: 100%;
}

.interest-group :deep(.ant-checkbox-wrapper) {
  display: none !important;
}

.interest-pill {
  min-height: 38px;
  border-radius: 10px;
  border: 1.2px solid rgba(236, 243, 250, 0.16);
  background: rgba(15, 28, 38, 0.6);
  color: rgba(232, 239, 247, 0.84);
  font-size: 12px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  user-select: none;
  transition: all 0.55s cubic-bezier(0.25, 0.8, 0.25, 1);
}

.interest-pill:hover {
  background: rgba(236, 243, 250, 0.08);
  border-color: rgba(236, 243, 250, 0.3);
  /* transform: translateY(-2px); */
  box-shadow: 0 4px 12px rgba(4, 11, 18, 0.3);
}

.interest-pill:active {
  transform: translateY(1px) scale(0.96);
  box-shadow: 0 2px 4px rgba(4, 11, 18, 0.2);
}

.interest-pill.active {
  border-color: rgba(215, 110, 66, 0.8);
  background: rgba(215, 110, 66, 0.2);
}

.interest-pill.active:hover {
  background: rgba(215, 110, 66, 0.28);
  border-color: rgba(215, 110, 66, 1);
}

.submit-btn {
  width: 100%;
  min-height: 48px;
  border-radius: 12px;
  /* border: 1px solid rgba(236, 243, 250, 0.28);
  background: linear-gradient(135deg, #d76e42, #a14625);
  color: #fff; */
  font-size: 13px;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  cursor: pointer;
}

.submit-btn.loading {
  background: rgba(14, 27, 38, 0.66);
  cursor: wait;
}

.loading-row {
  display: inline-flex;
  align-items: center;
  gap: 8px;
}

.spinner {
  width: 15px;
  height: 15px;
  border-radius: 50%;
  border: 2px solid rgba(236, 243, 250, 0.24);
  border-top-color: #fff;
  animation: spin 0.8s linear infinite;
}

.spinner-small {
  width: 22px;
  height: 22px;
  border-radius: 50%;
  border: 2.5px solid rgba(215, 110, 66, 0.24);
  border-top-color: #d76e42;
  animation: spin 0.8s linear infinite;
}

/* 节点动画相关样式 */
.stepper-wrapper {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  height: 100%;
  min-height: 480px;
  animation: fadeIn 0.4s ease;
  padding: 30px 20px;
  box-sizing: border-box;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

.stepper-header {
  text-align: center;
  margin-bottom: 50px;
}

.stepper-title {
  font-size: 28px;
  font-weight: 700;
  color: #fff;
  margin-bottom: 8px;
  letter-spacing: 0.05em;
}

.stepper-subtitle {
  font-size: 15px;
  color: rgba(236, 243, 250, 0.54);
}

.stepper-container {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  width: 100%;
  max-width: 680px;
  margin: 0 auto 50px auto;
}

.step-node {
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 100px;
  z-index: 2;
}

.node-icon {
  width: 52px;
  height: 52px;
  border-radius: 50%;
  background: rgba(14, 27, 38, 0.8);
  border: 1.5px solid rgba(236, 243, 250, 0.16);
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 12px;
  color: rgba(236, 243, 250, 0.4);
  transition: all 0.35s ease;
}

.step-node.active .node-icon {
  border-color: #d76e42;
  background: rgba(215, 110, 66, 0.14);
  color: #d76e42;
  box-shadow: 0 0 16px rgba(215, 110, 66, 0.25);
}

.step-node.completed .node-icon {
  background: #d76e42;
  border-color: #d76e42;
  color: #fff;
  box-shadow: 0 0 12px rgba(215, 110, 66, 0.3);
}

.node-text {
  font-size: 12px;
  font-weight: 600;
  color: rgba(236, 243, 250, 0.4);
  text-align: center;
  transition: color 0.35s ease;
  line-height: 1.3;
}

.step-node.active .node-text {
  color: #d76e42;
}

.step-node.completed .node-text {
  color: rgba(236, 243, 250, 0.85);
}

.step-divider {
  flex: 1;
  height: 3px;
  background: rgba(236, 243, 250, 0.08);
  margin-top: 25px; /* (52px / 2) - 1.5px */
  border-radius: 2px;
  position: relative;
  overflow: hidden;
}

.step-divider::after {
  content: '';
  position: absolute;
  top: 0; left: 0; bottom: 0; width: 0%;
  background: #d76e42;
  transition: width 0.45s ease;
}

.step-divider.completed::after {
  width: 100%;
}

.stepper-footer {
  text-align: center;
  margin-top: 10px;
}

.stepper-footer h3 {
  font-size: 20px;
  font-weight: 600;
  color: #d76e42;
  margin-bottom: 8px;
}

.stepper-footer p {
  font-size: 14px;
  color: rgba(236, 243, 250, 0.54);
}

:deep(.ant-form-item-label > label) {
  color: transparent !important;
}

:deep(.ant-form-item-explain-error) {
  color: #ff9478 !important;
}

/* @keyframes cloudLoop {
  from {
    transform: translate3d(0, 0, 0);
  }
  to {
    transform: translate3d(-50%, 0, 0);
  }
} */

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

@media (max-width: 1080px) {
  .grid4 {
    grid-template-columns: 1fr 1fr;
  }

  .interest-group {
    grid-template-columns: repeat(3, 1fr);
  }
}

@media (max-width: 991px) {
  .form-section {
    padding: 20px 14px 38px;
  }

  .form-panel {
    padding: 22px 18px;
  }

  .grid4,
  .grid2,
  .grid-date {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 520px) {
  .interest-group {
    grid-template-columns: repeat(2, 1fr);
  }
}
</style>
