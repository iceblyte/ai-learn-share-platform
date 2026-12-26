<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import request from '@/api/request'
import { categoryApi, tagApi } from '@/api/category'
import type { Category, Tag } from '@/types'
import AppModal from '@/components/AppModal.vue'
import { renderMarkdown } from '@/utils/markdown'

const stats = ref({
  totalUsers: 0,
  totalResources: 0,
  pendingResources: 0,
  pendingApplications: 0,
  todayActive: 0,
})

const pendingList = ref<any[]>([])
const recentUsers = ref<any[]>([])
const categories = ref<Category[]>([])
const tags = ref<Tag[]>([])
const loading = ref(true)

const pendingApps = ref<any[]>([])
const showAuditModal = ref(false)
const auditTarget = ref<any>(null)
const auditAction = ref<'APPROVE' | 'REJECT'>('APPROVE')

const showAppAuditModal = ref(false)
const appAuditTarget = ref<any>(null)
const appAuditAction = ref('')
const appRejectReason = ref('')

onMounted(async () => {
  try {
    const [statsRes, pendingRes, usersRes, catRes, tagRes, appsRes] = await Promise.all([
      request.get('/admin/statistics'),
      request.get('/admin/resources', { params: { status: 'PENDING', size: 5 } }),
      request.get('/admin/users', { params: { size: 4, sort: 'latest' } }),
      categoryApi.getTree(),
      tagApi.getHot(),
      request.get('/admin/publisher-applications', { params: { status: 'PENDING', size: 5 } }),
    ])
    stats.value = statsRes.data.data
    pendingList.value = pendingRes.data.data?.records || []
    recentUsers.value = usersRes.data.data?.records || []
    categories.value = catRes.data.data || []
    tags.value = tagRes.data.data || []
    pendingApps.value = appsRes.data.data?.records || []
  } catch {} finally {
    loading.value = false
  }
})

function confirmAudit(item: any, action: 'APPROVE' | 'REJECT') {
  auditTarget.value = item
  auditAction.value = action
  showAuditModal.value = true
}

// 查看改为弹窗预览：待审核资源前台详情页不可见，跳转是死链
const showViewModal = ref(false)
const viewTarget = ref<any>(null)

function openViewModal(item: any) {
  viewTarget.value = item
  showViewModal.value = true
}

/** 弹窗内描述按 markdown 渲染（已 DOMPurify 净化） */
const viewDescriptionHtml = computed(() => renderMarkdown(viewTarget.value?.description || ''))

async function executeAudit() {
  if (!auditTarget.value) return
  try {
    await request.put(`/admin/resources/${auditTarget.value.id}/audit`, { action: auditAction.value })
    pendingList.value = pendingList.value.filter(r => r.id !== auditTarget.value.id)
    stats.value.pendingResources--
  } catch {}
  showAuditModal.value = false
  auditTarget.value = null
}

function confirmAppAudit(app: any, action: string) {
  appAuditTarget.value = app
  appAuditAction.value = action
  appRejectReason.value = ''
  showAppAuditModal.value = true
}

async function executeAppAudit() {
  if (!appAuditTarget.value) return
  try {
    const body: any = { action: appAuditAction.value }
    if (appAuditAction.value === 'REJECT' && appRejectReason.value.trim()) {
      body.reason = appRejectReason.value.trim()
    }
    await request.put(`/admin/publisher-applications/${appAuditTarget.value.id}/audit`, body)
    pendingApps.value = pendingApps.value.filter(a => a.id !== appAuditTarget.value.id)
    stats.value.pendingApplications--
  } catch {}
  showAppAuditModal.value = false
  appAuditTarget.value = null
}

function formatTimeAgo(dateStr: string): string {
  const now = Date.now()
  const date = new Date(dateStr).getTime()
  const diff = now - date
  const minutes = Math.floor(diff / 60000)
  if (minutes < 1) return '刚刚'
  if (minutes < 60) return `${minutes} 分钟前`
  const hours = Math.floor(minutes / 60)
  if (hours < 24) return `${hours} 小时前`
  const days = Math.floor(hours / 24)
  if (days < 30) return `${days} 天前`
  return new Date(dateStr).toLocaleDateString()
}
</script>

