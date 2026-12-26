<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import { resourceApi } from '@/api/resource'
import { categoryApi } from '@/api/category'
import { aiApi } from '@/api/ai'
import type { Resource, Category, Recommendation } from '@/types'

const router = useRouter()
const categories = ref<Category[]>([])
const hotResources = ref<Resource[]>([])
const latestResources = ref<Resource[]>([])
const recommendations = ref<Recommendation[]>([])
const loading = ref(true)
const activeCategory = ref<number | null>(null)
const categoryResources = ref<Resource[]>([])
const categoryLoading = ref(false)
const coverTones = [
  { bg: 'bg-slate-100/90', icon: 'text-slate-400' },
  { bg: 'bg-blue-50/80', icon: 'text-blue-400' },
  { bg: 'bg-stone-100/90', icon: 'text-stone-400' },
  { bg: 'bg-sky-50/80', icon: 'text-sky-500/70' },
  { bg: 'bg-emerald-50/70', icon: 'text-emerald-500/70' },
  { bg: 'bg-amber-50/70', icon: 'text-amber-500/70' },
]

onMounted(async () => {
  try {
    const [catRes, hotRes, latestRes] = await Promise.all([
      categoryApi.getTree(),
      resourceApi.getHot(),
      resourceApi.getLatest(),
    ])
    categories.value = catRes.data.data
    hotResources.value = hotRes.data.data
    latestResources.value = latestRes.data.data

    try {
      const recRes = await aiApi.getRecommendations()
      recommendations.value = normalizeRecommendations(recRes.data.data)
    } catch {}
  } finally {
    loading.value = false
  }
})

function goToResource(id: number) {
  router.push(`/resource/${id}`)
}

/** 点击发布者昵称/头像进入用户主页（阻止冒泡，避免触发整卡跳转） */
function goPublisher(publisher?: { id: number } | null) {
  if (publisher?.id) router.push(`/user/${publisher.id}`)
}

async function goToCategory(id: number | null) {
  activeCategory.value = id
  if (id === null) {
    categoryResources.value = []
    return
  }
  categoryLoading.value = true
  try {
    const res = await resourceApi.getList({ categoryId: id, size: 8 })
    categoryResources.value = res.data.data?.records || []
  } catch {
    categoryResources.value = []
  } finally {
    categoryLoading.value = false
  }
}

function getCoverTone(index: number) {
  return coverTones[index % coverTones.length]
}

