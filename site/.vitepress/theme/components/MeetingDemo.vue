<script setup lang="ts">
// 首頁 hero 右側的示意動畫：錄音檔 → 本機轉寫成逐字稿 → AI 校正錯字 → 整理成會議記錄 → 音檔不上傳。
// 內容全部虛構（「週會」、講者 A／B）。只用 Vue、CSS 與內嵌 SVG，不載入外部資源。
// - 版面不跳動：所有逐字稿、會議記錄與狀態列一開始就畫好，只切換透明度；面板疊在同一格，高度從 SSR 起就固定
// - SSR、還沒開始播放、系統設定減少動態（prefers-reduced-motion）時，顯示完成畫面
// - 捲出畫面或切到別的分頁時暫停；可以自己按「暫停動畫」
// - 根元素的 data-no-zoom：動畫不加放大檢視鈕
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'

type Stage = 0 | 1 | 2 | 3 | 4

// 各階段開始的時間（毫秒）
const AT_TRANSCRIBE = 1500
const AT_CORRECT = 8200
const AT_MINUTES = 12600
const AT_DONE = 18000
const LOOP_MS = 23500
// 轉寫進度條：從開始轉寫到最後一行出現
const TRANSCRIBE_END = 7200
// 靜止畫面＝完成畫面；開始播放時先停在這裡，播完這一格再從頭
const STILL_MS = AT_DONE

const STEPS = ['錄音檔', '逐字稿', 'AI 校正', '會議記錄']

interface Line {
  time: string
  who: string
  before: string
  wrong?: string
  right?: string
  after?: string
  at: number
  fixAt?: number
}

const LINES: Line[] = [
  { time: '00:00:05', who: 'A', before: '上週的首頁改版做完了嗎？', at: 2500 },
  { time: '00:00:21', who: 'B', before: '改版好了，下週一', wrong: '上限', right: '上線', after: '。', at: 3800, fixAt: 9300 },
  { time: '00:00:48', who: 'A', before: '那測試排這週五，我通知大家。', at: 5100 },
  { time: '00:01:02', who: 'B', before: '好，我先整理問題', wrong: '輕單', right: '清單', after: '。', at: 6400, fixAt: 10700 }
]

const MINUTES = [
  { kind: '摘要', text: '首頁改版完成，下週一上線', time: '00:00:21', at: 13100 },
  { kind: '決議', text: '測試排在本週五', time: '00:00:48', at: 14200 },
  { kind: '待辦', text: 'B：整理問題清單', time: '00:01:02', at: 15300 },
  { kind: '待辦', text: 'A：通知大家測試時間', time: '00:00:48', at: 16400 }
]

const STATUS = [
  '錄音檔就在你的電腦上',
  '本機轉寫：語音辨識在你的電腦上完成',
  'AI 校正（選用）：送文字，不送音檔',
  '會議記錄：摘要、決議、待辦都附時間碼'
]

// 波形：固定的高度（0～1），每次建置都一樣
const BARS = Array.from({ length: 40 }, (_, i) => {
  const v = Math.abs(Math.sin(i * 1.7) * 0.6 + Math.sin(i * 0.43) * 0.4)
  return 0.18 + v * 0.82
})
const BAR_W = 3
const BAR_GAP = 3
const WAVE_W = BARS.length * (BAR_W + BAR_GAP) - BAR_GAP
const WAVE_H = 28

const elapsed = ref(STILL_MS)
const playing = ref(false)
const userPaused = ref(false)
const reducedMotion = ref(false)
const root = ref<HTMLElement | null>(null)

let frame = 0
let lastTick = 0
let inView = false
let observer: IntersectionObserver | null = null
let motionQuery: MediaQueryList | null = null

const t = computed(() => elapsed.value % LOOP_MS)

const stage = computed<Stage>(() => {
  if (t.value >= AT_DONE) return 4
  if (t.value >= AT_MINUTES) return 3
  if (t.value >= AT_CORRECT) return 2
  if (t.value >= AT_TRANSCRIBE) return 1
  return 0
})

const progress = computed(() => {
  if (t.value <= AT_TRANSCRIBE) return 0
  return Math.min(1, (t.value - AT_TRANSCRIBE) / (TRANSCRIBE_END - AT_TRANSCRIBE))
})

