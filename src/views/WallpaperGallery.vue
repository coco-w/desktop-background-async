<script setup lang="ts">
import { ref } from 'vue'
import { Check, Trash2, Download } from 'lucide-vue-next'

interface Wallpaper {
  id: string
  url: string
  name: string
  uploadDate: string
  isCurrent: boolean
}

const props = defineProps<{
  wallpapers: Wallpaper[]
  onSetWallpaper: (id: string) => void
  onDeleteWallpaper: (id: string) => void
}>()

const hoveredId = ref<string | null>(null)
</script>

<template>
  <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4">
    <div
      v-for="wallpaper in wallpapers"
      :key="wallpaper.id"
      class="relative group rounded-lg overflow-hidden bg-gray-100 aspect-video cursor-pointer"
      @mouseenter="hoveredId = wallpaper.id"
      @mouseleave="hoveredId = null"
      @click="props.onSetWallpaper(wallpaper.id)"
    >
      <img :src="wallpaper.url" :alt="wallpaper.name" class="w-full h-full object-cover" />

      <div v-if="wallpaper.isCurrent" class="absolute top-2 right-2 bg-green-500 text-white rounded-full p-1.5">
        <Check class="w-4 h-4" />
      </div>

      <div
        v-if="hoveredId === wallpaper.id"
        class="absolute inset-0 bg-black/50 flex items-center justify-center gap-2 transition-opacity"
      >
        <button
          class="p-2 bg-red-500 hover:bg-red-600 rounded-full transition-colors"
          title="删除"
          @click.stop="props.onDeleteWallpaper(wallpaper.id)"
        >
          <Trash2 class="w-5 h-5 text-white" />
        </button>
        <button class="p-2 bg-blue-500 hover:bg-blue-600 rounded-full transition-colors" title="下载">
          <Download class="w-5 h-5 text-white" />
        </button>
      </div>

      <div class="absolute bottom-0 left-0 right-0 bg-gradient-to-t from-black/70 to-transparent p-3">
        <p class="text-white text-sm truncate">{{ wallpaper.name }}</p>
        <p class="text-white/70 text-xs">{{ wallpaper.uploadDate }}</p>
      </div>
    </div>
  </div>
</template>
