---
theme: default
title: CaaS Migration Framework with AI
info: |
  CaaS Migration Framework with AI Presentation
  單位名稱：數位數據暨科技發展中心 DDT - 用戶科技發展部 UT – 平台科技科 PTD
  報告人：陳盈凱 Trie
  報告日期：2025/08/26
colorSchema: auto
highlighter: shiki
lineNumbers: false
drawings:
  persist: false
transition: slide-left
css: unocss
---

# CaaS Migration Framework with AI

<div class="pt-12">
  <span class="px-2 py-1 rounded-md bg-gray-100 text-gray-700 text-sm font-mono">
    Digital Data & Technology Development Center
  </span>
</div>

<div class="pt-8 text-gray-600">
  <div>📋 <strong>單位</strong>：數位數據暨科技發展中心 DDT - 用戶科技發展部 UT – 平台科技科 PTD</div>
  <div class="pt-2">👨‍💻 <strong>報告人</strong>：Trie</div>
  <div class="pt-2">📅 <strong>日期</strong>：2025/08/26</div>
</div>

<div class="abs-br m-6 text-xl text-gray-400">
  <carbon:presentation-file />
</div>

---
layout: default
---

## 📋 Agenda

<div class="grid grid-cols-2 gap-8 mt-8">
<div>

### 🎯 核心架構
- 🏢 CaaS 平台介紹
- 🔄 遷移架構設計
- 📊 遷移策略規劃
- 🔍 程式碼品質確保流程

</div>
<div>

### 💼 實踐案例
- 🗂️ 專案組織策略
- 📝 遷移核心原則
- 🎨 AI 工具整合實例
- 🎤 成果總結 & Q&A

</div>
</div>

---
layout: two-cols
---

## 🏢 CaaS 介紹

### CaaS（Cathay as a Service）

<div class="space-y-4">
  <div class="flex items-center space-x-3">
    <div class="w-8 h-8 bg-blue-100 rounded-full flex items-center justify-center">
      <carbon:calendar class="w-4 h-4 text-blue-600" />
    </div>
    <div class='w-fit'>
      <div class="font-semibold">推出時間</div>
      <div class="text-sm text-gray-600">2021年7月</div>
    </div>
  </div>
  
  <div class="flex items-center space-x-3">
    <div class="w-8 h-8 bg-green-100 rounded-full flex items-center justify-center">
      <carbon:api class="w-4 h-4 text-green-600" />
    </div>
    <div class='w-fit'>
      <div class="font-semibold">核心技術</div>
      <div class="text-sm text-gray-600">API 整合 + 雲端技術</div>
    </div>
  </div>
  
  <div class="flex items-center space-x-3">
    <div class="w-8 h-8 bg-purple-100 rounded-full flex items-center justify-center">
      <carbon:enterprise class="w-4 h-4 text-purple-600" />
    </div>
    <div class='w-fit'>
      <div class="font-semibold">服務範圍</div>
      <div class="text-sm text-gray-600">集團內各子公司（如國泰人壽、國泰世華銀行、國泰產險等）的金融服務統一於一個平台，提供跨產業的數位化金融解決方案</div>
    </div>
  </div>
  
  <div class="flex items-center space-x-3">
    <div class="w-8 h-8 bg-orange-100 rounded-full flex items-center justify-center">
      <carbon:user-multiple class="w-4 h-4 text-orange-600" />
    </div>
    <div class='w-fit'>
      <div class="font-semibold">前端開發團隊</div>
      <div class="text-sm text-gray-600">1 位正職開發人員 + 1 位委外廠商</div>
    </div>
  </div>
</div>

::right::

<div class="pl-8 relative h-full">
  <div class="space-y-4">
    <img src="/public/images/home-screenshot.png" alt="CaaS 系統截圖" class="rounded-lg shadow-lg" />
      <div class="absolute bottom-2 right-2 bg-white p-1 rounded shadow-sm">
        <a href="https://caas.cathayholdings.com" target="_blank" rel="noopener noreferrer" class="block w-fit">
          <img src="/public/images/home-qr-code.png" alt="QR Code - 點擊開啟 CaaS 網站" class="cursor-pointer hover:opacity-80 transition-opacity" />
        </a>
      </div>
  </div>
</div>

---
layout: default
---

## 🔄 遷移架構

<div class="grid grid-cols-2 gap-8 mt-6">
<div class="grid gap-4">

### 🎯 目標
<div class="bg-gradient-to-r from-blue-500 to-purple-600 text-white p-4 rounded-lg">
  <div class="font-semibold">Angular → React (Next.js)</div>
  <div class="text-sm mt-1 opacity-90">現代化前端架構遷移</div>
</div>

### 🛠️ 實施方法
<div class="space-y-3">
  <div class="flex items-center space-x-3">
    <span class="w-6 h-6 bg-green-100 text-green-600 rounded-full flex items-center justify-center text-sm font-bold">1</span>
    <span><strong>Monorepo 架構</strong>：採用統一程式碼庫管理</span>
  </div>
  <div class="flex items-center space-x-3">
    <span class="w-6 h-6 bg-blue-100 text-blue-600 rounded-full flex items-center justify-center text-sm font-bold">2</span>
    <span><strong>逐頁遷移</strong>：以網址為單位進行轉換</span>
  </div>
  <div class="flex items-center space-x-3">
    <span class="w-6 h-6 bg-purple-100 text-purple-600 rounded-full flex items-center justify-center text-sm font-bold">3</span>
    <span><strong>K8S Ingress</strong>：將網址轉導到相對應的 repository</span>
  </div>
</div>

</div>
<div>

### 📁 專案架構

<div style="max-height: 350px; overflow-y: auto; background: #f8f9fa; border: 1px solid #dee2e6; border-radius: 8px; padding: 1rem; font-family: 'Fira Code', monospace;">

```sh
./
├─ apps/                          ← 應用程式（Next.js）
│  ├─ docs/                       ← 文件站/設計系統網站
│  └─ web/                        ← 產品網站/主站
├─ packages/                      ← 共用套件
│  ├─ eslint-config/              ← ESLint 共用規則
│  ├─ tailwind-config/            ← Tailwind 共用設定與共享樣式
│  ├─ typescript-config/          ← TypeScript 共用設定
│  └─ ui/                         ← UI 元件庫（Storybook、測試、hooks、樣式）
├─ eslint.config.js               ← 根層 ESLint 設定
├─ package.json                   ← 根層腳本與相依
└─ README.md                      ← 專案說明
```

