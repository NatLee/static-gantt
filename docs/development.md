[回到 README](../README.md)

# 開發

## 運作方式

整個程式都在瀏覽器裡跑：狀態放在一個 reducer，畫面和排程都從它算出來，再由自動儲存寫進 localStorage。

```mermaid
flowchart LR
    UI["圖形模式<br/>拖曳 · 鍵盤 · 對話框"] -- actions --> R["ganttReducer<br/>+ 復原/重做"]
    R --> S[("專案狀態<br/>任務 · 里程碑")]
    S --> SCH["computeSchedule<br/>拓撲排序 · 工作日 · 關鍵路徑"]
    SCH --> UI
    S -- generateMermaid --> MM["Mermaid 模式<br/>CodeMirror + 預覽"]
    MM -- "parseMermaid + applyMermaid" --> S
    S -- "自動儲存（400 ms）" --> LS[("localStorage<br/>gantt-app-v1")]
    LS -- 開啟時載入 --> S
    S --> EX["匯出<br/>PNG · Excel · JSON · SVG · .mmd"]
```

- 日期以「日曆日」為單位，在任何時區都是同一天；「今天」用你電腦的日期。
- 排程依相依關係的拓撲順序計算，任務多、順序亂都排得出來；前置任務不存在或互相循環的任務不會畫出來。
- 存在瀏覽器的資料格式（版本 1）沒有變過，舊版存的專案和備份檔都能直接開。

## 本機開發

需要 Node.js 24（見 `.nvmrc`；22.12 以上也可以）。

```bash
npm ci
npm run dev        # http://localhost:3000
```

其他指令：

```bash
npm run lint       # ESLint（含 React Compiler 規則）
npm run typecheck  # TypeScript 型別檢查
npm test           # 單元測試（Vitest）：排程、相依、Mermaid 轉換、存檔格式、時區
npm run build      # 靜態輸出到 ./out

# 瀏覽器冒煙測試（Playwright）：先用 GitHub Pages 的路徑 build，再測
NEXT_PUBLIC_BASE_PATH=/static-gantt npm run build
npx playwright install chromium   # 第一次才需要
NEXT_PUBLIC_BASE_PATH=/static-gantt npm run test:e2e
```

在 Windows 的 Git Bash 執行時，路徑開頭的 `/` 會被自動轉換，要先 `export MSYS_NO_PATHCONV=1`。

## 部署到 GitHub Pages

`.github/workflows/deploy.yml` 會在推到 `main` 時先跑完整的檢查（lint、型別、單元測試、build、冒煙測試），全部通過才 build 並部署。Pull request 也會跑同一套檢查（`.github/workflows/ci.yml`）。

第一次部署要到 repo 的 **Settings → Pages → Source** 選 **GitHub Actions**。`NEXT_PUBLIC_BASE_PATH` 由 workflow 依 repo 名稱帶入，本機開發不用設定。

## 專案結構

```
src/
├── app/             # Next.js App Router、全域樣式
├── components/
│   ├── Gantt/       # 圖表：任務條、列表、相依線、里程碑、右鍵選單
│   ├── Dialogs/     # 共用的 Dialog 外框，以及新增、專案清單、快捷鍵等對話框
│   ├── Editor/      # 任務編輯面板
│   ├── Header/      # 選單列和工具列
│   └── Mermaid/     # Mermaid 編輯器和預覽
├── data/            # 範例專案
├── hooks/           # reducer（useGanttState）、自動儲存、拖曳、鍵盤
├── i18n/            # 四種語言的字典（en 是基準）
├── lib/             # 排程、日期、相依、Mermaid 轉換、存檔、匯出
└── types/           # 共用型別
e2e/                 # Playwright 冒煙測試和靜態伺服器
docs/images/         # README 圖片和封面（cover.html 是封面的原始檔）
```
