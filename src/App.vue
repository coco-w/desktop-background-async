<script setup lang="ts">
import { ref } from "vue";
import {
  Image as ImageIcon,
  Settings as SettingsIcon,
  Upload as UploadIcon,
} from "lucide-vue-next";
import WallpaperGallery from "./views/WallpaperGallery.vue";
import UploadArea from "./views/UploadArea.vue";
import SyncSettings, { type SyncConfig } from "./views/SyncSettings.vue";
import SyncStatus from "./views/SyncStatus.vue";

interface Wallpaper {
  id: string;
  url: string;
  name: string;
  uploadDate: string;
  isCurrent: boolean;
}

type TabType = "gallery" | "upload" | "settings";
type SyncStatusType = "idle" | "syncing" | "success" | "error";

const activeTab = ref<TabType>("gallery");
const syncStatus = ref<SyncStatusType>("idle");
const lastSync = ref<string | null>("2025-12-25 10:30:00");
const syncMessage = ref<string>("");

const wallpapers = ref<Wallpaper[]>([
  {
    id: "1",
    url: "https://images.unsplash.com/photo-1506905925346-21bda4d32df4?w=800&h=450&fit=crop",
    name: "山景壁纸.jpg",
    uploadDate: "2025-12-20",
    isCurrent: true,
  },
  {
    id: "2",
    url: "https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?w=800&h=450&fit=crop",
    name: "雪山风光.jpg",
    uploadDate: "2025-12-19",
    isCurrent: false,
  },
  {
    id: "3",
    url: "https://images.unsplash.com/photo-1507525428034-b723cf961d3e?w=800&h=450&fit=crop",
    name: "海滩日落.jpg",
    uploadDate: "2025-12-18",
    isCurrent: false,
  },
  {
    id: "4",
    url: "https://images.unsplash.com/photo-1518837695005-2083093ee35b?w=800&h=450&fit=crop",
    name: "极光夜空.jpg",
    uploadDate: "2025-12-17",
    isCurrent: false,
  },
  {
    id: "5",
    url: "https://images.unsplash.com/photo-1469474968028-56623f02e42e?w=800&h=450&fit=crop",
    name: "森林小道.jpg",
    uploadDate: "2025-12-16",
    isCurrent: false,
  },
  {
    id: "6",
    url: "https://images.unsplash.com/photo-1501785888041-af3ef285b470?w=800&h=450&fit=crop",
    name: "湖泊倒影.jpg",
    uploadDate: "2025-12-15",
    isCurrent: false,
  },
]);

const handleUpload = (files: FileList) => {
  const newWallpapers: Wallpaper[] = Array.from(files).map((file, index) => ({
    id: Date.now().toString() + index,
    url: URL.createObjectURL(file),
    name: file.name,
    uploadDate: new Date().toISOString().split("T")[0],
    isCurrent: false,
  }));

  wallpapers.value = [...newWallpapers, ...wallpapers.value];
  activeTab.value = "gallery";
};

const handleSetWallpaper = (id: string) => {
  wallpapers.value = wallpapers.value.map((w) => ({
    ...w,
    isCurrent: w.id === id,
  }));
};

const handleDeleteWallpaper = (id: string) => {
  wallpapers.value = wallpapers.value.filter((w) => w.id !== id);
};

const handleSaveSettings = (settings: SyncConfig) => {
  console.log("保存设置:", settings);
};

const handleSync = () => {
  syncStatus.value = "syncing";
  syncMessage.value = "正在从 Git 仓库拉取最新壁纸...";

  setTimeout(() => {
    syncStatus.value = "success";
    syncMessage.value = "成功同步 3 张新壁纸";
    lastSync.value = new Date().toLocaleString("zh-CN");

    setTimeout(() => {
      syncStatus.value = "idle";
    }, 3000);
  }, 2000);
};

const tabs: Array<{ id: TabType; label: string; icon: any }> = [
  { id: "gallery", label: "壁纸画廊", icon: ImageIcon },
  { id: "upload", label: "上传壁纸", icon: UploadIcon },
  { id: "settings", label: "同步设置", icon: SettingsIcon },
];
</script>

<template>
  <div class="min-h-screen bg-gradient-to-br from-gray-50 to-gray-100">
    <header class="bg-white shadow-sm border-b border-gray-200">
      <div class="max-w-7xl mx-auto px-6 py-4">
        <h1 class="text-2xl mb-4">桌面背景同步管理器</h1>
        <SyncStatus
          :status="syncStatus"
          :lastSync="lastSync"
          :message="syncMessage"
          :onSync="handleSync"
        />
      </div>
    </header>

    <nav class="bg-white border-b border-gray-200">
      <div class="max-w-7xl mx-auto px-6">
        <div class="flex gap-1">
          <div role="tablist" className="tabs tabs-border">
            <a
              role="tab"
              v-for="tab in tabs"
              :key="tab.id"
              @click="activeTab = tab.id"
              :class="
                activeTab === tab.id ? 'tab tab-active' : 'tab cursor-pointer'
              "
              >{{ tab.label }}</a
            >
          </div>
        </div>
      </div>
    </nav>

    <main class="max-w-7xl mx-auto px-6 py-8">
      <div v-if="activeTab === 'gallery'">
        <div class="mb-6 flex items-center justify-between">
          <h2 class="text-xl">所有壁纸 ({{ wallpapers.length }})</h2>
        </div>
        <WallpaperGallery
          :wallpapers="wallpapers"
          :onSetWallpaper="handleSetWallpaper"
          :onDeleteWallpaper="handleDeleteWallpaper"
        />
      </div>

      <div v-else-if="activeTab === 'upload'">
        <div class="mb-6">
          <h2 class="text-xl mb-2">上传新壁纸</h2>
          <p class="text-gray-600">
            上传的壁纸将会被添加到 Git 仓库并同步到其他设备
          </p>
        </div>
        <UploadArea :onUpload="handleUpload" />
      </div>

      <div v-else-if="activeTab === 'settings'" class="max-w-2xl">
        <SyncSettings :onSave="handleSaveSettings" />

        <div class="mt-6 bg-blue-50 border border-blue-200 rounded-lg p-4">
          <h3 class="mb-2">💡 使用说明</h3>
          <ul class="text-sm text-gray-700 space-y-1">
            <li>• 配置 Git 仓库地址后，应用会自动将壁纸同步到远程仓库</li>
            <li>• 在其他设备上使用相同的仓库地址，即可同步所有壁纸</li>
            <li>• 建议使用私有仓库以保护个人壁纸隐私</li>
            <li>• 自动同步功能会根据设置的频率定期从仓库拉取最新壁纸</li>
          </ul>
        </div>
      </div>
    </main>
  </div>
</template>