</div>

</div>
</div>

<style scoped>
.scrollable-code {
  max-height: 350px;
  overflow-y: auto;
  background: #f8f9fa;
  border: 1px solid #dee2e6;
  border-radius: 8px;
  padding: 1rem;
  font-family: 'Fira Code', monospace;
}

.scrollable-code pre {
  margin: 0;
  background: transparent !important;
}
</style>

---

## 📊 遷移策略

<div class="h-full flex items-center">
  <img src="/public/images/migration-strategy-diagram.png" alt="遷移策略圖" class="mx-auto max-w-4xl rounded-lg shadow-2xl" />
</div>

---
layout: two-cols
class: "h-full"
---

## 📋 程式碼品質確保流程

我們建立了完整的程式碼品質控管流程，確保遷移後的程式碼維持高標準。

<div class="space-y-4">
  <div class="bg-blue-50 p-4 rounded-lg border border-blue-200">
    <div class="flex items-center space-x-2 mb-2">
      <carbon:test-tool class="w-5 h-5 text-blue-600" />
      <span class="font-semibold text-blue-800">自動化測試</span>
    </div>
    <div class="text-sm text-blue-700">
      包含單元測試、整合測試與端對端測試
    </div>
  </div>
  
  <div class="bg-green-50 p-4 rounded-lg border border-green-200">
    <div class="flex items-center space-x-2 mb-2">
              <carbon:code class="w-5 h-5 text-green-600" />
      <span class="font-semibold text-green-800">程式碼審查</span>
    </div>
    <div class="text-sm text-green-700">
      透過 Pull Request 進行同儕審查
    </div>
  </div>
  
  <div class="mt-4 bg-orange-50 p-4 rounded-lg border border-orange-200">
    <div class="flex items-center space-x-2 mb-2">
      <carbon:book class="w-5 h-5 text-orange-600" />
      <span class="font-semibold text-orange-800">Storybook 整合</span>
    </div>
    <div class="text-sm text-orange-700">
      元件文件化與隔離測試環境
    </div>
  </div>
</div>

::right::

<div class="grid pl-4 gap-2">
  <img src="/public/images/code-quality-diagram.png" alt="程式碼品質控管流程圖" class="rounded-lg shadow-lg max-w-full" />

  <div v-click>
    <img src="/public/images/Storybook-screenshot.png" alt="Storybook 截圖" class="rounded-lg shadow-lg max-w-full" />
  </div>
</div>

---
layout: two-cols
---

## 🗂️ 專案組織策略

### 📋 指導文件系統

將目標專案統一管理，每個專案都配備完整的指導文件

<div class="bg-blue-50 p-4 rounded-lg border border-blue-200">
  <div class="flex items-center space-x-2 mb-2">
    <carbon:document class="w-5 h-5 text-blue-600" />
    <span class="font-semibold text-blue-800">instructions.md</span>
  </div>
  <div class="text-sm text-blue-700">
    為每個遷移專案提供詳細的操作指南，確保遷移過程的一致性與高品質
  </div>
</div>

<div class="mt-4 p-4 bg-yellow-50 rounded-lg border border-yellow-200">
  <div class="flex items-center space-x-2 mb-2">
    <carbon:document class="w-5 h-5 text-yellow-600" />
    <span class="font-semibold text-yellow-800">核心理念</span>
  </div>
  <div class="text-sm text-yellow-700">
    每個專案都包含 <code class="bg-yellow-100 px-1 rounded">instructions.md</code><br>
    確保遷移過程的一致性與可追蹤性
  </div>
</div>

::right::

<div class="pl-4">
  <img src="/public/images/instructions-diagram.png" alt="指導文件結構圖" class="rounded-lg shadow-lg max-w-full" />
  
  <div class="mt-4 space-y-2">
    <div class="flex items-center space-x-2 text-sm">
      <div class="w-3 h-3 bg-green-500 rounded-full"></div>
      <span>標準化遷移流程</span>
    </div>
    <div class="flex items-center space-x-2 text-sm">
      <div class="w-3 h-3 bg-blue-500 rounded-full"></div>
      <span>版本控制與追蹤</span>
    </div>
    <div class="flex items-center space-x-2 text-sm">
      <div class="w-3 h-3 bg-purple-500 rounded-full"></div>
      <span>團隊協作指南</span>
    </div>
  </div>
</div>

---

## ⚠️ 遷移核心原則

<div class="grid grid-cols-2 gap-6 mt-6">

<div class="bg-red-50 border-l-4 border-red-500 p-4 rounded-r-lg">
  <h4 class="text-red-800 font-bold text-lg mb-3 flex items-center">
    <carbon:warning class="w-5 h-5 mr-2" />
    重要警告
  </h4>
  <div class="space-y-2 text-red-700 text-sm">
    <div class="flex items-start space-x-2">
      <span class="bg-red-100 text-red-800 rounded-full w-5 h-5 flex items-center justify-center text-xs font-bold mt-0.5">1</span>
      <div><strong>分析先行</strong>：任何遷移都必須先完成完整分析</div>
    </div>
    <div class="flex items-start space-x-2">
      <span class="bg-red-100 text-red-800 rounded-full w-5 h-5 flex items-center justify-center text-xs font-bold mt-0.5">2</span>
      <div><strong>生成報告</strong>：創建詳細的 MD 格式分析報告</div>
    </div>
    <div class="flex items-start space-x-2">
      <span class="bg-red-100 text-red-800 rounded-full w-5 h-5 flex items-center justify-center text-xs font-bold mt-0.5">3</span>
      <div><strong>等待確認</strong>：用戶確認後才開始實作</div>
    </div>
    <div class="flex items-start space-x-2">
      <span class="bg-red-100 text-red-800 rounded-full w-5 h-5 flex items-center justify-center text-xs font-bold mt-0.5">4</span>
      <div><strong>禁止跳躍</strong>：絕不跳過分析階段直接寫代碼</div>
    </div>
  </div>
</div>

