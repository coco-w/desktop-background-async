<script setup lang="ts">
import { computed } from "vue";
import {
  CheckCircle,
  XCircle,
  Loader,
  GitCommit,
  Clock,
} from "lucide-vue-next";

type SyncStatusType = "idle" | "syncing" | "success" | "error";

const props = defineProps<{
  status: SyncStatusType;
  lastSync: string | null;
  message?: string;
  onSync: () => void;
}>();

const statusText = computed(() => {
  switch (props.status) {
    case "syncing":
      return "正在同步...";
    case "success":
      return "同步成功";
    case "error":
      return "同步失败";
    default:
      return "等待同步";
  }
});

const statusColor = computed(() => {
  switch (props.status) {
    case "syncing":
      return "bg-blue-50 border-blue-200";
    case "success":
      return "bg-green-50 border-green-200";
    case "error":
      return "bg-red-50 border-red-200";
    default:
      return "bg-gray-50 border-gray-200";
  }
});
</script>

<template>
  <div class="rounded-lg border p-4" :class="statusColor">
    <div class="flex items-center justify-between mb-3">
      <div class="flex items-center gap-2">
        <Loader
          v-if="status === 'syncing'"
          class="w-5 h-5 text-blue-500 animate-spin"
        />
        <CheckCircle
          v-else-if="status === 'success'"
          class="w-5 h-5 text-green-500"
        />
        <XCircle v-else-if="status === 'error'" class="w-5 h-5 text-red-500" />
        <GitCommit v-else class="w-5 h-5 text-gray-400" />
        <span>{{ statusText }}</span>
      </div>

      <button
        :disabled="status === 'syncing'"
        class="px-4 py-2 bg-blue-500 hover:bg-blue-600 disabled:bg-gray-400 text-white rounded-lg transition-colors disabled:cursor-not-allowed"
        @click="props.onSync()"
      >
        {{ status === "syncing" ? "同步中..." : "立即同步" }}
      </button>
    </div>

    <p v-if="message" class="text-sm text-gray-600 mb-2">{{ message }}</p>

    <div v-if="lastSync" class="flex items-center gap-1 text-sm text-gray-500">
      <Clock class="w-4 h-4" />
      <span>上次同步: {{ lastSync }}</span>
    </div>
  </div>
</template>
