<script setup lang="ts">
definePageMeta({ middleware: 'auth' })
useHead({ title: '月曆 · 運動筆記本' })

const { logsOn } = useLogs()
const { resolveSport, resolveCategory } = useCatalog()

/** 每格最多顯示幾個運動標籤 */
const MAX_VISIBLE = 2

const today = new Date()
const todayKey = formatDateKey(today)
const viewYear = ref(today.getFullYear())
const viewMonth = ref(today.getMonth())

const modalOpen = ref(false)
const activeDateKey = ref<string | null>(null)

function shiftMonth(delta: number) {
  const next = new Date(viewYear.value, viewMonth.value + delta, 1)
  viewYear.value = next.getFullYear()
  viewMonth.value = next.getMonth()
}

function goToday() {
  viewYear.value = today.getFullYear()
  viewMonth.value = today.getMonth()
}

const cells = computed(() => buildMonthGrid(viewYear.value, viewMonth.value).map((cell) => {
  const logs = logsOn(cell.key)
  const only = logs.length === 1 ? logs[0]! : null
  return {
    ...cell,
    tags: logs.slice(0, MAX_VISIBLE).map(log => ({ id: log.id, sport: resolveSport(log.sportId) })),
    hiddenCount: Math.max(logs.length - MAX_VISIBLE, 0),
    // 只有一筆時才顯示類型與筆記，避免格子太擠
    only: only ? { category: resolveCategory(only.categoryId), note: only.note } : null,
    disabled: !cell.inCurrentMonth
  }
}))

function openDay(key: string) {
  activeDateKey.value = key
  modalOpen.value = true
}

function dayNumberClass(cell: { date: Date; key: string }) {
  if (cell.key === todayKey) return 'bg-emerald-600 font-semibold text-white'
  const isWeekend = cell.date.getDay() % 6 === 0
  return isWeekend ? 'text-slate-400' : 'text-slate-900'
}
</script>

<template>
  <div class="mx-auto max-w-6xl px-4 py-10 sm:px-6">
    <p class="text-xs font-bold tracking-widest text-emerald-600">MY NOTEBOOK · 運動筆記本</p>
    <h1 class="mt-2 text-2xl font-bold text-slate-900 sm:text-3xl">今天動了嗎？</h1>
    <p class="mt-2 text-slate-500">點選任一天，記錄你的運動與心得。</p>

    <div class="mt-8 overflow-hidden rounded-2xl border border-slate-200 bg-white shadow-sm">
      <div class="flex items-center justify-between px-4 pb-2 pt-4 sm:px-6">
        <span class="text-2xl font-bold tracking-tight text-slate-900 sm:text-3xl">{{ `${viewYear} 年 ${viewMonth + 1} 月` }}</span>
        <div class="flex items-center gap-1 text-emerald-600">
          <button type="button" aria-label="上個月" class="rounded-full p-2 hover:bg-slate-100" @click="shiftMonth(-1)">
            <svg class="h-5 w-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true"><path d="M15 6l-6 6 6 6" /></svg>
          </button>
          <button type="button" class="rounded-full px-2 py-1.5 text-base hover:bg-slate-100" @click="goToday">
            今天
          </button>
          <button type="button" aria-label="下個月" class="rounded-full p-2 hover:bg-slate-100" @click="shiftMonth(1)">
            <svg class="h-5 w-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true"><path d="M9 6l6 6-6 6" /></svg>
          </button>
        </div>
      </div>

      <div class="grid grid-cols-7 text-center text-[11px] font-semibold sm:text-xs">
        <div
          v-for="(weekday, index) in WEEKDAYS"
          :key="weekday"
          class="py-1.5"
          :class="index >= 5 ? 'text-slate-400' : 'text-slate-900'"
        >
          {{ weekday }}
        </div>
      </div>

      <div class="grid grid-cols-7">
        <!-- 仿 iOS：只有週與週之間的橫線，非當月的格子留白（連橫線都不畫） -->
        <div
          v-for="cell in cells"
          :key="cell.key"
          :aria-disabled="cell.disabled"
          class="min-h-[92px] overflow-hidden px-0.5 pb-1.5 pt-1 sm:min-h-[130px] sm:px-1"
          :class="cell.disabled ? '' : 'cursor-pointer border-t border-slate-200 hover:bg-slate-50'"
          @click="!cell.disabled && openDay(cell.key)"
        >
          <span
            v-if="cell.inCurrentMonth"
            class="mx-auto flex h-8 w-8 items-center justify-center rounded-full text-lg sm:h-9 sm:w-9 sm:text-xl"
            :class="dayNumberClass(cell)"
          >
            {{ cell.day }}
          </span>
          <template v-if="cell.inCurrentMonth && cell.tags.length">
            <div
              v-for="tag in cell.tags"
              :key="tag.id"
              class="mt-0.5 truncate rounded px-1 py-px text-[11px] font-medium sm:text-xs"
              :style="{ backgroundColor: tag.sport.color, color: readableTextColor(tag.sport.color) }"
            >
              {{ tag.sport.name }}
            </div>
            <div v-if="cell.hiddenCount" class="mt-0.5 px-1 text-[11px] font-medium text-slate-400 sm:text-xs">{{ `+${cell.hiddenCount}` }}</div>
            <template v-if="cell.only">
              <div class="mt-0.5 truncate px-1 text-[11px] text-slate-500">{{ cell.only.category.name }}</div>
              <div v-if="cell.only.note" class="mt-0.5 hidden truncate px-1 text-[11px] text-slate-400 sm:block">{{ cell.only.note }}</div>
            </template>
          </template>
        </div>
      </div>
    </div>

    <LogModal v-model="modalOpen" :date-key="activeDateKey" />
  </div>
</template>