<div class="bg-blue-50 border-l-4 border-blue-500 p-4 rounded-r-lg">
  <h4 class="text-blue-800 font-bold text-lg mb-3 flex items-center">
    <carbon:rule class="w-5 h-5 mr-2" />
    最小化遷移原則
  </h4>
  <div class="space-y-2 text-blue-700 text-sm">
    <div>• 只遷移 Angular 中實際存在的功能和屬性</div>
    <div>• 不添加新的變體（variant）、配置選項或額外功能</div>
    <div>• 一對一直接轉換，保持相同的 API 設計</div>
  </div>
</div>

</div>

<!-- 全局樣式美化 -->
<style>
.slidev-layout h1,
.slidev-layout h2,
.slidev-layout h3 {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.slidev-layout {
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
}

/* 程式碼區塊美化 */
.slidev-layout pre {
  border-radius: 12px !important;
  box-shadow: 0 8px 32px 0 rgba(31, 38, 135, 0.37) !important;
  backdrop-filter: blur(4px) !important;
  border: 1px solid rgba(255, 255, 255, 0.18) !important;
}

/* 按鈕樣式 */
.slidev-layout .slidev-icon-btn {
  background: rgba(255, 255, 255, 0.1) !important;
  backdrop-filter: blur(10px) !important;
  border: 1px solid rgba(255, 255, 255, 0.2) !important;
  border-radius: 12px !important;
  transition: all 0.3s ease !important;
}

.slidev-layout .slidev-icon-btn:hover {
  background: rgba(255, 255, 255, 0.2) !important;
  transform: translateY(-2px) !important;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15) !important;
}
</style>

---

## 📝 框架遷移 - `instructions.md`

```sh {*|64-78|111-119|121-132|136-144|148-180|184|196-208}{maxHeight:'40vh'}
## 遷移流程

### 階段 1: 分析階段 📋

**重要：在開始任何實際遷移工作之前，必須先完成完整的分析**

當用戶要求遷移某個元件或功能時，請遵循以下步驟：

#### 1.1 深度分析 Angular 來源

- 🔍 搜尋所有相關檔案和元件
- 📝 分析元件的 @Input() 和 @Output() 屬性
- 🎨 檢查相關的 SCSS 樣式檔案
- 🔗 識別元件依賴關係和使用情況
- 📊 檢查服務、管道、指令等相關功能

#### 1.2 生成分析報告 MD

在開始遷移之前，**必須**創建一份詳細的分析報告，包含：

# [元件名稱] 遷移分析報告

## 一、Angular 來源分析

### 檔案結構

- 列出所有相關檔案路徑
- 標示主要元件、樣式、測試檔案

### 元件屬性分析

- @Input() 屬性清單及其型別
- @Output() 事件清單
- 內部方法和邏輯

### 樣式分析

- CSS 類別清單
- 變體和狀態
- 響應式設計規則

### 依賴關係

- 相關服務和注入
- 使用的管道和指令
- 子元件依賴

## 二、React 目標架構

### 元件分類

- 確定元件應屬於 atoms/molecules/organisms/templates
- 說明分類理由

### Props 介面設計

- 對應的 React Props 定義
- 型別轉換說明

### 檔案結構規劃

- 目標檔案路徑
- 元件組織方式

## 三、遷移複雜度評估

### 複雜度等級

- 🟢 簡單 / 🟡 中等 / 🔴 複雜

### 遷移挑戰

- 列出可能遇到的技術挑戰
- 特殊功能處理方案

### 時間預估

- 預估遷移所需時間

## 四、遷移計劃

### 分解任務

- 將遷移工作分解為具體步驟
- 優先級排序

### 測試策略

- 功能測試計劃
- 視覺回歸測試

## 五、風險評估

### 潛在問題

- 列出可能的技術風險
- 相容性問題

### 緩解措施

- 對每個風險的應對方案

#### 1.3 等待確認

- 📤 提交分析報告給用戶
- ⏳ 等待用戶確認是否繼續進行實際遷移
- 🔄 根據反饋調整計劃

## 專案概覽

### 來源專案 (store-web)

- **框架**: Angular 17
- **UI 庫**: Angular Material
- **樣式**: SCSS
- **狀態管理**: Angular Services
- **路由**: Angular Router
- **表單**: Angular Reactive Forms + Formly
- **HTTP 客戶端**: Angular HttpClient

### 目標專案 (frontend-mono)

- **框架**: Next.js 15 + React 19
- **UI 庫**: 自定義 UI 元件庫 (@repo/ui)
  - **建置工具**: TypeScript Compiler (tsc) - 不是 Vite
  - **測試工具**: vitest (僅用於測試)
  - **SVG 處理**: @svgr/webpack (僅在 Next.js apps 中配置)
- **樣式**: TailwindCSS
- **狀態管理**: React Context + Hooks
- **路由**: Next.js App Router
- **表單**: React Hook Form
- **HTTP 客戶端**: Fetch API / Axios

## 遷移策略

### 1. 逐步遷移方法

按照以下順序進行遷移：

1. **基礎設施** - 建立對應的 Next.js 專案結構
2. **共享元件** - 將 Angular 元件轉換為 React 元件
3. **頁面結構** - 遷移路由和頁面邏輯
4. **業務邏輯** - 轉換服務和狀態管理
5. **樣式系統** - 從 SCSS 遷移到 TailwindCSS

### 2. 檔案結構對應

#### Angular 到 React 對應表

Angular                          →  React (frontend-mono)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
src/app/                         →  apps/web/app/
├── shared/                      →  packages/ui/src/ + apps/web/lib/
│   ├── components/              →  packages/ui/src/components/
│   ├── service/                 →  apps/web/lib/services/
│   ├── models/                  →  apps/web/types/
│   ├── constants/               →  apps/web/lib/constants/
│   ├── utils/                   →  apps/web/lib/utils/
│   ├── pipes/                   →  apps/web/lib/utils/ (轉為函數)
│   ├── directives/              →  apps/web/lib/hooks/ (轉為 hooks)
│   ├── validators/              →  apps/web/lib/validation/
│   └── enum/                    →  apps/web/types/enums/
├── private-page/                →  apps/web/app/(protected)/
│   ├── api-manage/              →  apps/web/app/(protected)/api-manage/
│   ├── user-management/         →  apps/web/app/(protected)/user-management/
│   ├── business-management/     →  apps/web/app/(protected)/business-management/
│   ├── sales-management/        →  apps/web/app/(protected)/sales-management/
│   ├── sub-account-manage/      →  apps/web/app/(protected)/sub-account-manage/
│   ├── announcement/            →  apps/web/app/(protected)/announcement/
│   ├── side-menu/               →  packages/ui/src/components/organisms/
│   ├── service/                 →  apps/web/lib/services/
│   └── shared/                  →  apps/web/lib/
├── public-page/                 →  apps/web/app/(public)/
│   ├── change-password/         →  apps/web/app/(public)/change-password/
│   ├── page-not-found/          →  apps/web/app/not-found/
│   ├── common/                  →  apps/web/lib/
│   └── modules/                 →  apps/web/app/(public)/
├── app-routing.module.ts        →  apps/web/app/layout.tsx + 路由結構
├── app.module.ts                →  apps/web/app/layout.tsx
└── environments/                →  apps/web/env/

## 最佳實踐

1. **逐步遷移**：不要一次性遷移所有功能，按模組逐步進行
2. **保持功能等價**：確保遷移後的功能與原始 Angular 版本完全一致
3. **代碼復用**：盡量復用業務邏輯，專注於框架層面的轉換
4. **型別安全**：充分利用 TypeScript，確保型別安全
5. **測試覆蓋**：每完成一個模組的遷移都要補充測試
6. **性能考量**：利用 Next.js 的 SSR/SSG 特性優化性能
7. **無障礙性**：確保遷移後仍保持良好的無障礙性支援

### 遷移簡化原則

**重要**：在遷移過程中，請遵循以下簡化原則：

1. **強制分析先行**：

   - **絕對不允許**直接開始遷移工作
   - 必須先執行完整的分析階段
   - 必須生成詳細的分析報告
   - 等待用戶確認後才能開始實作

2. **保持最小化改動**：

   - 只遷移 Angular 中實際存在的功能和屬性
   - 不要添加 Angular 原始元件中沒有的新功能
   - 不要過度設計 Props 介面

3. **Props 對應原則**：

   - Angular `@Input()` → React Props（僅遷移實際使用的屬性）
   - Angular `@Output()` → React 回調函數（保持相同的事件名稱）
   - 不要添加額外的變體（variant）或配置選項

4. **樣式遷移原則**：

   - 直接將 SCSS 類別轉換為對應的 TailwindCSS 類別
   - 保持相同的視覺效果，不要改進設計
   - 不要添加新的樣式變體

5. **功能對等原則**：
   - 一個 Angular 元件對應一個 React 元件
   - 保持相同的 API 設計模式
   - 保持相同的使用方式
```

