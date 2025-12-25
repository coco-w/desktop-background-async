<script setup lang="ts">
import { ref } from 'vue'
import { Upload, Image as ImageIcon } from 'lucide-vue-next'

const props = defineProps<{
  onUpload: (files: FileList) => void
}>()

const fileInputRef = ref<HTMLInputElement | null>(null)

const handleDragOver = (e: DragEvent) => {
  e.preventDefault()
  e.stopPropagation()
}

const handleDrop = (e: DragEvent) => {
  e.preventDefault()
  e.stopPropagation()

  if (e.dataTransfer?.files && e.dataTransfer.files.length > 0) {
    props.onUpload(e.dataTransfer.files)
  }
}

const handleClick = () => {
  fileInputRef.value?.click()
}

const handleFileChange = (e: Event) => {
  const target = e.target as HTMLInputElement
  if (target.files && target.files.length > 0) {
    props.onUpload(target.files)
  }
}
</script>

<template>
  <div
    class="border-2 border-dashed border-gray-300 rounded-lg p-12 text-center cursor-pointer hover:border-blue-500 hover:bg-blue-50/50 transition-all"
    @dragover="handleDragOver"
    @drop="handleDrop"
    @click="handleClick"
  >
    <input
      ref="fileInputRef"
      type="file"
      accept="image/*"
      multiple
      class="hidden"
      @change="handleFileChange"
    />

    <div class="flex flex-col items-center gap-4">
      <div class="p-4 bg-blue-100 rounded-full">
        <Upload class="w-8 h-8 text-blue-600" />
      </div>

      <div>
        <p class="text-lg mb-1">拖放图片到这里，或点击上传</p>
        <p class="text-sm text-gray-500">支持 JPG、PNG、WebP 等格式</p>
      </div>

      <div class="flex items-center gap-2 text-sm text-gray-400">
        <ImageIcon class="w-4 h-4" />
        <span>支持多张图片同时上传</span>
      </div>
    </div>
  </div>
</template>