<template>
  <div v-if="loading" class="flex justify-center py-20">
    <div class="animate-spin rounded-full h-10 w-10 border-b-2 border-primary-600"></div>
  </div>

  <div v-else>
    <!-- Stats Cards -->
    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 mb-6">
      <div class="bg-white rounded-xl border border-slate-200/90 p-5">
        <div class="flex items-center justify-between">
          <div>
            <p class="text-xs font-medium text-slate-500">总用户数</p>
            <p class="text-2xl font-semibold tracking-tight text-slate-900 tabular-nums mt-1.5">{{ stats.totalUsers.toLocaleString() }}</p>
          </div>
          <div class="w-10 h-10 bg-slate-100 rounded-lg flex items-center justify-center text-slate-500">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.75" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 19.128a9.38 9.38 0 002.625.372 9.337 9.337 0 004.121-.952 4.125 4.125 0 00-7.533-2.493M15 19.128v-.003c0-1.113-.285-2.16-.786-3.07M15 19.128v.106A12.318 12.318 0 018.624 21c-2.331 0-4.512-.645-6.374-1.766l-.001-.109a6.375 6.375 0 0111.964-3.07M12 6.375a3.375 3.375 0 11-6.75 0 3.375 3.375 0 016.75 0zm8.25 2.25a2.625 2.625 0 11-5.25 0 2.625 2.625 0 015.25 0z"/>
            </svg>
          </div>
        </div>
      </div>
      <div class="bg-white rounded-xl border border-slate-200/90 p-5">
        <div class="flex items-center justify-between">
          <div>
            <p class="text-xs font-medium text-slate-500">总资源数</p>
            <p class="text-2xl font-semibold tracking-tight text-slate-900 tabular-nums mt-1.5">{{ stats.totalResources.toLocaleString() }}</p>
          </div>
          <div class="w-10 h-10 bg-slate-100 rounded-lg flex items-center justify-center text-slate-500">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.75" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M19.5 14.25v-2.625a3.375 3.375 0 00-3.375-3.375h-1.5A1.125 1.125 0 0113.5 7.125v-1.5a3.375 3.375 0 00-3.375-3.375H8.25m0 12.75h7.5m-7.5 3H12M10.5 2.25H5.625c-.621 0-1.125.504-1.125 1.125v17.25c0 .621.504 1.125 1.125 1.125h12.75c.621 0 1.125-.504 1.125-1.125V11.25a9 9 0 00-9-9z"/>
            </svg>
          </div>
        </div>
      </div>
      <div class="bg-white rounded-xl border border-slate-200/90 p-5">
        <div class="flex items-center justify-between">
          <div>
            <p class="text-xs font-medium text-slate-500">待审核事项</p>
            <p class="text-2xl font-semibold tracking-tight text-amber-600 tabular-nums mt-1.5">{{ stats.pendingResources + (stats.pendingApplications || 0) }}</p>
            <p class="text-[11px] text-slate-400 mt-1">{{ stats.pendingResources }} 篇资源 / {{ stats.pendingApplications || 0 }} 份申请</p>
          </div>
          <div class="w-10 h-10 bg-amber-50 rounded-lg flex items-center justify-center text-amber-600">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.75" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 6v6h4.5m4.5 0a9 9 0 11-18 0 9 9 0 0118 0z"/>
            </svg>
          </div>
        </div>
      </div>
      <div class="bg-white rounded-xl border border-slate-200/90 p-5">
        <div class="flex items-center justify-between">
          <div>
            <p class="text-xs font-medium text-slate-500">今日活跃新增</p>
            <p class="text-2xl font-semibold tracking-tight text-slate-900 tabular-nums mt-1.5">{{ stats.todayActive }}</p>
          </div>
          <div class="w-10 h-10 bg-primary-50 rounded-lg flex items-center justify-center text-primary-600">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.75" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M2.25 18L9 11.25l4.306 4.307a11.95 11.95 0 015.814-5.519l2.74-1.22m0 0l-5.94-2.28m5.94 2.28l-2.28 5.941"/>
            </svg>
          </div>
        </div>
      </div>
    </div>

    <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
      <!-- Pending Resources -->
      <div class="bg-white rounded-xl shadow-sm border border-slate-200">
        <div class="flex items-center justify-between p-4 border-b border-slate-100">
          <h2 class="font-semibold">待审核资源</h2>
          <router-link to="/admin/resources" class="text-sm text-primary-500 hover:text-primary-600">查看全部</router-link>
        </div>
        <div v-if="pendingList.length === 0" class="p-8 text-center text-slate-400 text-sm">
          暂无待审核资源
        </div>
        <div v-else class="divide-y divide-slate-100">
          <div v-for="item in pendingList" :key="item.id" class="flex items-center gap-3 p-4">
            <div class="w-10 h-10 bg-amber-100 rounded-lg flex items-center justify-center flex-shrink-0">
              <svg class="w-5 h-5 text-amber-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/>
              </svg>
            </div>
            <div class="flex-1 min-w-0">
              <p class="text-sm font-medium truncate">{{ item.title }}</p>
              <p class="text-xs text-slate-400">{{ item.publisher?.nickname }} &middot; {{ formatTimeAgo(item.createdAt) }}</p>
            </div>
            <div class="flex items-center gap-1">
              <button @click="openViewModal(item)" class="px-2 py-1 text-xs bg-slate-100 text-slate-600 rounded hover:bg-slate-200">查看</button>
              <button @click="confirmAudit(item, 'APPROVE')" class="px-2 py-1 text-xs bg-green-500 text-white rounded hover:bg-green-600">通过</button>
              <button @click="confirmAudit(item, 'REJECT')" class="px-2 py-1 text-xs bg-red-500 text-white rounded hover:bg-red-600">拒绝</button>
            </div>
          </div>
        </div>
      </div>

      <!-- Pending Publisher Applications -->
      <div class="bg-white rounded-xl shadow-sm border border-slate-200">
        <div class="flex items-center justify-between p-4 border-b border-slate-100">
          <h2 class="font-semibold">待审核申请</h2>
          <router-link to="/admin/users" class="text-sm text-primary-500 hover:text-primary-600">查看全部</router-link>
        </div>
        <div v-if="pendingApps.length === 0" class="p-8 text-center text-slate-400 text-sm">
          暂无待审核申请
        </div>
        <div v-else class="divide-y divide-slate-100">
          <div v-for="app in pendingApps" :key="app.id" class="flex items-center gap-3 p-4">
            <div class="w-8 h-8 rounded-full flex items-center justify-center overflow-hidden flex-shrink-0">
              <img v-if="app.avatarUrl" :src="app.avatarUrl" class="w-full h-full object-cover" />
              <div v-else class="w-full h-full bg-amber-100 flex items-center justify-center">
                <span class="text-xs font-medium text-amber-600">{{ app.nickname?.[0] || '用' }}</span>
              </div>
            </div>
            <div class="flex-1 min-w-0">
              <p class="text-sm font-medium truncate">{{ app.nickname || app.username }}</p>
              <p class="text-xs text-slate-400 truncate">{{ app.reason || '未填写理由' }}</p>
            </div>
            <div class="flex items-center gap-1">
              <button @click="confirmAppAudit(app, 'APPROVE')" class="px-2 py-1 text-xs bg-green-500 text-white rounded hover:bg-green-600">通过</button>
              <button @click="confirmAppAudit(app, 'REJECT')" class="px-2 py-1 text-xs bg-red-500 text-white rounded hover:bg-red-600">拒绝</button>
            </div>
          </div>
        </div>
      </div>

      <!-- Recent Users -->
      <div class="bg-white rounded-xl shadow-sm border border-slate-200">
        <div class="flex items-center justify-between p-4 border-b border-slate-100">
          <h2 class="font-semibold">最近注册用户</h2>
          <router-link to="/admin/users" class="text-sm text-primary-500 hover:text-primary-600">查看全部</router-link>
        </div>
        <div v-if="recentUsers.length === 0" class="p-8 text-center text-slate-400 text-sm">
          暂无用户
        </div>
        <div v-else class="divide-y divide-slate-100">
          <div v-for="user in recentUsers" :key="user.id" class="flex items-center gap-3 p-4">
            <div class="w-8 h-8 rounded-full flex items-center justify-center overflow-hidden flex-shrink-0">
              <img v-if="user.avatarUrl" :src="user.avatarUrl" class="w-full h-full object-cover" />
              <div v-else class="w-full h-full bg-blue-100 flex items-center justify-center">
                <span class="text-xs font-medium text-blue-600">{{ user.nickname?.[0] || '用' }}</span>
              </div>
            </div>
            <div class="flex-1 min-w-0">
              <p class="text-sm font-medium">{{ user.nickname || user.username }}</p>
              <p class="text-xs text-slate-400">{{ user.email || user.username }}</p>
            </div>
            <span class="text-xs text-slate-400">{{ formatTimeAgo(user.createdAt) }}</span>
          </div>
        </div>
      </div>
    </div>

    <!-- Category & Tag Management -->
    <div class="grid grid-cols-1 lg:grid-cols-2 gap-6 mt-6">
      <!-- Categories -->
      <div class="bg-white rounded-xl shadow-sm border border-slate-200">
        <div class="flex items-center justify-between p-4 border-b border-slate-100">
          <h2 class="font-semibold">分类管理</h2>
          <router-link to="/admin/categories" class="text-sm text-primary-500 hover:text-primary-600">管理全部</router-link>
        </div>
        <div class="p-4">
          <div class="space-y-2">
            <template v-for="cat in categories" :key="cat.id">
              <div class="flex items-center justify-between p-2 rounded-lg hover:bg-slate-50">
                <div class="flex items-center gap-2">
                  <svg class="w-4 h-4 text-slate-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 7v10a2 2 0 002 2h14a2 2 0 002-2V9a2 2 0 00-2-2h-6l-2-2H5a2 2 0 00-2 2z"/>
                  </svg>
                  <span class="text-sm">{{ cat.name }}</span>
                </div>
              </div>
              <div
                v-for="child in cat.children"
                :key="child.id"
                class="flex items-center justify-between p-2 rounded-lg hover:bg-slate-50 pl-8"
              >
                <span class="text-sm text-slate-600">{{ child.name }}</span>
              </div>
            </template>
          </div>
        </div>
      </div>

      <!-- Tags -->
      <div class="bg-white rounded-xl shadow-sm border border-slate-200">
        <div class="flex items-center justify-between p-4 border-b border-slate-100">
          <h2 class="font-semibold">热门标签</h2>
          <router-link to="/admin/tags" class="text-sm text-primary-500 hover:text-primary-600">管理全部</router-link>
        </div>
        <div class="p-4">
          <div class="flex flex-wrap gap-2">
            <span
              v-for="tag in tags"
              :key="tag.id"
              class="inline-flex items-center gap-1.5 text-sm bg-slate-100 text-slate-700 px-3 py-1.5 rounded-lg"
            >
              {{ tag.name }}
              <span class="text-xs text-slate-400">({{ tag.usageCount || 0 }})</span>
            </span>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- Resource Preview Modal：弹窗展示待审核资源内容，markdown 渲染 -->
  <AppModal
    :visible="showViewModal"
    :title="viewTarget?.title || '资源预览'"
    width="max-w-3xl"
    @close="showViewModal = false"
  >
    <template #body>
      <div v-if="viewTarget" class="space-y-4 text-sm">
        <div class="flex flex-wrap items-center gap-3 text-xs text-slate-400">
          <span>发布者：{{ viewTarget.publisher?.nickname || '未知用户' }}</span>
          <span v-if="viewTarget.createdAt">{{ new Date(viewTarget.createdAt).toLocaleString() }}</span>
          <span v-if="viewTarget.category" class="px-2 py-0.5 bg-primary-50 text-primary-600 rounded">{{ viewTarget.category.name }}</span>
          <span v-if="viewTarget.resourceType" class="px-2 py-0.5 bg-slate-100 text-slate-500 rounded">{{ viewTarget.resourceType }}</span>
        </div>

        <div v-if="viewTarget.aiSummary">
          <h4 class="mb-1 text-xs font-semibold text-slate-500">AI 摘要</h4>
          <p class="rounded-lg bg-slate-50 px-3 py-2 text-slate-600">{{ viewTarget.aiSummary }}</p>
        </div>

        <div v-if="viewTarget.externalUrl">
          <h4 class="mb-1 text-xs font-semibold text-slate-500">外部链接</h4>
          <a
            :href="viewTarget.externalUrl"
            target="_blank"
            rel="noopener noreferrer"
            class="break-all text-primary-600 hover:underline"
          >{{ viewTarget.externalUrl }}</a>
        </div>

        <div v-if="viewTarget.description">
          <h4 class="mb-1 text-xs font-semibold text-slate-500">资源描述</h4>
          <!-- eslint-disable-next-line vue/no-v-html —— 已 DOMPurify 净化 -->
          <div class="md-preview max-h-80 overflow-y-auto break-words rounded-lg border border-slate-100 px-3 py-2 text-slate-600" v-html="viewDescriptionHtml"></div>
        </div>

        <div v-if="viewTarget.coverImageUrl">
          <h4 class="mb-1 text-xs font-semibold text-slate-500">封面</h4>
          <img :src="viewTarget.coverImageUrl" class="max-h-48 rounded-lg border border-slate-100" alt="cover"/>
        </div>
      </div>
    </template>
    <template #footer>
      <button @click="showViewModal = false" class="px-4 py-2 text-sm text-slate-600 border border-slate-300 rounded-lg hover:bg-slate-50">关闭</button>
      <button
        @click="showViewModal = false; confirmAudit(viewTarget, 'APPROVE')"
        class="px-4 py-2 text-sm text-white rounded-lg bg-green-500 hover:bg-green-600"
      >
        通过
      </button>
      <button
        @click="showViewModal = false; confirmAudit(viewTarget, 'REJECT')"
        class="px-4 py-2 text-sm text-white rounded-lg bg-red-500 hover:bg-red-600"
      >
        拒绝
      </button>
    </template>
  </AppModal>

  <!-- Audit Confirmation Modal -->
  <AppModal
    :visible="showAuditModal"
    :title="auditAction === 'APPROVE' ? '确认通过' : '确认拒绝'"
    @close="showAuditModal = false"
    @confirm="executeAudit"
  >
    <template #body>
      <p class="text-sm text-slate-600">
        确定要{{ auditAction === 'APPROVE' ? '通过' : '拒绝' }}资源「{{ auditTarget?.title }}」吗？
      </p>
    </template>
    <template #footer>
      <button @click="showAuditModal = false" class="px-4 py-2 text-sm text-slate-600 border border-slate-300 rounded-lg hover:bg-slate-50">取消</button>
      <button
        @click="executeAudit"
        :class="['px-4 py-2 text-sm text-white rounded-lg', auditAction === 'APPROVE' ? 'bg-green-500 hover:bg-green-600' : 'bg-red-500 hover:bg-red-600']"
      >
        {{ auditAction === 'APPROVE' ? '确认通过' : '确认拒绝' }}
      </button>
    </template>
  </AppModal>

  <!-- Publisher Application Audit Modal -->
  <AppModal
    :visible="showAppAuditModal"
    :title="appAuditAction === 'APPROVE' ? '确认通过' : '确认拒绝'"
    @close="showAppAuditModal = false"
    @confirm="executeAppAudit"
  >
    <template #body>
      <p class="text-sm text-slate-600 mb-2">
        确定{{ appAuditAction === 'APPROVE' ? '通过' : '拒绝' }} <strong>{{ appAuditTarget?.nickname || appAuditTarget?.username }}</strong> 的发布者申请吗？
      </p>
      <textarea
        v-if="appAuditAction === 'REJECT'"
        v-model="appRejectReason"
        rows="3"
        placeholder="请输入拒绝原因（可选）..."
        class="w-full border border-slate-300 rounded-lg px-4 py-2.5 text-sm focus:ring-2 focus:ring-primary-500 focus:border-primary-500 resize-none mt-2"
      ></textarea>
    </template>
    <template #footer>
      <button @click="showAppAuditModal = false" class="px-4 py-2 text-sm text-slate-600 border border-slate-300 rounded-lg hover:bg-slate-50">取消</button>
      <button
        @click="executeAppAudit"
        :class="['px-4 py-2 text-sm text-white rounded-lg', appAuditAction === 'APPROVE' ? 'bg-green-500 hover:bg-green-600' : 'bg-red-500 hover:bg-red-600']"
      >
        {{ appAuditAction === 'APPROVE' ? '确认通过' : '确认拒绝' }}
      </button>
    </template>
  </AppModal>
</template>