---

## 📋 框架遷移 - `migration-report.md`

`header-migration-analysis.md`

```ts {*|11-33|34-50|51-65|124-150|171-194|255-284}{maxHeight:'40vh'}
# Header 元件遷移分析報告

## 執行摘要

本報告深入分析了 Angular 專案中的 Header 相關元件，包括主要的導航 Header 和頁面標題 Header，評估其在新 React/Next.js 架構中的實現策略。

## 目前 Angular 架構分析

### 1. 主要 Header 元件結構

#### 1.1 CommonHeaderComponent (主導航 Header)
- **路徑**: `store-web/src/app/shared/layout/components/common-header/`
- **選擇器**: `app-common-header`
- **功能**: 主要網站導航、用戶登入狀態、手機側邊欄
- **複雜度**: **高** (465+ 行程式碼)

**核心功能分析**:
// 主要功能特性
- 用戶認證狀態管理 (登入/登出)
- 響應式導航選單 (桌面/手機版)
- 公告通知系統整合
- 側邊欄切換控制
- 滾動效果處理
- 特別企劃內容管理
- 多角色權限控制 (一般用戶/營管人員/技術人員)

**技術依賴**:

- Angular Router (NavigationEnd, RouterLinkActive)
- RxJS (distinctUntilChanged, filter, Subscription)
- 自定義服務 (UserInfoService, ModalService, HttpService)
- Cookie 管理 (ngx-cookie-service)
- 國際化 (Angular i18n)

#### 1.2 AnnouncementHeaderComponent (公告 Header)

- **路徑**: `store-web/src/app/private-page/announcement-header/`
- **選擇器**: `app-announcement-header`
- **功能**: 重要公告輪播顯示
- **複雜度**: **中** (70+ 行程式碼)

**核心功能分析**:

// 主要功能特性
- 公告列表 API 整合 (APIA80102C)
- Swiper 輪播組件整合
- 安全 HTML 渲染 (DomSanitizer)
- Modal 彈窗整合
- 用戶權限控制

#### 1.3 HeaderTitleComponent (頁面標題 Header)

- **路徑**: `store-web/src/app/private-page/shared/header-title/`
- **選擇器**: `app-header-title`
- **功能**: 頁面標題顯示、數據統計、篩選功能
- **複雜度**: **低** (15 行程式碼)

**核心功能分析**:

// 輸入屬性
@Input() title: string = '';        // 標題文字
@Input() data: any;                 // 數據列表 (用於計算總數)

// 輸出事件
@Output() showFilterAction = new EventEmitter<any>();  // 篩選按鈕事件

### 2. 版面配置架構

#### 2.1 WrapperLayoutComponent

<div class="b-body">
  <!-- 主導航 Header -->
  <app-common-header></app-common-header>

  <!-- 公告 Header (條件顯示) -->
  <ng-content select="app-announcement-header"></ng-content>

  <!-- 主要內容區域 -->
  <main class="b-main">
    <common-breadcrumbs></common-breadcrumbs>
    <ng-content></ng-content>
    <common-to-top></common-to-top>
  </main>

  <!-- Footer -->
  <common-footer></common-footer>
</div>

#### 2.2 私有頁面結構

<common-wrapper-layout>
  <app-announcement-header></app-announcement-header>
  <div class="main-container main-body">
    <app-side-menu></app-side-menu>
    <div class="main-box">
      <router-outlet></router-outlet>
    </div>
  </div>
</common-wrapper-layout>

### 3. 樣式架構分析

#### 3.1 CSS 變數系統

:root {
  --header-height: 70px; // 桌面版高度
  --dark-green: #2e7d32; // 主要品牌色
  --dark-black: #212121; // 主要文字色
  --field-red: #ffebee; // 公告背景色
}

@media (max-width: 520px) {
  :root {
    --header-height: 50px; // 手機版高度
  }
}

#### 3.2 響應式設計策略

- 桌面版: 水平導航 + 下拉選單
- 手機版: 漢堡選單 + 側邊欄
- 平板版: 適應性調整

## 遷移策略與建議

### 1. React/Next.js 架構設計

#### 1.1 Atomic Design 組件層級規劃

packages/ui/src/components/
├── atoms/
│   ├── Button/
│   ├── Icon/
│   ├── Badge/
│   └── Avatar/
├── molecules/
│   ├── NavItem/
│   ├── UserMenu/
│   ├── SearchBox/
│   └── AnnouncementBanner/
├── organisms/
│   ├── Header/
│   │   ├── MainHeader/
│   │   ├── AnnouncementHeader/
│   │   └── PageHeader/
│   └── Navigation/
└── templates/
    ├── LayoutWrapper/
    └── PrivateLayout/

#### 1.2 狀態管理架構

// 使用 Zustand 進行狀態管理
interface HeaderState {
  // 用戶狀態
  user: User | null;
  isLoggedIn: boolean;

  // UI 狀態
  isMobileMenuOpen: boolean;
  isSticky: boolean;

  // 公告狀態
  announcements: Announcement[];

  // 動作方法
  toggleMobileMenu: () => void;
  setUser: (user: User) => void;
  logout: () => void;
}

### 2. 優先級分類

#### 🔴 高優先級 (第一階段)

1. **MainHeader**: 主導航功能
   - 估算時間: 3-4 週
   - 依賴: 用戶認證系統、路由系統

2. **PageHeader**: 頁面標題組件
   - 估算時間: 1 週
   - 依賴: 無

#### 🟡 中優先級 (第二階段)

3. **AnnouncementHeader**: 公告橫幅
   - 估算時間: 2 週
   - 依賴: API 整合、輪播組件

#### 🟢 低優先級 (第三階段)

4. **進階功能**: 特別企劃、複雜權限控制
   - 估算時間: 2-3 週
   - 依賴: 完整業務邏輯

### 3. 技術實現建議

#### 3.1 主要技術棧選擇

{
  "核心框架": "React 18 + Next.js 14",
  "狀態管理": "Zustand",
  "樣式方案": "Tailwind CSS + CSS Modules",
  "動畫庫": "Framer Motion",
  "輪播組件": "Swiper",
  "Icon系統": "Lucide React",
  "國際化": "next-i18next"
}

#### 3.2 關鍵實現要點

**響應式設計**:

// 使用 React 自定義 Hook
const useResponsive = () => {
const [isMobile, setIsMobile] = useState(false);

useEffect(() => {
const checkDevice = () => {
setIsMobile(window.innerWidth < 768);
};

    checkDevice();
    window.addEventListener("resize", checkDevice);

    return () => window.removeEventListener("resize", checkDevice);

}, []);

return { isMobile };
};

**滾動效果處理**:

// 使用 Intersection Observer API
const useScrollEffect = () => {
const [isSticky, setIsSticky] = useState(false);

useEffect(() => {
const observer = new IntersectionObserver(
([entry]) => setIsSticky(!entry.isIntersecting),
{ threshold: 0 }
);

    const target = document.getElementById("scroll-trigger");
    if (target) observer.observe(target);

    return () => observer.disconnect();

}, []);

return { isSticky };
};

## 風險評估與對策

### 1. 技術風險

#### 🔴 高風險

1. **複雜狀態同步**: Angular 服務 → React 狀態管理
   - **對策**: 段階性遷移，保持 API 介面相容性

2. **權限控制邏輯**: 多角色複雜權限判斷
   - **對策**: 建立完整的權限管理 Hook 系統

#### 🟡 中風險

3. **響應式斷點差異**: CSS 媒體查詢不一致
   - **對策**: 統一設計系統，建立共用斷點變數

4. **動畫效果**: CSS 轉場與 Angular 動畫
   - **對策**: 使用 Framer Motion 重新實現

### 2. 業務風險

#### 🟡 中風險

1. **用戶體驗差異**: 操作流程改變
   - **對策**: 保持相同的使用者介面設計

2. **SEO 影響**: 服務端渲染設定
   - **對策**: 使用 Next.js SSR/SSG 功能

## 執行時程規劃

### Phase 1: 基礎架構 (2 週)

- [ ] 建立 Header 組件基礎架構
- [ ] 設定 Tailwind CSS 設計系統
- [ ] 實現響應式斷點系統
- [ ] 建立狀態管理架構

### Phase 2: 核心功能 (3 週)

- [ ] MainHeader 主導航實現
- [ ] 用戶認證狀態整合
- [ ] 手機版側邊欄功能
- [ ] PageHeader 標題組件

### Phase 3: 進階功能 (2 週)

- [ ] AnnouncementHeader 公告系統
- [ ] 滾動效果與動畫
- [ ] 權限控制邏輯
- [ ] 國際化支援

### Phase 4: 測試與優化 (1 週)

- [ ] 單元測試撰寫
- [ ] E2E 測試設定
- [ ] 效能優化
- [ ] 無障礙功能檢查

## 成功指標

### 1. 技術指標

- ✅ 組件測試覆蓋率 > 80%
- ✅ 效能分數 (Lighthouse) > 90
- ✅ 無障礙性評分 (a11y) > 95
- ✅ Bundle Size 比原始減少 20%

### 2. 使用者體驗指標

- ✅ 視覺設計一致性 100%
- ✅ 功能完整性 100%
- ✅ 響應速度提升 30%
- ✅ 跨瀏覽器相容性 100%

## 結論與建議

Header 組件遷移是整體專案遷移的關鍵第一步，建議採用**漸進式遷移策略**：

1. **先實現基礎架構**，確保新舊系統可以並存
2. **優先遷移高頻使用功能**，快速獲得用戶回饋
3. **保持 API 相容性**，降低後端配合成本
4. **建立完整測試覆蓋**，確保品質穩定

預估總工作量約 **8-10 週**，需要 1-2 名前端工程師全職投入。建議在開始前先完成設計系統和狀態管理架構的設計，確保後續開發順利進行。

```

