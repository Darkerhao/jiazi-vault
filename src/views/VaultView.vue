<script setup lang="ts">
import { computed, nextTick, onMounted, onUnmounted, ref, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { NAlert, NButton, NCheckbox, NDropdown, NEmpty, NIcon, NList, NListItem, NModal, NPagination, NSelect, NSpace, NSpin, NTag, NText, useDialog, useMessage } from 'naive-ui'
import PlaintextExport from '../components/common/PlaintextExport.vue'
import { callCommand } from '../services/ipc'
import type { ItemBatchAction, ItemInput } from '../types/contracts'
import { CheckmarkOutline, CopyOutline, EllipsisHorizontal, KeyOutline, OpenOutline, Pin, RefreshOutline, RemoveOutline, Star, TrashOutline } from '@vicons/ionicons5'
import { expiryState } from '../utils/expiry'
import AppShell from '../components/common/AppShell.vue'
import ItemFormModal from '../components/item/ItemFormModal.vue'
import { useVaultStore } from '../stores/vault'
import { useAuthStore } from '../stores/auth'
import { vaultErrorMessage } from '../utils/vault-error'
import { useClipboard } from '../composables/useClipboard'
import { useOpenUrl } from '../composables/useOpenUrl'
import { ENVIRONMENT_OPTIONS, ITEM_TYPE_LABELS, ITEM_TYPE_OPTIONS, primaryLabel } from '../utils/item-fields'
import { ITEM_TYPE_ICONS } from '../utils/item-icons'
import { projectService } from '../services/project'
import type { Environment, ItemType, VaultItem, VaultItemSummary } from '../types/vault'
import { sshCommand } from '../utils/ssh'

const route = useRoute()
const router = useRouter()
const vault = useVaultStore()
const auth = useAuthStore()
const dialog = useDialog()
const message = useMessage()

const modalShow = ref(false)
const editing = ref<VaultItem | null>(null)
const newEditorKey = ref(0)
const duplicateDraft = ref<ItemInput | null>(null)
const detailIds = ref<string[]>([])
const detailIndex = computed(() => detailIds.value.indexOf(editing.value?.id ?? ''))
const navigating = ref(false)
let returnFocus: HTMLElement | null = null
const projectId = computed(() => typeof route.query.project === 'string' ? route.query.project : undefined)
const environment = computed(() => ENVIRONMENT_OPTIONS.some((o) => o.value === route.query.environment) ? route.query.environment as Environment : undefined)
const currentProject = computed(() => vault.projects.find((p) => p.id === projectId.value))
const itemType = computed(() => ITEM_TYPE_OPTIONS.some((option) => option.value === route.query.type) ? route.query.type as ItemType : undefined)
const query = computed(() => typeof route.query.q === 'string' ? route.query.q : '')
const expiry = computed(() => ['expired', 'soon', 'invalid'].includes(String(route.query.expiry)) ? String(route.query.expiry) : null)
const now = ref(new Date())
const clock = setInterval(() => { now.value = new Date() }, 60_000)
onUnmounted(() => clearInterval(clock))
const expiryOptions = [{ label: '已过期', value: 'expired' }, { label: '7 天内到期', value: 'soon' }, { label: '日期待修正', value: 'invalid' }]
const displayedItems = computed(() => vault.search(vault.filteredItems, query.value).filter((item) => (!expiry.value || expiryState(item.expiresAt, now.value) === expiry.value) && (!projectId.value || item.projectId === projectId.value) && (!environment.value || item.environment === environment.value) && (!itemType.value || item.type === itemType.value)))
const page = ref(1)
const pageSize = 25
const pageItems = computed(() => displayedItems.value.slice((page.value - 1) * pageSize, page.value * pageSize))
const selected = ref<string[]>([])
const selecting = ref(false)
const batchBusy = ref(false), batchChange = ref<'project' | 'environment' | null>(null)
const batchValue = ref<string | null>(null)
const pageSelected = computed(() => pageItems.value.filter((item) => selected.value.includes(item.id)).length)
watch(displayedItems, (items) => {
  const ids = new Set(items.map((item) => item.id))
  selected.value = selected.value.filter((id) => ids.has(id))
})
watch([query, () => vault.filter, projectId, environment, itemType, expiry], () => { selected.value = [] })
function selectPage(checked: boolean) {
  const ids = new Set(pageItems.value.map((item) => item.id))
  selected.value = checked ? [...new Set([...selected.value, ...ids])] : selected.value.filter((id) => !ids.has(id))
}
async function batch(action: ItemBatchAction) {
  if (batchBusy.value || !selected.value.length) return false
  batchBusy.value = true
  try {
    const count = await callCommand('batch_items', { ids: [...selected.value], action })
    selected.value = []
    batchChange.value = null
    await vault.load(true)
    message.success(`已处理 ${count} 条凭证`)
    return true
  } catch (error) {
    message.error(vaultErrorMessage(error, '批量操作失败，未修改任何凭证。请刷新列表后重试。'))
    return false
  } finally { batchBusy.value = false }
}
function batchTrash() {
  dialog.warning({ title: '批量删除凭证', content: `将所选 ${selected.value.length} 条凭证移入回收站？30 天内可以恢复。`, positiveText: '移入回收站', negativeText: '取消', onPositiveClick: () => batch({ type: 'trash' }) })
}
watch([query, () => vault.filter, projectId, environment, itemType, expiry], () => { page.value = 1 })
watch(() => displayedItems.value.length, (count) => { page.value = Math.min(page.value, Math.max(1, Math.ceil(count / pageSize))) })

function setFilter(key: 'project' | 'environment' | 'type' | 'expiry', value: string | null) {
  void router.push({ name: 'vault', query: { ...route.query, [key]: value || undefined } })
}
watch(projectId, async (id) => {
  if (!id) return
  try { await projectService.visit(id) }
  catch { message.error('项目不存在或无法访问') }
}, { immediate: true })

const heading = computed(() => {
  if (currentProject.value) return currentProject.value.name
  switch (vault.filter) {
    case 'categories': return itemType.value ? ITEM_TYPE_LABELS[itemType.value] : '分类'
    case 'favorites': return '收藏夹'
    case 'recent': return '最近使用'
    case 'trash': return '回收站'
    default: return '全部条目'
  }
})

const emptyDescription = computed(() => {
  switch (vault.filter) {
    case 'favorites': return '还没有收藏的凭证'
    case 'recent': return '还没有最近使用记录'
    case 'trash': return '回收站是空的'
    default: return '还没有凭证'
  }
})

function syncFilter() {
  const value = route.query.filter
  vault.filter = value === 'categories' || value === 'favorites' || value === 'recent' || value === 'trash' ? value : 'all'
}

watch(() => route.query.filter, syncFilter, { immediate: true })
watch(
  () => route.query.new,
  (value) => {
    if (!value) return
    editing.value = null
    duplicateDraft.value = null
    newEditorKey.value++
    modalShow.value = true
    const query = { ...route.query }
    delete query.new
    void router.replace({ name: 'vault', query })
  },
  { immediate: true },
)

watch(() => route.query.item, async (id) => {
  if (typeof id !== 'string') return
  await openEdit(id)
  const query = { ...route.query }
  delete query.item
  void router.replace({ name: 'vault', query })
}, { immediate: true })
onMounted(() => vault.load())
watch(() => vault.filter, () => { void vault.load(); selecting.value = false })

async function closeEditor() {
  modalShow.value = false; editing.value = null; duplicateDraft.value = null
  await nextTick()
  if (returnFocus?.isConnected) returnFocus.focus({ preventScroll: true })
  returnFocus = null
}
async function navigateDetail(direction: -1 | 1) {
  const id = detailIds.value[detailIndex.value + direction]
  if (id) await openEdit(id)
}
function duplicate(item: ItemInput) {
  duplicateDraft.value = item
  editing.value = null
  newEditorKey.value++
  modalShow.value = true
}

function subtitle(item: VaultItemSummary) {
  return item.username || item.url || item.host || ITEM_TYPE_LABELS[item.type]
}

async function openEdit(item: VaultItemSummary | string) {
  if (navigating.value) return
  if (!modalShow.value) {
    returnFocus = document.activeElement instanceof HTMLElement ? document.activeElement : null
    detailIds.value = displayedItems.value.map(item => item.id)
  }
  navigating.value = true
  const revision = auth.sessionRevision
  try {
    const full = await vault.get(typeof item === 'string' ? item : item.id)
    if (!full) return
    editing.value = full
    modalShow.value = true
  } catch (cause) {
    if (revision === auth.sessionRevision) message.error(vaultErrorMessage(cause, '读取凭证失败，请重试。'))
  } finally { navigating.value = false }
}

async function toggle(item: VaultItemSummary) {
  try { await vault.toggleFavorite(item.id) }
  catch (cause) { message.error(vaultErrorMessage(cause, '操作失败，请重试。')) }
}

async function togglePin(item: VaultItemSummary) {
  try { await vault.togglePin(item.id) }
  catch (cause) { message.error(vaultErrorMessage(cause, '操作失败，请重试。')) }
}

const { copy, copyItem } = useClipboard()
const { open: openUrl, opening: openingUrl } = useOpenUrl()
const copyingId = ref<string | null>(null)
const copiedId = ref<string | null>(null)
let copiedTimer: ReturnType<typeof setTimeout> | undefined
onUnmounted(() => clearTimeout(copiedTimer))
async function copyRow(item: VaultItemSummary, minimize = false) {
  if (copyingId.value) return
  copyingId.value = item.id
  try {
    if (await copyItem(item.id)) {
      copiedId.value = item.id
      clearTimeout(copiedTimer)
      copiedTimer = setTimeout(() => { copiedId.value = null }, 1800)
      if (minimize) {
        try { await callCommand('minimize_window') }
        catch { message.error('已复制，但窗口最小化失败，请手动最小化。') }
      }
    }
  }
  finally { copyingId.value = null }
}
async function openRowUrl(item: VaultItemSummary) {
  const revision = auth.sessionRevision
  try {
    const url = item.url || (await vault.get(item.id, false))?.fields?.endpoint
    if (revision === auth.sessionRevision && url) await openUrl(url, item.id)
  } catch (cause) { message.error(vaultErrorMessage(cause, '读取链接失败，请重试。')) }
}

function moreOptions(item: VaultItemSummary) {
  return [
    { key: 'pin', label: item.pinned ? '取消置顶' : '置顶凭证' },
    { key: 'favorite', label: item.favorite ? '取消收藏' : '收藏凭证' },
    ...(['server', 'ssh'].includes(item.type) && item.host ? [{ key: 'ssh', label: '复制 SSH 连接命令' }] : []),
    ...(item.type === 'database' ? [{ key: 'connection', label: '复制连接串' }] : []),
    { key: 'delete', label: '删除凭证' },
  ]
}
async function moreAction(key: string, item: VaultItemSummary) {
  if (key === 'pin') void togglePin(item)
  else if (key === 'favorite') void toggle(item)
  else if (key === 'delete') remove(item)
  else if (key === 'ssh') {
    const command = sshCommand(item, navigator.platform.startsWith('Win'))
    if (command) await copy(command, item.id, 'SSH 连接命令')
    else message.info('请检查主机和用户名后再复制连接命令。')
  } else if (key === 'connection') {
    try {
      const full = await vault.get(item.id, false)
      if (!full) return
      if (full.fields?.connectionString) await copy(full.fields.connectionString, item.id, '连接串')
      else message.info('此凭证尚未填写连接串。')
    } catch (cause) { message.error(vaultErrorMessage(cause, '读取连接串失败，请重试。')) }
  }
}
function toggleSelection() {
  selecting.value = !selecting.value
  selected.value = []
}

function remove(item: VaultItemSummary) {
  dialog.warning({
    title: '删除凭证',
    content: `确定删除「${item.title}」吗？删除后会移入回收站。`,
    positiveText: '删除',
    negativeText: '取消',
    onPositiveClick: async () => {
      try { await vault.removeItem(item.id) }
      catch (cause) { message.error(vaultErrorMessage(cause, '删除失败，请重试。')); return false }
    },
  })
}

function removePermanently(item: VaultItemSummary) {
  dialog.error({
    title: '彻底删除',
    content: `确定永久删除「${item.title}」吗？此操作无法撤销。`,
    positiveText: '删除',
    negativeText: '取消',
    onPositiveClick: async () => {
      try { await vault.removeItem(item.id, true) }
      catch (cause) { message.error(vaultErrorMessage(cause, '删除失败，请重试。')); return false }
    },
  })
}

async function restore(item: VaultItemSummary) {
  try { await vault.restoreItem(item.id) }
  catch (cause) { message.error(vaultErrorMessage(cause, '恢复失败，请重试。')) }
}
</script>

<template>
  <AppShell>
    <section class="page-heading vault-heading">
      <div class="heading-title"><h1>{{ heading }}</h1><n-text depth="3">{{ displayedItems.length }} 条凭证</n-text></div>
      <n-space><n-button quaternary circle size="small" aria-label="刷新凭证列表" :loading="vault.loading" @click="vault.load(true)"><template #icon><n-icon><refresh-outline /></n-icon></template></n-button><n-button v-if="displayedItems.length" size="small" :disabled="batchBusy" @click="toggleSelection">{{ selecting ? '退出多选' : '多选' }}</n-button></n-space>
    </section>
    <n-alert v-if="vault.filter === 'trash'" type="info" class="retention-notice">凭证移入回收站满 30 天后自动永久删除，无法恢复。</n-alert>

    <div class="filters">
      <n-select :value="itemType ?? null" :options="ITEM_TYPE_OPTIONS" clearable placeholder="全部类型" aria-label="凭证类型筛选" @update:value="(value) => setFilter('type', value)" />
      <n-select :value="projectId ?? null" :options="vault.projects.map((p) => ({ label: p.name, value: p.id }))" clearable filterable placeholder="全部项目" @update:value="(value) => setFilter('project', value)" />
      <n-select :value="environment ?? null" :options="ENVIRONMENT_OPTIONS" clearable placeholder="全部环境" @update:value="(value) => setFilter('environment', value)" />
      <n-select :value="expiry" :options="expiryOptions" clearable placeholder="全部有效期" aria-label="有效期筛选" @update:value="(value) => setFilter('expiry', value)" />
    </div>
    <n-alert v-if="vault.error" type="error">{{ vault.error }} <n-button text @click="vault.load(true)">重试</n-button></n-alert>
    <div v-if="selecting && displayedItems.length" class="batch-toolbar">
      <n-checkbox :checked="pageSelected === pageItems.length" :indeterminate="pageSelected > 0 && pageSelected < pageItems.length" :disabled="batchBusy" @update:checked="selectPage">本页全选</n-checkbox>
      <n-text>已选 {{ selected.length }} 条</n-text>
      <template v-if="selected.length">
        <n-button size="small" :disabled="batchBusy" @click="selected = []">取消选择</n-button>
        <n-button v-if="vault.filter === 'trash'" size="small" :loading="batchBusy" @click="batch({ type: 'restore' })">恢复所选</n-button>
        <template v-else>
          <n-button size="small" :disabled="batchBusy" @click="batchChange = 'project'; batchValue = null">修改项目</n-button>
          <n-button size="small" :disabled="batchBusy" @click="batchChange = 'environment'; batchValue = null">修改环境</n-button>
          <n-button size="small" :disabled="batchBusy" @click="batchTrash">删除所选</n-button>
          <PlaintextExport :ids="selected" :disabled="batchBusy" />
        </template>
      </template>
    </div>

    <n-spin :show="vault.loading">
      <n-empty v-if="!vault.loading && displayedItems.length === 0" :description="query || projectId || environment || itemType || expiry ? '没有匹配的凭证' : emptyDescription" class="empty">
        <template #icon><n-icon><key-outline /></n-icon></template>
        <template #extra>
          <n-button v-if="query || projectId || environment || itemType || expiry" @click="router.replace({ name: 'vault', query: { filter: route.query.filter } })">清除筛选</n-button>
          <n-button v-else-if="vault.filter === 'all'" type="primary" @click="router.push({ query: { new: '1' } })">新建第一条凭证</n-button>
        </template>
      </n-empty>

      <n-list v-else bordered class="item-list">
        <n-list-item v-for="item in pageItems" :key="item.id">
          <div class="item-row">
            <n-checkbox v-if="selecting" :checked="selected.includes(item.id)" :disabled="batchBusy" :aria-label="`选择${item.title}`" @update:checked="(checked) => selected = checked ? [...selected, item.id] : selected.filter((id) => id !== item.id)" />
            <n-icon :size="24" aria-hidden="true"><component :is="ITEM_TYPE_ICONS[item.type]" /></n-icon>
            <div class="item-main">
              <div class="item-title-line"><n-button text class="item-title" @click="openEdit(item)">{{ item.title }}</n-button><n-icon v-if="item.pinned" class="item-marker" aria-label="已置顶"><pin /></n-icon><n-icon v-if="item.favorite" class="item-marker" aria-label="已收藏"><star /></n-icon></div>
              <div class="item-sub">
                <n-button v-if="item.username && vault.filter !== 'trash'" text class="item-account" title="点击复制账号" :aria-label="`复制账号 ${item.username}`" @click="copy(item.username, item.id, '账号')">{{ item.username }}</n-button>
                <n-text v-else depth="3">{{ subtitle(item) }}</n-text>
                <n-tag v-if="item.expiresAt" size="small" :type="expiryState(item.expiresAt, now) === 'expired' ? 'error' : ['soon', 'invalid'].includes(expiryState(item.expiresAt, now)) ? 'warning' : 'default'">{{ expiryState(item.expiresAt, now) === 'invalid' ? '日期待修正' : `${expiryState(item.expiresAt, now) === 'expired' ? '已过期' : expiryState(item.expiresAt, now) === 'soon' ? '即将到期' : '到期'}：${item.expiresAt}` }}</n-tag><n-tag v-if="item.projectId" size="small">{{ vault.projects.find((p) => p.id === item.projectId)?.name }}</n-tag>
              <n-tag v-if="item.environment" size="small" :type="item.environment === 'production' ? 'error' : 'default'">{{ ENVIRONMENT_OPTIONS.find((option) => option.value === item.environment)?.label }}</n-tag>
              <n-tag size="small" :bordered="false">{{ ITEM_TYPE_LABELS[item.type] }}</n-tag>
</div>
              <div v-if="vault.filter === 'recent' && item.lastAccessedAt !== undefined" class="item-sub"><n-text depth="3">最近使用：{{ new Date(item.lastAccessedAt).toLocaleString() }}</n-text></div>
              <div v-if="vault.filter === 'trash' && item.deletedAt !== undefined" class="item-sub"><n-text depth="3">自动删除：{{ new Date(item.deletedAt + 30 * 24 * 60 * 60 * 1000).toLocaleString() }}</n-text></div>
            </div>
            <div class="item-actions">
              <template v-if="vault.filter === 'trash'">
                <n-button quaternary size="small" @click="restore(item)">恢复</n-button>
                <n-button quaternary circle size="small" aria-label="彻底删除凭证" @click="removePermanently(item)"><template #icon><n-icon><trash-outline /></n-icon></template></n-button>
              </template>
              <template v-else>
                <n-button v-if="item.hasUrl" quaternary size="small" :aria-label="`打开 ${item.url || item.title}`" :loading="openingUrl === item.id" @click="openRowUrl(item)"><template #icon><n-icon><open-outline /></n-icon></template>打开</n-button>
                <n-button v-if="item.primaryKind" secondary size="small" class="item-copy-primary" :aria-label="`${primaryLabel(item.primaryKind)} ${item.title}`" :loading="copyingId === item.id" @click="copyRow(item)"><template #icon><n-icon><checkmark-outline v-if="copiedId === item.id" /><copy-outline v-else /></n-icon></template>{{ copiedId === item.id ? '已复制' : primaryLabel(item.primaryKind) }}</n-button>
                <n-button v-if="item.primaryKind" quaternary size="small" :aria-label="`${primaryLabel(item.primaryKind)}并最小化 ${item.title}`" :disabled="copyingId !== null" @click="copyRow(item, true)"><template #icon><n-icon><remove-outline /></n-icon></template>复制并最小化</n-button>
                <n-dropdown trigger="click" :options="moreOptions(item)" :menu-props="() => ({ role: 'menu' })" :node-props="() => ({ role: 'menuitem' })" @select="(key) => moreAction(key, item)"><n-button quaternary circle size="small" aria-haspopup="menu" :aria-label="`更多操作 ${item.title}`"><template #icon><n-icon><ellipsis-horizontal /></n-icon></template></n-button></n-dropdown>
              </template>
            </div>
          </div>
        </n-list-item>
      </n-list>
      <div v-if="displayedItems.length" class="pagination">
        <n-text depth="3">共 {{ displayedItems.length }} 条</n-text>
        <n-pagination v-if="displayedItems.length > pageSize" v-model:page="page" :page-size="pageSize" :item-count="displayedItems.length" :page-slot="5" show-quick-jumper />
      </div>
    </n-spin>

    <ItemFormModal v-if="modalShow" :key="newEditorKey" :show="modalShow" :item="editing" :draft="duplicateDraft ?? { type: itemType, projectId, environment }" :can-previous="detailIndex > 0" :can-next="detailIndex >= 0 && detailIndex < detailIds.length - 1" :navigating="navigating" @navigate="navigateDetail" @close="closeEditor" @duplicate="duplicate" />
    <n-modal :show="!!batchChange" preset="card" :title="batchChange === 'project' ? '批量修改项目' : '批量修改环境'" style="width: 460px; max-width: calc(100vw - 40px)" :closable="!batchBusy" :mask-closable="!batchBusy" :close-on-esc="!batchBusy" @update:show="(show) => !show && (batchChange = null)">
      <p>修改所选 {{ selected.length }} 条凭证，原内容会保留在各自历史版本中。</p>
      <n-select v-model:value="batchValue" :disabled="batchBusy" clearable :filterable="batchChange === 'project'" :placeholder="batchChange === 'project' ? '未分配项目' : '未设置环境'" :options="batchChange === 'project' ? vault.projects.map((project) => ({ label: project.name, value: project.id })) : ENVIRONMENT_OPTIONS" />
      <p v-if="batchChange === 'environment'"><n-text depth="3">环境变量集必须指定环境。</n-text></p>
      <template #footer><n-space justify="end"><n-button :disabled="batchBusy" @click="batchChange = null">取消</n-button><n-button type="primary" :loading="batchBusy" @click="batch(batchChange === 'project' ? { type: 'project', projectId: batchValue } : { type: 'environment', environment: batchValue as Environment | null })">保存修改</n-button></n-space></template>
    </n-modal>
  </AppShell>
</template>

<style scoped>
.batch-toolbar { display: flex; align-items: center; flex-wrap: wrap; gap: 12px; min-height: 32px; margin-bottom: 12px; }
.batch-toolbar > .n-text { color: var(--app-muted); font-size: 12px; }
.vault-heading { margin-bottom: 16px; }
.heading-title { display: flex; align-items: baseline; gap: 12px; }
.heading-title h1 { font-size: 24px; margin: 0; }
.heading-title > .n-text { font-size: 12px; }
.filters { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 10px; margin-bottom: 16px; }
.item-list :deep(.n-list-item) { padding: 13px 16px; }
.retention-notice { margin-bottom: 20px; }
.pagination { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 12px; margin-top: 16px; }
.item-row { display: flex; align-items: center; gap: 12px; width: 100%; min-width: 0; }
.item-row > .n-checkbox, .item-row > .n-icon { flex-shrink: 0; }
.item-row > .n-icon { box-sizing: content-box; padding: 7px; border: 1px solid var(--app-divider); border-radius: 10px; background: var(--app-input); color: var(--app-muted); }
.item-main { flex: 1; min-width: 0; }
.item-title { max-width: 100%; height: auto; margin-bottom: 5px; color: var(--app-text); font-weight: 600; font-size: 15px; line-height: 1.5; text-align: left; white-space: normal; overflow-wrap: anywhere; }
.item-title-line { display: flex; align-items: center; gap: 6px; }
.item-title-line .item-title { min-width: 0; }
.item-marker { flex-shrink: 0; color: var(--app-accent); font-size: 12px; }
.item-sub .n-tag { min-width: 0; max-width: 100%; }
.item-sub :deep(.n-tag__content) { display: block; max-width: 160px; overflow: hidden; text-overflow: ellipsis; }
.item-sub { display: flex; align-items: center; flex-wrap: wrap; gap: 6px 12px; color: var(--app-muted); font-size: 12px; overflow-wrap: anywhere; }
.item-account { min-width: 0; max-width: 100%; height: auto; font-size: inherit; text-align: left; white-space: normal; overflow-wrap: anywhere; }
.item-copy-primary { min-width: 108px; color: var(--app-accent); }
.item-account:hover, .item-account:focus-visible { text-decoration: underline; text-underline-offset: 3px; }
.item-actions { flex-shrink: 0; display: flex; align-items: center; gap: 6px; }
@container workspace (max-width: 860px) { .filters { grid-template-columns: repeat(2, minmax(0, 1fr)); } }
@container workspace (max-width: 560px) {
  .item-row { flex-wrap: wrap; }
  .item-row > .n-icon { display: none; }
  .item-actions { margin-left: auto; }
}
@container workspace (max-width: 360px) { .filters { grid-template-columns: minmax(0, 1fr); padding: 12px; } }
</style>