const steps = computed(() =>
  STEPS.map((label, i) => ({ label, state: stage.value > i ? 'done' : stage.value === i ? 'current' : 'todo' }))
)

const lines = computed(() =>
  LINES.map((l) => ({ ...l, shown: t.value >= l.at, fixed: l.fixAt !== undefined && t.value >= l.fixAt }))
)
const fixedCount = computed(() => lines.value.filter((l) => l.fixed).length)
const minutes = computed(() => MINUTES.map((m) => ({ ...m, shown: t.value >= m.at })))

const bars = computed(() =>
  BARS.map((v, i) => {
    const h = Math.max(2, v * WAVE_H)
    return {
      x: i * (BAR_W + BAR_GAP),
      y: (WAVE_H - h) / 2,
      h,
      done: (i + 1) / BARS.length <= progress.value + 0.0001
    }
  })
)

const clock = computed(() => {
  // 轉寫進度換算成錄音裡的位置（42:18 的錄音）
  const total = 42 * 60 + 18
  const s = Math.round(progress.value * total)
  return `${String(Math.floor(s / 60)).padStart(2, '0')}:${String(s % 60).padStart(2, '0')}`
})

function tick(now: number) {
  if (!playing.value) return
  if (lastTick) elapsed.value += Math.min(now - lastTick, 100)
  lastTick = now
  frame = requestAnimationFrame(tick)
}

function updatePlayback() {
  const shouldPlay = inView && !userPaused.value && !reducedMotion.value && document.visibilityState === 'visible'
  if (shouldPlay === playing.value) return
  playing.value = shouldPlay
  if (shouldPlay) {
    lastTick = 0
    frame = requestAnimationFrame(tick)
  } else {
    cancelAnimationFrame(frame)
  }
}

function togglePause() {
  userPaused.value = !userPaused.value
  updatePlayback()
}

function onMotionChange() {
  reducedMotion.value = !!motionQuery?.matches
  if (reducedMotion.value) elapsed.value = STILL_MS
  updatePlayback()
}

onMounted(() => {
  motionQuery = window.matchMedia('(prefers-reduced-motion: reduce)')
  reducedMotion.value = motionQuery.matches
  motionQuery.addEventListener('change', onMotionChange)
  document.addEventListener('visibilitychange', updatePlayback)
  observer = new IntersectionObserver(
    (entries) => {
      inView = entries.some((e) => e.isIntersecting)
      updatePlayback()
    },
    { threshold: 0.15 }
  )
  if (root.value) observer.observe(root.value)
})

onBeforeUnmount(() => {
  cancelAnimationFrame(frame)
  observer?.disconnect()
  motionQuery?.removeEventListener('change', onMotionChange)
  document.removeEventListener('visibilitychange', updatePlayback)
})
</script>