---
class: "h-full"
---

# 🎨 Figma MCP Server

<div class="flex flex-col justify-between space-y-4">

### 🛠️ 支援的 IDE

<div class="grid grid-cols-2 gap-2">
  <div class="bg-blue-50 p-2 rounded-lg border border-blue-200">
    <div class="flex items-center space-x-2">
      <carbon:code class="w-4 h-4 text-blue-600" />
      <span class="text-xs font-semibold text-blue-800">VS Code</span>
    </div>
  </div>
  <div class="bg-purple-50 p-2 rounded-lg border border-purple-200">
    <div class="flex items-center space-x-2">
              <carbon:code class="w-4 h-4 text-purple-600" />
      <span class="text-xs font-semibold text-purple-800">Cursor</span>
    </div>
  </div>
  <div class="bg-emerald-50 p-2 rounded-lg border border-emerald-200">
    <div class="flex items-center space-x-2">
              <carbon:cloud class="w-4 h-4 text-emerald-600" />
      <span class="text-xs font-semibold text-emerald-800">WindSurf</span>
    </div>
  </div>
  <div class="bg-orange-50 p-2 rounded-lg border border-orange-200">
    <div class="flex items-center space-x-2">
      <carbon:watson-machine-learning class="w-4 h-4 text-orange-600" />
      <span class="text-xs font-semibold text-orange-800">Claude Code</span>
    </div>
  </div>
