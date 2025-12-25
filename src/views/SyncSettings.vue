<script setup lang="ts">
import { onMounted, reactive, shallowRef } from "vue";
import { GitBranch, RefreshCw, Settings, Save } from "lucide-vue-next";
import { load, type Store } from "@tauri-apps/plugin-store";

export interface SyncConfig {
  gitRepo: string;
  syncInterval: number;
  autoSync: boolean;
  branch: string;
}

const props = defineProps<{
  onSave: (settings: SyncConfig) => void;
}>();
const storedConfig = shallowRef<Store | null>(null);
const config = reactive<SyncConfig>({
  gitRepo: "",
  syncInterval: 30,
  autoSync: true,
  branch: "main",
});

onMounted(async () => {
  storedConfig.value = await load("store.json");
  if (storedConfig.value) {
    Object.assign(config, storedConfig.value);
  }
});

const intervals = [
  { label: "5分钟", value: 5 },
  { label: "15分钟", value: 15 },
  { label: "30分钟", value: 30 },
  { label: "1小时", value: 60 },
  { label: "2小时", value: 120 },
  { label: "手动同步", value: 0 },
];

const handleSave = async () => {
  storedConfig.value?.set("syncConfig", config);
  await storedConfig.value?.save();
  props.onSave({ ...config });
};
</script>

<template>
  <div class="bg-white rounded-lg shadow-sm border border-gray-200 p-6">
    <div class="flex items-center gap-2 mb-6">
      <Settings class="w-5 h-5 text-gray-700" />
      <h2 class="text-xl">同步设置</h2>
    </div>

    <div class="space-y-6">
      <div>
        <label class="block mb-2 text-sm">
          <GitBranch class="w-4 h-4 inline mr-1" />
          Git 仓库地址
        </label>
        <input
          type="text"
          placeholder="https://github.com/username/wallpapers.git"
          v-model="config.gitRepo"
          class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
        />
      </div>

      <div>
        <label class="block mb-2 text-sm">分支名称</label>
        <input
          type="text"
          placeholder="main"
          v-model="config.branch"
          class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
        />
      </div>

      <div>
        <label class="block mb-2 text-sm">
          <RefreshCw class="w-4 h-4 inline mr-1" />
          同步频率
        </label>
        <div class="grid grid-cols-3 gap-2">
          <button
            v-for="interval in intervals"
            :key="interval.value"
            @click="config.syncInterval = interval.value"
            class="px-4 py-2 rounded-lg border transition-colors"
            :class="
              config.syncInterval === interval.value
                ? 'bg-blue-500 text-white border-blue-500'
                : 'bg-white text-gray-700 border-gray-300 hover:border-blue-500'
            "
          >
            {{ interval.label }}
          </button>
        </div>
      </div>

      <div class="flex items-center justify-between">
        <span class="text-sm">启用自动同步</span>
        <button
          @click="config.autoSync = !config.autoSync"
          class="relative inline-flex h-6 w-11 items-center rounded-full transition-colors"
          :class="config.autoSync ? 'bg-blue-500' : 'bg-gray-300'"
        >
          <span
            class="inline-block h-4 w-4 transform rounded-full bg-white transition-transform"
            :class="config.autoSync ? 'translate-x-6' : 'translate-x-1'"
          />
        </button>
      </div>

      <button
        @click="handleSave"
        class="w-full bg-blue-500 hover:bg-blue-600 text-white py-3 rounded-lg flex items-center justify-center gap-2 transition-colors"
      >
        <Save class="w-5 h-5" />
        保存设置
      </button>
    </div>
  </div>
</template>
