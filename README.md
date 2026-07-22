# ExamBoard

**ExamBoard** 是一個基於 [Vue.js](https://vuejs.org/) 開發的現代化考試管理與顯示面板。它旨在為考試環境提供精準的計時、透明的資訊揭露以及即時的公告推送，提升考場的專業性與效率。

## 核心功能

* **即時倒數計時**：高對比度的精準計時器，隨時掌握考試剩餘時間。
* **多維度資訊看板**：清楚顯示考試名稱、科目、座位資訊及考生狀態。
* **即時公告系統**：監考端可發布重要通知，考生端即時同步顯示。
* **響應式設計**：針對各類螢幕尺寸優化，確保字體清晰、可讀性高。
* **全螢幕模式**：支援全螢幕監控，減少介面干擾。

## 技術棧

* **框架**: Rspack + Vue 3 (Setup) + Pinia + Vue Router + VueUse + TanStack Query + Vitest
* **語言**: TypeScript
* **UI 框架**: [Nuxt UI](https://ui.nuxt.com/) / [Tailwind CSS](https://tailwindcss.com/)
* **狀態管理**: Pinia / useState
* **即時通訊**: Socket.io / Pusher (預留擴充)

## 專案結構

```text
├── components/       # UI 組件 (Timer, Header, Announcement)
├── composables/      # 核心邏輯 (計時器 hook)
├── layouts/          # 頁面佈局
├── pages/            # 路由頁面 (Dashboard, Admin)
├── server/           # Nitro 後端 API 與 WebSockets
└── assets/           # 全域樣式與靜態資源

```

## 快速開始

### 1. 安裝依賴

確保你的環境已安裝 Node.js (建議 v20+)。

```bash
# 安裝依賴
npm install

```

### 2. 開發環境啟動

```bash
# 啟動開發伺服器
npm run dev

```

### 3. 建置專案

```bash
# 建置生產版本
npm run build

```

## 計時器邏輯範例 (`composables/useExamTimer.ts`)

我們使用 `useExamTimer` 來確保計時的一致性：

```typescript
export const useExamTimer = (endTime: Date) => {
  const timeLeft = ref(0);
  
  const update = () => {
    const diff = endTime.getTime() - Date.now();
    timeLeft.value = Math.max(0, diff);
  };
  
  // 於組件掛載時啟動計時
  onMounted(() => {
    update();
    const timer = setInterval(update, 1000);
    onUnmounted(() => clearInterval(timer));
  });
  
  return { timeLeft };
}

```

## 貢獻與開發建議

如果你想參與 ExamBoard 的開發：

1. **Fork** 本專案。
2. 建立你的分支 (`git checkout -b feature/amazing-feature`)。
3. 提交更改 (`git commit -m 'Add some amazing feature'`)。
4. 推送到分支 (`git push origin feature/amazing-feature`)。
5. 開啟 Pull Request。

## 授權

MIT License © 2026 ExamBoard