</div>

### ⚙️ 提供的功能

<div class="flex justify-between">
  <div class="space-y-3">
    <div class="flex items-center space-x-3">
      <code class="bg-gray-100 text-gray-800 px-2 py-1 rounded text-sm font-mono">get_code</code>
      <span class="text-sm">提取Figma設計並生成對應代碼</span>
    </div>
    <div class="flex items-center space-x-3">
      <code class="bg-gray-100 text-gray-800 px-2 py-1 rounded text-sm font-mono">get_variable_defs</code>
      <span class="text-sm">提取設計系統變量（顏色、字體、間距）</span>
    </div>
    <div class="flex items-center space-x-3">
      <code class="bg-gray-100 text-gray-800 px-2 py-1 rounded text-sm font-mono">get_code_connect_map</code>
      <span class="text-sm">建立設計與代碼組件的映射關係</span>
    </div>
    <div class="flex items-center space-x-3">
      <code class="bg-gray-100 text-gray-800 px-2 py-1 rounded text-sm font-mono">get_image</code>
      <span class="text-sm">提取圖片資源和圖標</span>
    </div>
    <div class="flex items-center space-x-3">
      <code class="bg-gray-100 text-gray-800 px-2 py-1 rounded text-sm font-mono">create_design_system_rules</code>
      <span class="text-sm">生成結構化設計系統規則文件</span>
    </div>
  </div>
  <a href="https://help.figma.com/hc/en-us/articles/32132100833559-Guide-to-the-Dev-Mode-MCP-Server" target="_blank" rel="noopener noreferrer" class="block w-fit h-fit">
    <img src="/public/images/Figma-MCP-Server-qr-code.png" alt="QR Code - 點擊開啟 Figma Plugin" class="w-32 h-32 cursor-pointer hover:opacity-80 transition-opacity" />
  </a>
</div>

</div>
---

# 💻 實際案例 - VS Code with Figma MCP Server

- VS Code MCP Server 被組織防火牆阻擋 😢

<img src="/public/images/MCP-policy.png" alt="VS Code Case Image" style="margin: auto;" />

---
layout: two-cols
class: "h-full"
---

# 🌊 實際案例 - WindSurf with Figma MCP

<div class="flex flex-col justify-between space-y-4">

### 🔧 技術規格

<div class="bg-gradient-to-r from-emerald-50 to-teal-50 p-3 rounded-lg border border-emerald-200">
  <div class="flex items-center space-x-2 mb-2">
    <carbon:watson-machine-learning class="w-5 h-5 text-emerald-600" />
    <span class="font-semibold text-emerald-800 text-sm">AI 模型</span>
  </div>
  <span class="bg-emerald-100 px-2 py-1 rounded text-xs font-mono">Gemini Pro 2.5, SWE-1</span>
</div>

### ⚠️ 主要問題

<div class="bg-red-50 border-l-4 border-red-500 p-3 rounded-r-lg">
  <div class="flex items-center space-x-2 mb-1">
    <carbon:warning-filled class="w-4 h-4 text-red-600" />
    <span class="font-semibold text-red-800 text-sm">嚴重幻想問題</span>
  </div>
  <div class="text-red-700 text-xs">
    生成代碼與設計差異很大
  </div>
</div>

</div>

::right::

<div class="h-full flex flex-col justify-center space-y-4">
  
  <div>
    <div class="text-center mb-2">
      <span class="bg-blue-100 text-blue-800 px-2 py-1 rounded-full text-xs font-medium">
        🎨 原始 Figma 設計
      </span>
    </div>
    <div class="bg-white p-1 rounded-lg shadow-sm border border-gray-200">
      <img src="/public/images/Figma-spec.png" alt="Figma 原始設計" class="rounded w-full max-h-40 object-contain" />
    </div>
  </div>

  <div v-click>
    <div class="text-center mb-2">
      <span class="bg-red-100 text-red-800 px-2 py-1 rounded-full text-xs font-medium">
        ⚠️ WindSurf 生成結果
      </span>
    </div>
    <div class="bg-white p-1 rounded-lg shadow-sm border border-red-200">
      <img src="/public/images/WindSurf-screenshot.png" alt="WindSurf 生成結果" class="rounded w-full max-h-40 object-contain" />
    </div>
  </div>
</div>

---
layout: two-cols
class: "h-full"
---

# 🎯 實際案例 - Cursor with Figma MCP

<div class="flex flex-col justify-between space-y-4">

### 🔧 技術規格

<div class="bg-gradient-to-r from-purple-50 to-indigo-50 p-3 rounded-lg border border-purple-200">
  <div class="flex items-center space-x-2 mb-2">
    <carbon:watson-machine-learning class="w-5 h-5 text-purple-600" />
    <span class="font-semibold text-purple-800 text-sm">AI 模型</span>
  </div>
  <span class="bg-purple-100 px-2 py-1 rounded text-xs font-mono">GPT-5</span>
</div>

### ✅ 表現評估

