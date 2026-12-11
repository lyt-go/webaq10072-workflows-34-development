<script setup lang="ts">
import { computed, ref } from 'vue'
import { canReceive, deskQuotaState, internalReceipt, pendingQueue, receivingDesks, receiveHandover, resolveHandover, type Desk, type Handover } from '@/handover/ledger'
import { useLedger } from '@/handover/useLedger'

const { ledger, notice, error, run } = useLedger()
const desk = ref<Desk>('早班')
const selected = ref('')
const explanation = ref('')

const rank = (item: Handover) => (item.state === '待领取' || item.state === '已领取' ? 0 : 1)
const order = (a: Handover, b: Handover) => rank(a) - rank(b) || Date.parse(a.createdAt) - Date.parse(b.createdAt)
const transfers = computed(() => ledger.value.handovers.filter(r => r.desk === desk.value).slice().sort(order))
const active = computed(() => transfers.value.find(r => r.id === selected.value))
const quota = computed(() => deskQuotaState(ledger.value, desk.value))
const queue = computed(() => pendingQueue(ledger.value, desk.value))
const eligibility = computed(() => (active.value?.state === '待领取' ? canReceive(ledger.value, active.value) : null))
const pendingNote = (item: Handover) => (item.state === '待领取' ? canReceive(ledger.value, item) : null)
const title = (key: string) => ledger.value.materials.find(r => r.id === key)?.title ?? '已归档材料'
// 两个已开标签里都先试纸品再试设备：按送达先后排队，先到的那件才拿到最后一个名额。
const queueNumber = computed(() => queue.value.findIndex(r => r.id === selected.value) + 1)

function pick(key: string) {
  selected.value = key
  explanation.value = ''
  error.value = ''
  notice.value = ''
}

function receive() {
  run(() => receiveHandover(selected.value), '已领取材料')
}

function resolve(next: '已办结' | '已退回') {
  if (run(() => { resolveHandover(selected.value, next, explanation.value); return true }, '办理结果已登记')) explanation.value = ''
}

async function exportReceipt() {
  const { downloadJson } = await import('@/handover/download')
  run(() => downloadJson('handover-receipt.json', internalReceipt(ledger.value, selected.value)), '内部回执已生成')
}
</script>

<template>
  <section class="page handover-page">
    <header class="page-head"><div><h2>接班办理</h2><p class="page-desc">领取已核发材料、核对实收正文，再办结或退回。每个席位最多同时持有两份在办交接。</p></div></header>
    <label>值守席 <select v-model="desk" data-testid="desk-select" @change="selected = ''; explanation = ''"><option v-for="name in receivingDesks" :key="name">{{ name }}</option></select></label>

    <p class="desk-quota" data-testid="desk-quota">
      本席在办 {{ quota.held }}/{{ quota.limit }} · 候补 {{ quota.queued }} 件 · 可用名额 {{ quota.free }}
    </p>

    <section v-if="active" class="handover-card" aria-label="本次交接">
      <h3>{{ title(active.materialId) }} · {{ active.state }}</h3>
      <p class="handover-meta" :class="{ 'meta-fixed': active.state === '待领取' }" :title="active.state === '待领取' ? eligibility?.reason : undefined">
        <span v-if="active.siteTime">现场时点 {{ active.siteTime }} · </span>
        <span v-if="active.state === '待领取'">{{ queueNumber > 0 ? `候补第 ${queueNumber} 位 · ` : '' }}领取资格：{{ eligibility?.ok ? '可领取' : eligibility?.reason }}</span>
        <span v-else>送达 {{ new Date(active.createdAt).toLocaleString() }}</span>
      </p>
      <button v-if="active.state === '待领取'" class="btn primary" data-testid="receive-material" @click="receive">领取材料</button>
      <template v-if="active.receipt">
        <h4>第 {{ active.receipt.revision }} 版实收正文</h4>
        <p class="handover-body">{{ active.receipt.body }}</p>
        <p v-if="active.receipt.source">来源 {{ active.receipt.source.title }} · {{ active.receipt.source.state }}</p>
        <p v-if="active.receipt.resolution">办理说明 {{ active.receipt.resolution }}</p>
        <button class="btn" data-testid="download-receipt" @click="exportReceipt">下载内部回执</button>
      </template>
      <div v-if="active.state === '已领取'" class="handover-form">
        <label>办理说明 <input v-model="explanation" maxlength="300" /></label>
        <div><button class="btn primary" @click="resolve('已办结')">办结交接</button><button class="btn" @click="resolve('已退回')">退回交接</button></div>
      </div>
    </section>

    <h3>本席交接</h3>
    <ul class="handover-list">
      <li v-for="item in transfers" :key="item.id">
        <button class="btn" type="button" :aria-pressed="item.id === selected" @click="pick(item.id)">{{ title(item.materialId) }} · 第 {{ item.revision }} 版</button>
        <span>{{ item.state }}</span>
        <span v-if="item.siteTime" class="handover-meta">现场时点 {{ item.siteTime }}</span>
        <span v-if="pendingNote(item)?.ok === false" class="warn-tag" :title="pendingNote(item)?.reason">{{ pendingNote(item)?.reason === '材料已失去领取资格' ? '已失去资格' : '候补中' }}</span>
      </li>
      <li v-if="!transfers.length">这个席位暂无交接</li>
    </ul>

    <p v-if="notice" role="status">{{ notice }}</p>
    <p v-if="error" role="alert" class="error-text">{{ error }}</p>
  </section>
</template>
