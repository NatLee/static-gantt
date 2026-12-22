<p align="center">
  <img src="docs/images/cover.png" alt="static-gantt：在瀏覽器裡排專案時程，拖一拖或寫成 Mermaid" width="100%">
</p>

# static-gantt

[![Deploy to GitHub Pages](https://github.com/NatLee/static-gantt/actions/workflows/deploy.yml/badge.svg)](https://github.com/NatLee/static-gantt/actions/workflows/deploy.yml)
[![Live demo](https://img.shields.io/badge/demo-natlee.github.io%2Fstatic--gantt-6366f1)](https://natlee.github.io/static-gantt/)
![Next.js 16](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs)
![React 19](https://img.shields.io/badge/React-19-61dafb?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-6-3178c6?logo=typescript&logoColor=white)

**Gantt Studio** 是純前端的甘特圖編輯器。在圖上拖曳任務排時程、拉線建立相依關係，程式會自動排出日期並標出關鍵路徑。同一份計畫可以切到 Mermaid 文字模式編輯，兩邊雙向同步。沒有後端，也不用登入：專案只存在你自己的瀏覽器裡，可以匯出 PNG、Excel 和 JSON。

**線上使用：<https://natlee.github.io/static-gantt/>**

> **English summary.** Gantt Studio is a browser-only Gantt chart editor. Drag tasks to schedule them, draw dependencies, and let it work out the dates and the critical path; switch to Mermaid text mode to edit the same plan as text, with two-way sync. There is no backend: projects stay in your browser's localStorage and export to PNG, Excel or JSON. The UI speaks English, 繁體中文, 简体中文 and 日本語, and every part of the chart works from the keyboard.

<p align="center">
  <img src="docs/images/demo.gif" alt="拖曳任務條改日期，再用鍵盤的方向鍵微調" width="840">
</p>

## 功能

- **拖一拖就排好**：左右拖改日期，拉右緣改工期，從任務條拉線建立相依關係。
- **自動排程**：前置任務一動，後面的日期跟著算，並標出關鍵路徑和浮時。
- **圖形和文字雙向同步**：同一份計畫可以切到 Mermaid 文字模式編輯，切回來不會遺失欄位。
- **基準線**：拍下目前的計畫，之後看得出每個任務早了或晚了幾天。
- **帶得走**：匯出 PNG、Excel、JSON、SVG 和 .mmd，專案備份後可以在別台電腦匯入。
- **鍵盤可以完整操作**，介面有四種語言，深色和淺色主題都有。

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/screenshot-dark.png" alt="圖形模式（深色）：任務、相依線、里程碑和今天的位置" width="100%">
      <br><b>圖形模式</b><br>任務、相依線、里程碑和今天的位置
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/screenshot-light-editor.png" alt="淺色主題，右側打開任務編輯面板" width="100%">
      <br><b>編輯任務</b><br>淺色主題，右側打開編輯面板
    </td>
  </tr>
</table>

## 快速上手

1. 打開 <https://natlee.github.io/static-gantt/>，第一次會載入一份範例專案。
2. 點任務條打開編輯面板；拖曳任務條改日期；從任務條右端的圓點拉線到另一個任務，建立相依關係。
3. 右上角切到 **Mermaid**，就能用文字編輯同一份計畫。

想在自己的電腦跑，需要 Node.js 22.12 以上，啟動後打開 <http://localhost:3000>：

```bash
git clone https://github.com/NatLee/static-gantt.git
cd static-gantt
npm ci
npm run dev
```

## 文件

| 文件 | 內容 |
|---|---|
| [使用說明](docs/usage.md) | 完整功能、換電腦時怎麼搬專案、快捷鍵、Mermaid 語法範例 |
| [開發](docs/development.md) | 運作方式、檢查指令、部署到 GitHub Pages、專案結構 |

## 授權

MIT，見 [LICENSE](LICENSE)。