<div class="bg-green-50 border-l-4 border-green-500 p-3 rounded-r-lg">
  <div class="flex items-center space-x-2 mb-1">
    <carbon:checkmark-filled class="w-4 h-4 text-green-600" />
    <span class="font-semibold text-green-800 text-sm">優秀表現</span>
  </div>
  <div class="text-green-700 text-xs">
    文字與樣式高度還原，僅圖片需微調
  </div>
</div>
</div>

::right::

<div class="h-full flex flex-col justify-center space-y-4">
  
  <div>
    <div class="text-center mb-2">
      <span class="bg-blue-100 text-blue-800 px-2 py-1 rounded-full text-xs font-medium">
        🎨 原始 Figma 設計
      </span>
    </div>
    <div class="bg-white p-1 rounded-lg shadow-sm border border-gray-200">
      <img src="/public/images/Figma-spec.png" alt="Figma 原始設計" class="rounded w-full max-h-48 object-contain" />
    </div>
  </div>

  <div v-click>
    <div class="text-center mb-2">
      <span class="bg-green-100 text-green-800 px-2 py-1 rounded-full text-xs font-medium">
        ✅ Cursor 生成結果
      </span>
    </div>
    <div class="bg-white p-1 rounded-lg shadow-sm border border-green-200">
      <img src="/public/images/Cursor-screenshot.png" alt="Cursor 生成結果" class="rounded w-full max-h-48 object-contain" />
    </div>
  </div>
</div>

---
layout: two-cols
class: "h-full"
---

# 🎨 實際案例 - Figma Plugin

<div class="flex flex-col justify-between space-y-3">

### 🚀 工作流程

<div class="space-y-1">
  <div class="flex items-center space-x-2">
    <div class="w-5 h-5 bg-orange-100 text-orange-600 rounded-full flex items-center justify-center text-xs font-bold">1</div>
    <div class="text-xs">
      <span class="font-semibold">設計系統定義</span> → Figma 變量標準化
    </div>
  </div>
  
  <div class="flex items-center space-x-2">
    <div class="w-5 h-5 bg-blue-100 text-blue-600 rounded-full flex items-center justify-center text-xs font-bold">2</div>
    <div class="text-xs">
      <span class="font-semibold">Plugin 數據提取</span> → 結構化轉換
    </div>
  </div>
  
  <div class="flex items-center space-x-2">
    <div class="w-5 h-5 bg-green-100 text-green-600 rounded-full flex items-center justify-center text-xs font-bold">3</div>
    <div class="text-xs">
      <span class="font-semibold">AI IDE 代碼生成</span> → 精確還原
    </div>
  </div>
</div>

### 🏆 表現評估

<div class="bg-gradient-to-r from-green-50 to-emerald-50 p-2 rounded-lg border border-green-200">
  <div class="flex items-center space-x-2 mb-1">
    <carbon:trophy class="w-4 h-4 text-green-600" />
    <span class="font-semibold text-green-800 text-xs">最佳方案</span>
  </div>
  <div class="text-green-700 text-xs">
    幾乎完全符合，最準確實現
  </div>
</div>

<a href="https://instant.pxcode.io/page/07541ca7-ddc2-4908-bc83-069b5062ab4e" target="_blank" rel="noopener noreferrer" class="block w-fit">
  <img src="/public/images/Figma-plugin-qr-code.png" alt="QR Code - 點擊開啟 Figma Plugin" class="w-32 h-32 cursor-pointer hover:opacity-80 transition-opacity" />
</a>

</div>

::right::

<div class="h-full flex flex-col justify-center space-y-2">
  
  <div>
    <div class="text-center mb-1">
      <span class="bg-orange-100 text-orange-800 px-2 py-1 rounded-full text-xs font-medium">
        🔧 Figma Plugin: px code
      </span>
    </div>
    <div class="bg-white p-1 rounded-lg shadow-sm border border-orange-200">
      <img src="/public/images/Figma-plugin.png" alt="Figma Plugin 截圖" class="rounded w-full max-h-24 object-contain" />
    </div>
  </div>

  <div v-click>
    <div class="text-center mb-1">
      <span class="bg-blue-100 text-blue-800 px-2 py-1 rounded-full text-xs font-medium">
        🎨 原始設計
      </span>
    </div>
    <div class="bg-white p-1 rounded-lg shadow-sm border border-blue-200">
      <img src="/public/images/Figma-spec.png" alt="Figma 原始設計" class="rounded w-full max-h-24 object-contain" />
    </div>
  </div>

  <div v-click>
    <div class="text-center mb-1">
      <span class="bg-green-100 text-green-800 px-2 py-1 rounded-full text-xs font-medium">
        ✨ 生成結果
      </span>
    </div>
    <div class="bg-white p-1 rounded-lg shadow-sm border border-green-200">
      <img src="/public/images/Figma-plugin-screenshot.png" alt="Plugin 生成結果" class="rounded w-full max-h-24 object-contain" />
    </div>
  </div>

  <div v-click class="bg-amber-50 p-2 rounded-lg border border-amber-200">
    <div class="flex items-center space-x-1 mb-1">
      <carbon:star-filled class="w-3 h-3 text-amber-600" />
      <span class="font-semibold text-amber-800 text-xs">核心優勢</span>
    </div>
    <div class="text-xs text-amber-700">
      直接讀取設計數據，零誤差轉換
    </div>
  </div>

</div>

---
layout: default
class: "h-full"
---

## 🎯 Key Takeaways

<div class="grid grid-cols-2 gap-6 mt-6">

<div class="space-y-4">

<div class="bg-gradient-to-br from-purple-50 to-indigo-50 p-4 rounded-lg border border-purple-200">
  <div class="flex items-center mb-2">
    <carbon:checkmark-filled class="w-5 h-5 text-purple-600 mr-2" />
    <h3 class="text-purple-800 font-bold text-base">CaaS 遷移框架成功建立</h3>
  </div>
  <p class="text-purple-700 text-xs leading-relaxed">
    成功建立完整遷移框架，透過 AI 工具整合大幅提升開發效率
  </p>
</div>

