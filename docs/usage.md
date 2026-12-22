[回到 README](../README.md)

# static-gantt 使用說明

## 功能

- **兩種編輯方式**：圖形模式直接拖曳；Mermaid 模式用文字編輯並即時預覽。切換模式時，Mermaid 寫不出來的欄位（進度、顏色、負責人、標籤、說明）會照任務 ID 保留。
- **三層結構**：大階段（`Phase 1`）→ 子階段（`Discovery`）→ 任務，可以個別或全部折疊，也可以只看某個大階段。
- **拖曳**：左右拖改開始日，上下拖到別的子階段，拉右緣改工期；左側列表可以拖曳重排大階段、子階段和任務。
- **相依關係**：從任務條兩端的圓點拉線到另一個任務。會形成循環的連線會變紅並拒絕；點相依線可以刪除。
- **自動排程**：有前置任務的任務，在最晚的前置任務結束後開始；可以切成「只算工作日」跳過週末。
- **關鍵路徑和浮時**：關鍵任務有紅框，提示框會顯示每個任務還能延後幾天。
- **基準線**：拍下目前的計畫，之後每個任務條後面會顯示原計畫的位置，提示早了或晚了幾天。
- **其他**：里程碑、同一人工作重疊的警示、搜尋（`Ctrl+F`）、復原與重做（50 步）、深色和淺色主題、四種語言。
- **多專案和自動儲存**：新增、複製、改名、刪除專案；每次修改都自動存到瀏覽器。可以下載單一專案或全部備份成 JSON，之後再匯入。
- **匯出**：整張圖 PNG、Excel（.xlsx）、專案 JSON；Mermaid 模式另外可以匯出 SVG、PNG 和 .mmd 檔。

<p align="center">
  <img src="images/screenshot-dark.png" alt="圖形模式（深色）：任務、相依線、里程碑和今天的位置" width="49%">
  <img src="images/screenshot-light-editor.png" alt="淺色主題，右側打開任務編輯面板" width="49%">
</p>

## 快速上手

1. 打開 <https://natlee.github.io/static-gantt/>，第一次會載入一份範例專案。
2. 點任務條打開編輯面板；拖曳任務條改日期；從任務條右端的圓點拉線到另一個任務，建立相依關係。
3. 要開新專案，用「檔案 → 新增（空白）」或「從範本新增」。
4. 右上角切到 **Mermaid**，就能用文字編輯同一份計畫；切回 **視覺化** 時會套用修改。
5. 「匯出」選單可以下載 PNG、Excel 或專案 JSON。要換電腦時，用「檔案 → 下載備份（全部）」，再到新電腦「匯入 JSON…」。匯入完整備份會取代這個瀏覽器裡的所有專案，匯入前會先問你。

## 鍵盤操作

按 `?` 可以在程式裡看到這張表。

| 按鍵 | 動作 |
|---|---|
| `?` | 顯示快捷鍵表 |
| `Esc` | 關閉對話框、面板或選單 |
| `Ctrl`/`⌘` + `Z` | 復原 |
| `Ctrl`/`⌘` + `Shift` + `Z`、`Ctrl`/`⌘` + `Y` | 重做 |
| `Ctrl`/`⌘` + `F` | 搜尋任務 |
| `T` | 捲到今天 |
| `+` / `-` | 放大 / 縮小時間軸 |
| `Tab` | 在任務條、列表和按鈕之間移動 |
| 任務條上 `Enter` | 打開任務編輯 |
| 任務條上 `←` / `→` | 提早 / 延後一天（和拖曳一樣，會改成固定開始日） |
| 任務條上 `Shift` + `←` / `→` | 工期減少 / 增加一天 |
| 任務條或列表上 `Shift` + `F10`（或選單鍵） | 打開右鍵選單 |
| 選單裡 `↑` / `↓` / `Home` / `End` | 移動選項 |
| Mermaid 編輯器 `Ctrl`/`⌘` + `Shift` + `S` / `T` / `M` / `F` | 插入區段 / 任務 / 里程碑、對齊格式 |

## Mermaid 文字模式

Mermaid 模式用的是 [Mermaid 甘特圖語法](https://mermaid.js.org/syntax/gantt.html)。每個 `section` 是一個子階段；名稱用 `Phase N 子階段` 的形式時，會歸到第 N 個大階段底下，其他名稱會放在「Other」底下。下面這段可以直接貼進 Mermaid 模式（GitHub 也會把它畫成圖）：

```mermaid
gantt
    title Website relaunch
    dateFormat YYYY-MM-DD
    axisFormat %m/%d

    section Phase 1 Discovery
    Customer interviews     :crit, done, d1, 2026-03-02, 5d
    Findings report         :active, d2, after d1, 3d
    section Phase 2 Build
    Design system           :b1, after d2, 2w
    Content migration       :b2, after d2, 6d
    Launch checklist        :crit, b3, after b1 b2, 2d
    section Milestones
    Go live                 :milestone, m1, 2026-04-06, 0d
```

- 每行是 `名稱 :標記, ID, 開始日或 after 前置ID, 工期`。工期用 `d`（天）或 `w`（週）。
- 標記可以是 `crit`（關鍵）、`done`（已完成）、`active`（進行中），可以省略。
- `after b1 b2` 表示等 `b1` 和 `b2` 都結束才開始，可以列很多個。
- `milestone` 加上日期的那一行會變成時間軸上的里程碑。

切回圖形模式時，進度、顏色、負責人、標籤和說明這些 Mermaid 沒有語法的欄位，會照任務 ID 保留；里程碑的顏色照里程碑 ID 保留。

![Mermaid 模式：左邊是文字，右邊是即時預覽](images/screenshot-mermaid.png)
