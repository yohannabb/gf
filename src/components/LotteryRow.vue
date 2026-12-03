<script setup>
import { computed, onMounted, onUnmounted, ref } from 'vue'
import Icon from './Icon.vue'
import { asset } from '@/services/api'
import { t } from '@/i18n'
import { fmt, two } from '@/services/format'

// A lottery in the "Ongoing raffles" list (big card, like the featured one)
const props = defineProps({ lottery: { type: Object, required: true } })
const l = computed(() => props.lottery)

const now = ref(Date.now())
let timer
onMounted(() => (timer = setInterval(() => (now.value = Date.now()), 1000)))
onUnmounted(() => clearInterval(timer))

const left = computed(() => {
  const s = Math.max(0, Math.floor((new Date(l.value.endsAt) - now.value) / 1000))
  const d = Math.floor(s / 86400)
  const clock = `${two(Math.floor((s % 86400) / 3600))}:${two(Math.floor((s % 3600) / 60))}:${two(s % 60)}`
  return d ? `${d}d ${clock}` : clock
})
const isNew = computed(() => Date.now() - new Date(l.value.createdAt) < 7 * 86400 * 1000)
const over = computed(() => l.value.remaining === 0)
</script>

<template>
  <router-link :to="`/lottery/${l.id}`" class="card block no-underline" style="color: inherit">
    <div class="relative" style="height: 210px">
      <img :src="asset(l.imageUrl)" :alt="l.carName" class="w-full h-full object-cover" loading="lazy" />
      <div class="absolute inset-x-0 bottom-0 h-24"
           style="background: linear-gradient(to bottom, transparent, var(--card))"></div>

      <span v-if="l.featured" class="absolute top-4 left-4 px-3.5 py-1.5 rounded-full font-bold text-[14px]"
            style="background: rgba(10,16,14,.62); border: 1px solid rgba(255,255,255,.14); color: #fff; backdrop-filter: blur(6px)">
        🔥 {{ t('featured') }}
      </span>
      <span v-else-if="isNew" class="absolute top-4 left-4 px-3 py-1 rounded-lg font-bold text-[12px] tracking-wider"
            style="background: rgba(34,197,94,.22); border: 1px solid rgba(34,197,94,.55); color: #4ade80; backdrop-filter: blur(6px)">
        NEW
      </span>

      <span class="absolute top-4 right-4 px-3 py-1.5 rounded-xl font-bold text-[14px] flex items-center gap-1.5"
            style="background: rgba(10,16,14,.7); border: 1px solid var(--gold-line); color: var(--gold); backdrop-filter: blur(6px); font-variant-numeric: tabular-nums">
        <span aria-hidden="true">⏱</span>{{ left }}
      </span>
    </div>

    <div class="px-5 pb-5">
      <h3 class="font-display font-bold m-0 leading-tight" style="font-size: 24px">{{ l.carName }}</h3>
      <div class="text-[15px] mt-0.5" style="color: #7fb4d6">{{ l.carColor }}</div>

      <div class="flex justify-between items-baseline mt-4 text-[16px]">
        <span><b>{{ fmt(l.sold) }}</b> <span class="muted">{{ t('sold') }}</span></span>
        <b style="color: var(--green)">{{ t('filled', { n: l.percent }) }}</b>
      </div>
      <div class="bar mt-2"><i :style="{ width: l.percent + '%' }"></i></div>
      <div class="muted text-[13px] mt-2">{{ t('remaining', { n: fmt(l.remaining) }) }}</div>

      <div class="flex flex-wrap items-center gap-x-4 gap-y-3 mt-4">
        <div class="flex items-center gap-2.5">
          <span class="grid place-items-center w-10 h-10 rounded-xl flex-none gold" style="background: var(--well)">
            <Icon name="ticket" :size="20" />
          </span>
          <div class="leading-tight">
            <div class="muted text-[12px]">{{ t('ticketLabel') }}</div>
            <b class="text-[16px]">{{ fmt(l.ticketPrice) }} {{ t('birr') }}</b>
          </div>
        </div>
        <div class="flex items-center gap-2.5">
          <span class="grid place-items-center w-10 h-10 rounded-xl flex-none" style="background: var(--well); color: var(--green)">
            <Icon name="users" :size="20" />
          </span>
          <div class="leading-tight">
            <div class="muted text-[12px]">{{ t('participants') }}</div>
            <b class="text-[16px]">{{ fmt(l.sold) }}</b>
          </div>
        </div>
        <span class="btn flex-1 font-display text-[18px] justify-center"
              :class="over ? 'btn-grey' : 'btn-gold'" style="min-width: 150px; padding-top: 14px; padding-bottom: 14px">
          {{ over ? t('soldOut') : t('buyTicket') }} <Icon v-if="!over" name="right" :size="18" />
        </span>
      </div>
    </div>
  </router-link>
</template>