<div class="bg-gradient-to-br from-blue-50 to-cyan-50 p-4 rounded-lg border border-blue-200">
  <div class="flex items-center mb-2">
    <carbon:watson-machine-learning class="w-5 h-5 text-blue-600 mr-2" />
    <h3 class="text-blue-800 font-bold text-base">AI 工具整合實戰經驗</h3>
  </div>
  <div class="space-y-1 text-xs">
    <div class="flex items-center space-x-2">
      <span class="w-1.5 h-1.5 bg-green-500 rounded-full"></span>
      <span class="text-blue-700"><strong>Cursor:</strong> 表現最佳，高度還原</span>
    </div>
    <div class="flex items-center space-x-2">
      <span class="w-1.5 h-1.5 bg-red-500 rounded-full"></span>
      <span class="text-blue-700"><strong>WindSurf:</strong> 嚴重幻想問題</span>
    </div>
    <div class="flex items-center space-x-2">
      <span class="w-1.5 h-1.5 bg-yellow-500 rounded-full"></span>
      <span class="text-blue-700"><strong>VS Code:</strong> 防火牆阻擋</span>
    </div>
  </div>
</div>

</div>

<div class="space-y-4">

<div class="bg-gradient-to-br from-emerald-50 to-teal-50 p-4 rounded-lg border border-emerald-200">
  <div class="flex items-center mb-2">
    <carbon:code class="w-5 h-5 text-emerald-600 mr-2" />
    <h3 class="text-emerald-800 font-bold text-base">關鍵技術收穫</h3>
  </div>
  <div class="grid grid-cols-3 gap-2 text-xs">
    <div class="text-center">
      <div class="bg-emerald-100 p-1 rounded mb-1">
        <carbon:api class="w-3 h-3 text-emerald-600 mx-auto" />
      </div>
      <span class="text-emerald-700 font-medium">MCP 協議</span>
    </div>
    <div class="text-center">
      <div class="bg-emerald-100 p-1 rounded mb-1">
        <carbon:color-palette class="w-3 h-3 text-emerald-600 mx-auto" />
      </div>
      <span class="text-emerald-700 font-medium">設計系統</span>
    </div>
    <div class="text-center">
      <div class="bg-emerald-100 p-1 rounded mb-1">
        <carbon:arrow-right class="w-3 h-3 text-emerald-600 mx-auto" />
      </div>
      <span class="text-emerald-700 font-medium">漸進遷移</span>
    </div>
  </div>
</div>

<div class="bg-gradient-to-br from-amber-50 to-orange-50 p-4 rounded-lg border border-amber-200">
  <div class="flex items-center mb-2">
    <carbon:tools class="w-5 h-5 text-amber-600 mr-2" />
    <h3 class="text-amber-800 font-bold text-base">實用工具與流程</h3>
  </div>
  <div class="space-y-1 text-xs">
    <div class="flex items-center space-x-2">
      <carbon:document class="w-3 h-3 text-amber-600" />
      <span class="text-amber-700">程式碼品質確保流程</span>
    </div>
    <div class="flex items-center space-x-2">
      <carbon:document-blank class="w-3 h-3 text-amber-600" />
      <span class="text-amber-700">指導文件系統</span>
    </div>
    <div class="flex items-center space-x-2">
      <carbon:chart-line-smooth class="w-3 h-3 text-amber-600" />
      <span class="text-amber-700">專案組織策略</span>
    </div>
  </div>
</div>

</div>

</div>

---
layout: center
class: text-center
---

## 📊 成果總結 & Q&A

<div class="space-y-8 mt-8">

<div class="grid grid-cols-2 gap-8">
  <div class="bg-gradient-to-br from-green-50 to-emerald-50 p-6 rounded-lg border border-green-200">
    <div class="flex items-center justify-center mb-4">
      <carbon:checkmark-filled class="w-8 h-8 text-green-600" />
    </div>
    <h3 class="text-green-800 font-bold text-lg mb-2">專案成果</h3>
    <p class="text-green-700 text-sm">
      成功建立 CaaS 遷移框架，透過 AI 工具整合大幅提升開發效率
    </p>
  </div>
  
  <div class="bg-gradient-to-br from-blue-50 to-indigo-50 p-6 rounded-lg border border-blue-200">
    <div class="flex items-center justify-center mb-4">
              <carbon:chart-line class="w-8 h-8 text-blue-600" />
    </div>
    <h3 class="text-blue-800 font-bold text-lg mb-2">技術收穫</h3>
    <p class="text-blue-700 text-sm">
      透過實戰經驗累積，深化了 MCP 協議與 AI 整合的技術能力
    </p>
  </div>
</div>

<div class="bg-yellow-50 p-6 rounded-lg border border-yellow-200 max-w-2xl mx-auto">
  <div class="flex items-center justify-center mb-4">
    <carbon:chat class="w-6 h-6 text-yellow-600 mr-2" />
    <span class="text-yellow-800 font-semibold text-lg">交流討論</span>
  </div>
  <p class="text-yellow-700 text-sm">
    歡迎針對 CaaS 遷移策略或 AI 工具整合進行深入討論
  </p>
</div>

</div>

---
layout: center
class: text-center
---

## 🙏 Thanks!

<div class="space-y-6 mt-12">

<div class="text-2xl font-bold bg-gradient-to-r from-blue-600 to-purple-600 bg-clip-text text-transparent">
  感謝您的參與
</div>

<div class="bg-gradient-to-r from-gray-50 to-blue-50 p-6 rounded-lg border border-gray-200 max-w-2xl mx-auto">
  <div class="flex items-center justify-center mb-4">
            <carbon:user-multiple class="w-8 h-8 text-blue-600" />
  </div>
  <p class="text-gray-700 text-lg">
    期待與各位在雲端架構與 AI 技術領域的持續合作與創新！
  </p>
</div>

<div class="grid grid-cols-3 gap-4 max-w-lg mx-auto mt-8">
  <div class="flex flex-col items-center space-y-2">
            <carbon:cloud class="w-6 h-6 text-blue-500" />
    <span class="text-xs text-gray-600">框架遷移</span>
  </div>
  <div class="flex flex-col items-center space-y-2">
    <carbon:watson-machine-learning class="w-6 h-6 text-purple-500" />
    <span class="text-xs text-gray-600">AI 驅動</span>
  </div>
  <div class="flex flex-col items-center space-y-2">
    <carbon:rocket class="w-6 h-6 text-green-500" />
    <span class="text-xs text-gray-600">效率提升</span>
  </div>
</div>

</div>