<template>
  <figure ref="root" class="mm-demo" :class="`is-stage-${stage}`" aria-labelledby="mm-demo-desc" data-no-zoom>
    <figcaption id="mm-demo-desc" class="mm-demo-sr">
      示意動畫：一段虛構的週會錄音「週會錄音.m4a」，先在你的電腦上轉成逐字稿，每一行附時間碼；
      接著 AI 校正錯字，把「上限」改成「上線」、「輕單」改成「清單」，並標出改了哪裡；
      最後整理成會議記錄，摘要、決議與兩項待辦各附時間碼。最後一格說明音檔不上傳，從頭到尾留在你的電腦上。
    </figcaption>

    <div class="mm-demo-card" aria-hidden="true">
      <div class="mm-demo-head">
        <svg class="mm-demo-icon" viewBox="0 0 16 16"><path d="M8 1.5a2.5 2.5 0 0 0-2.5 2.5v4a2.5 2.5 0 0 0 5 0V4A2.5 2.5 0 0 0 8 1.5Zm-4.5 6a.75.75 0 0 1 .75.75 3.75 3.75 0 0 0 7.5 0 .75.75 0 0 1 1.5 0 5.25 5.25 0 0 1-4.5 5.2V14.5a.75.75 0 0 1-1.5 0v-1.05a5.25 5.25 0 0 1-4.5-5.2.75.75 0 0 1 .75-.75Z" /></svg>
        <span class="mm-demo-file">週會錄音.m4a</span>
        <span class="mm-demo-len">42:18</span>
        <span class="mm-demo-local">
          <svg class="mm-demo-icon" viewBox="0 0 16 16"><path d="M5 6.5V5a3 3 0 0 1 6 0v1.5h.5A1.5 1.5 0 0 1 13 8v5a1.5 1.5 0 0 1-1.5 1.5h-7A1.5 1.5 0 0 1 3 13V8a1.5 1.5 0 0 1 1.5-1.5H5Zm1.5 0h3V5a1.5 1.5 0 0 0-3 0v1.5Z" /></svg>
          本機
        </span>
      </div>

      <div class="mm-demo-wave">
        <svg :viewBox="`0 0 ${WAVE_W} ${WAVE_H}`" preserveAspectRatio="none">
          <rect
            v-for="(b, i) in bars"
            :key="i"
            :x="b.x"
            :y="b.y"
            :width="BAR_W"
            :height="b.h"
            rx="1.5"
            :class="{ 'is-done': b.done }"
          />
        </svg>
        <span class="mm-demo-clock">{{ clock }}</span>
      </div>

      <ol class="mm-demo-steps">
        <li v-for="(s, i) in steps" :key="s.label" :class="`is-${s.state}`">
          <span class="mm-demo-step-no">
            <svg v-if="s.state === 'done'" viewBox="0 0 16 16"><path d="M6.4 11.2 3.2 8l1.1-1.1 2.1 2.1 5.3-5.3 1.1 1.1z" /></svg>
            <template v-else>{{ i + 1 }}</template>
          </span>
          <span class="mm-demo-step-label">{{ s.label }}</span>
        </li>
      </ol>

      <div class="mm-demo-stack mm-demo-panel-title">
        <span :class="{ 'is-on': stage <= 1 }">逐字稿</span>
        <span :class="{ 'is-on': stage === 2 }">校正版逐字稿<em>已校正 {{ fixedCount }} 處</em></span>
        <span :class="{ 'is-on': stage >= 3 }">會議記錄</span>
      </div>

      <div class="mm-demo-stack mm-demo-panel">
        <ul class="mm-demo-lines" :class="{ 'is-on': stage <= 2 }">
          <li v-for="l in lines" :key="l.time" :class="{ 'is-shown': l.shown }">
            <span class="mm-demo-time">{{ l.time }}</span>
            <span class="mm-demo-who">{{ l.who }}</span>
            <span class="mm-demo-text">{{ l.before }}<template v-if="l.wrong"><span class="mm-demo-fix" :class="{ 'is-fixed': l.fixed }"><del>{{ l.wrong }}</del><ins>{{ l.right }}</ins></span></template>{{ l.after }}</span>
          </li>
        </ul>
        <ul class="mm-demo-minutes" :class="{ 'is-on': stage >= 3 }">
          <li v-for="m in minutes" :key="m.text" :class="[`is-${m.kind === '待辦' ? 'todo' : m.kind === '決議' ? 'decision' : 'summary'}`, { 'is-shown': m.shown }]">
            <span class="mm-demo-kind">{{ m.kind }}</span>
            <span class="mm-demo-text">{{ m.text }}</span>
            <span class="mm-demo-time">{{ m.time }}</span>
          </li>
        </ul>
      </div>

      <div class="mm-demo-stack mm-demo-status">
        <span v-for="(s, i) in STATUS" :key="s" :class="{ 'is-on': stage === i }">{{ s }}</span>
        <span class="mm-demo-final" :class="{ 'is-on': stage === 4 }">
          <svg class="mm-demo-icon" viewBox="0 0 16 16"><path d="M5 6.5V5a3 3 0 0 1 6 0v1.5h.5A1.5 1.5 0 0 1 13 8v5a1.5 1.5 0 0 1-1.5 1.5h-7A1.5 1.5 0 0 1 3 13V8a1.5 1.5 0 0 1 1.5-1.5H5Zm1.5 0h3V5a1.5 1.5 0 0 0-3 0v1.5Z" /></svg>
          <strong>音檔不上傳</strong><span>從頭到尾留在你的電腦</span>
        </span>
      </div>
    </div>

    <div class="mm-demo-controls">
      <button v-if="!reducedMotion" type="button" class="mm-demo-pause" :aria-pressed="userPaused" @click="togglePause">
        {{ userPaused ? '繼續播放' : '暫停動畫' }}
      </button>
      <span v-else class="mm-demo-still-note">已依你的系統設定停止動畫</span>
    </div>
  </figure>
</template>