function normalizeRecommendations(data: any): Recommendation[] {
  if (Array.isArray(data)) return data
  return data?.records || []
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
  <div>
    <!-- Category Navigation -->
    <nav class="bg-white border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex items-center gap-6 h-12 overflow-x-auto text-sm">
          <button
            @click="goToCategory(null)"
            :class="[
              'whitespace-nowrap pb-0.5 font-medium transition-colors',
              activeCategory === null
                ? 'text-primary-600 border-b-2 border-primary-500'
                : 'text-slate-600 hover:text-primary-500'
            ]"
          >
            全部
          </button>
          <button
            v-for="cat in categories"
            :key="cat.id"
            @click="goToCategory(cat.id)"
            :class="[
              'whitespace-nowrap pb-0.5 transition-colors',
              activeCategory === cat.id
                ? 'text-primary-600 font-medium border-b-2 border-primary-500'
                : 'text-slate-600 hover:text-primary-500'
            ]"
          >
            {{ cat.name }}
          </button>
        </div>
      </div>
    </nav>

    <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">

      <!-- Category Filtered Resources -->
      <section v-if="activeCategory !== null" class="mb-10">
        <div class="flex items-center justify-between mb-4">
          <h2 class="text-lg font-semibold">
            {{ categories.find(c => c.id === activeCategory)?.name || '分类资源' }}
          </h2>
          <button
            @click="goToCategory(null)"
            class="text-sm text-slate-500 hover:text-primary-500"
          >
            清除筛选
          </button>
        </div>
        <div v-if="categoryLoading" class="flex justify-center py-12">
          <div class="animate-spin rounded-full h-8 w-8 border-b-2 border-primary-600"></div>
        </div>
        <div v-else-if="categoryResources.length === 0" class="text-center py-12 text-slate-400">
          该分类下暂无资源
        </div>
        <div v-else class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
          <div
            v-for="(res, index) in categoryResources"
            :key="res.id"
            class="bg-white rounded-xl border border-slate-200/90 overflow-hidden hover:border-slate-300 hover:shadow-sm transition-all cursor-pointer"
            @click="goToResource(res.id)"
          >
            <div class="h-32 flex items-center justify-center overflow-hidden relative cover-pattern" :class="getCoverTone(index).bg">
              <img v-if="res.coverImageUrl" :src="res.coverImageUrl" :alt="res.title" class="w-full h-full object-cover" loading="lazy"/>
              <svg v-else class="w-10 h-10" :class="getCoverTone(index).icon" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19.5 14.25v-2.625a3.375 3.375 0 00-3.375-3.375h-1.5A1.125 1.125 0 0113.5 7.125v-1.5a3.375 3.375 0 00-3.375-3.375H8.25m0 12.75h7.5m-7.5 3H12M10.5 2.25H5.625c-.621 0-1.125.504-1.125 1.125v17.25c0 .621.504 1.125 1.125 1.125h12.75c.621 0 1.125-.504 1.125-1.125V11.25a9 9 0 00-9-9z"/>
              </svg>
              <span v-if="res.category?.name" class="absolute top-2.5 left-2.5 text-[11px] font-medium bg-white/90 backdrop-blur-sm text-slate-600 px-2 py-0.5 rounded-md border border-slate-200/60">
                {{ res.category.name }}
              </span>
            </div>
            <div class="p-3.5">
              <h3 class="font-medium text-sm text-slate-900 truncate">{{ res.title }}</h3>
              <p class="text-xs text-slate-500 mt-1 line-clamp-2 leading-relaxed">{{ res.aiSummary || res.description }}</p>
              <div class="flex items-center gap-1.5 mt-2.5">
                <span v-for="tag in res.tags?.slice(0, 2)" :key="tag.id" class="text-[11px] bg-slate-100 text-slate-600 px-1.5 py-0.5 rounded">
                  {{ tag.name }}
                </span>
              </div>
              <div class="flex items-center justify-between mt-3 pt-2.5 border-t border-slate-100">
                <span class="text-xs text-slate-400 hover:text-primary-600 cursor-pointer transition-colors" @click.stop="goPublisher(res.publisher)">{{ res.publisher?.nickname || '已注销用户' }}</span>
                <span class="text-xs text-slate-500 tabular-nums flex items-center gap-0.5">
                  <svg class="w-3.5 h-3.5 text-amber-400" fill="currentColor" viewBox="0 0 24 24">
                    <path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/>
                  </svg>
                  {{ res.avgRating?.toFixed(1) }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Personalized Recommendation Section -->
      <section v-if="recommendations.length > 0" class="mb-10">
        <div class="flex items-center justify-between mb-4">
          <div class="flex items-center gap-2">
            <svg class="w-5 h-5 text-primary-600" fill="none" stroke="currentColor" stroke-width="1.75" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 21a9 9 0 100-18 9 9 0 000 18zm0 0l2.12-6.88L21 12l-6.88-2.12L12 3l-2.12 6.88L3 12l6.88 2.12L12 21z" />
            </svg>
            <h2 class="text-base font-semibold tracking-tight text-slate-900">为你推荐</h2>
            <span class="text-[11px] bg-slate-100 text-slate-500 px-2 py-0.5 rounded font-medium">基于学习兴趣</span>
          </div>
        </div>
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
          <div
            v-for="rec in recommendations"
            :key="rec.resource.id"
            class="bg-white rounded-xl border border-slate-200/90 p-4 hover:border-slate-300 hover:shadow-sm transition-all cursor-pointer flex flex-col justify-between"
            @click="goToResource(rec.resource.id)"
          >
            <div class="flex items-start gap-3">
              <div class="w-14 h-14 bg-slate-100 rounded-lg flex items-center justify-center flex-shrink-0 overflow-hidden border border-slate-200/60">
                <img v-if="rec.resource.coverImageUrl" :src="rec.resource.coverImageUrl" :alt="rec.resource.title" class="w-full h-full object-cover" loading="lazy"/>
                <svg v-else class="w-6 h-6 text-slate-400" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M12 6.042A8.967 8.967 0 006 3.75c-1.052 0-2.062.18-3 .512v14.25A8.987 8.987 0 016 18c2.305 0 4.408.867 6 2.292m0-14.25a8.966 8.966 0 016-2.292c1.052 0 2.062.18 3 .512v14.25A8.987 8.987 0 0018 18a8.967 8.967 0 00-6 2.292m0-14.25v14.25"/>
                </svg>
              </div>
              <div class="flex-1 min-w-0">
                <h3 class="font-medium text-sm text-slate-900 truncate">{{ rec.resource.title }}</h3>
                <p class="text-xs text-slate-500 mt-1 line-clamp-2 leading-relaxed">{{ rec.resource.aiSummary || rec.resource.description }}</p>
                <div class="flex items-center gap-1.5 mt-2">
                  <span
                    v-for="tag in rec.resource.tags?.slice(0, 2)"
                    :key="tag.id"
                    class="text-[11px] bg-slate-100 text-slate-600 px-1.5 py-0.5 rounded"
                  >
                    {{ tag.name }}
                  </span>
                </div>
              </div>
            </div>
            <div class="mt-3 pt-2.5 border-t border-slate-100 flex items-start gap-1.5">
              <span class="text-[11px] font-medium text-primary-600 flex-shrink-0 mt-0.5">推荐理由</span>
              <p class="text-xs text-slate-500 leading-relaxed">{{ rec.recommendReason }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Hot Resources -->
      <section class="mb-10">
        <div class="flex items-center justify-between mb-4">
          <div class="flex items-center gap-2">
            <svg class="w-5 h-5 text-slate-700" fill="none" stroke="currentColor" stroke-width="1.75" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M2.25 18L9 11.25l4.306 4.307a11.95 11.95 0 015.814-5.519l2.74-1.22m0 0l-5.94-2.28m5.94 2.28l-2.28 5.941" />
            </svg>
            <h2 class="text-base font-semibold tracking-tight text-slate-900">热门资源</h2>
          </div>
          <button
            @click="router.push({ name: 'Search', query: { sortBy: 'hot' } })"
            class="text-xs font-medium text-slate-500 hover:text-primary-600 transition-colors"
          >
            查看全部
          </button>
        </div>
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
          <div
            v-for="(res, index) in hotResources"
            :key="res.id"
            class="bg-white rounded-xl border border-slate-200/90 overflow-hidden hover:border-slate-300 hover:shadow-sm transition-all cursor-pointer"
            @click="goToResource(res.id)"
          >
            <div class="h-32 flex items-center justify-center overflow-hidden relative cover-pattern" :class="getCoverTone(index).bg">
              <img v-if="res.coverImageUrl" :src="res.coverImageUrl" :alt="res.title" class="w-full h-full object-cover" loading="lazy"/>
              <svg v-else class="w-10 h-10" :class="getCoverTone(index).icon" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19.5 14.25v-2.625a3.375 3.375 0 00-3.375-3.375h-1.5A1.125 1.125 0 0113.5 7.125v-1.5a3.375 3.375 0 00-3.375-3.375H8.25m0 12.75h7.5m-7.5 3H12M10.5 2.25H5.625c-.621 0-1.125.504-1.125 1.125v17.25c0 .621.504 1.125 1.125 1.125h12.75c.621 0 1.125-.504 1.125-1.125V11.25a9 9 0 00-9-9z"/>
              </svg>
              <span v-if="res.category?.name" class="absolute top-2.5 left-2.5 text-[11px] font-medium bg-white/90 backdrop-blur-sm text-slate-600 px-2 py-0.5 rounded-md border border-slate-200/60">
                {{ res.category.name }}
              </span>
            </div>
            <div class="p-3.5">
              <h3 class="font-medium text-sm text-slate-900 truncate">{{ res.title }}</h3>
              <p class="text-xs text-slate-500 mt-1 line-clamp-2 leading-relaxed">{{ res.aiSummary || res.description }}</p>
              <div class="flex items-center gap-1.5 mt-2.5">
                <span
                  v-for="tag in res.tags?.slice(0, 2)"
                  :key="tag.id"
                  class="text-[11px] bg-slate-100 text-slate-600 px-1.5 py-0.5 rounded"
                >
                  {{ tag.name }}
                </span>
              </div>
              <div class="flex items-center justify-between mt-3 pt-2.5 border-t border-slate-100">
                <div class="flex items-center gap-1.5 cursor-pointer group" @click.stop="goPublisher(res.publisher)">
                  <div class="w-5 h-5 bg-slate-100 rounded-full flex items-center justify-center group-hover:ring-2 group-hover:ring-primary-200 transition-all">
                    <span class="text-[10px] font-medium text-slate-600">
                      {{ res.publisher?.nickname?.[0] || '用' }}
                    </span>
                  </div>
                  <span class="text-xs text-slate-500 group-hover:text-primary-600 transition-colors">{{ res.publisher?.nickname || '已注销用户' }}</span>
                </div>
                <div class="flex items-center gap-2.5 text-xs text-slate-400 tabular-nums">
                  <span class="flex items-center gap-0.5">
                    <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="1.75" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"/>
                    </svg>
                    {{ res.likeCount }}
                  </span>
                  <span class="flex items-center gap-0.5 text-slate-500">
                    <svg class="w-3.5 h-3.5 text-amber-400" fill="currentColor" viewBox="0 0 24 24">
                      <path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/>
                    </svg>
                    {{ res.avgRating?.toFixed(1) }}
                  </span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Latest Resources -->
      <section>
        <div class="flex items-center justify-between mb-4">
          <div class="flex items-center gap-2">
            <svg class="w-5 h-5 text-slate-700" fill="none" stroke="currentColor" stroke-width="1.75" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 6v6h4.5m4.5 0a9 9 0 11-18 0 9 9 0 0118 0z" />
            </svg>
            <h2 class="text-base font-semibold tracking-tight text-slate-900">最新资源</h2>
          </div>
          <button
            @click="router.push({ name: 'Search', query: { sortBy: 'latest' } })"
            class="text-xs font-medium text-slate-500 hover:text-primary-600 transition-colors"
          >
            查看全部
          </button>
        </div>
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
          <div
            v-for="(res, index) in latestResources"
            :key="res.id"
            class="bg-white rounded-xl border border-slate-200/90 overflow-hidden hover:border-slate-300 hover:shadow-sm transition-all cursor-pointer"
            @click="goToResource(res.id)"
          >
            <div class="h-32 flex items-center justify-center overflow-hidden relative cover-pattern" :class="getCoverTone(index + 3).bg">
              <img v-if="res.coverImageUrl" :src="res.coverImageUrl" :alt="res.title" class="w-full h-full object-cover" loading="lazy"/>
              <svg v-else class="w-10 h-10" :class="getCoverTone(index + 3).icon" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M12 6.042A8.967 8.967 0 006 3.75c-1.052 0-2.062.18-3 .512v14.25A8.987 8.987 0 016 18c2.305 0 4.408.867 6 2.292m0-14.25a8.966 8.966 0 016-2.292c1.052 0 2.062.18 3 .512v14.25A8.987 8.987 0 0018 18a8.967 8.967 0 00-6 2.292m0-14.25v14.25"/>
              </svg>
              <span v-if="res.category?.name" class="absolute top-2.5 left-2.5 text-[11px] font-medium bg-white/90 backdrop-blur-sm text-slate-600 px-2 py-0.5 rounded-md border border-slate-200/60">
                {{ res.category.name }}
              </span>
            </div>
            <div class="p-3.5">
              <h3 class="font-medium text-sm text-slate-900 truncate">{{ res.title }}</h3>
              <p class="text-xs text-slate-500 mt-1 line-clamp-2 leading-relaxed">{{ res.aiSummary || res.description }}</p>
              <div class="flex items-center gap-1.5 mt-2.5">
                <span
                  v-for="tag in res.tags?.slice(0, 2)"
                  :key="tag.id"
                  class="text-[11px] bg-slate-100 text-slate-600 px-1.5 py-0.5 rounded"
                >
                  {{ tag.name }}
                </span>
              </div>
              <div class="flex items-center justify-between mt-3 pt-2.5 border-t border-slate-100">
                <span class="text-xs text-slate-400">{{ formatTimeAgo(res.createdAt) }}</span>
                <span class="text-xs text-slate-400 tabular-nums flex items-center gap-1">
                  <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="1.75" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M2.036 12.322a1.012 1.012 0 010-.639C3.423 7.51 7.36 4.5 12 4.5c4.638 0 8.573 3.007 9.963 7.178.07.207.07.431 0 .639C20.577 16.49 16.64 19.5 12 19.5c-4.638 0-8.573-3.007-9.963-7.178z"/>
                    <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/>
                  </svg>
                  {{ res.viewCount }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Loading -->
      <div v-if="loading" class="flex justify-center py-20">
        <div class="animate-spin rounded-full h-12 w-12 border-b-2 border-primary-600"></div>
      </div>
    </main>
  </div>
</template>
