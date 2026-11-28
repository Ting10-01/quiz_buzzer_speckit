# 課堂搶答系統（SpecKit 組）

## 系統簡介

老師從 Google Sheets 匯入填空式學習單（Guided Notes），學生以組為單位線上搶答，
老師依送出順序決定是否接受各組答案，第一個被接受的組別為搶答成功，
搶答結束後把成功的答案寫回原學習單的填空格。
系統在本機執行，以多個瀏覽器分頁模擬老師與各組學生。

本專案以 SpecKit 進行規格驅動開發，並導入 Diagram First Development。

## 畫面總覽

![畫面總覽（深色）](docs/images/ui-overview-dark.png)

淺色版本見 [`docs/images/ui-overview-light.png`](docs/images/ui-overview-light.png)。這張圖是開發前的 UI 設計稿，細節（例如倒數計時）和實作不完全相同，實際畫面以 spec 為準。每個畫面的 HTML 在 [`docs/design/`](docs/design/README.md)；頁面之間怎麼切換見 [`diagrams/001-screen-flow.png`](diagrams/001-screen-flow.png)。

## 快速開始

需要 Node.js 24（見 `.nvmrc`）與 npm。

1. 安裝套件（第一次執行）：

   ```bash
   npm install
   ```

2. 設定 Google：執行下列指令，依提示貼上四個值，會寫入 `server/.env`（密鑰輸入時不會顯示；直接按 Enter 保留原本的值）。值由本組另外提供，或依下方「Google 登入設定」自行建立。沒有設定也能啟動，但無法登入。

   ```bash
   npm run setup
   ```
3. 啟動伺服器與前端：

   ```bash
   npm start
   ```

4. 用瀏覽器開 <http://localhost:5173>，老師與各組學生各開一個分頁，操作方式見下方「使用流程」。按 Ctrl+C 停止。

同一台伺服器同一時間只有一位老師：任何人用 Google 登入都會取代前一位老師，前一位老師的分頁會顯示「老師登入已失效，請回首頁重新登入」。學生分頁不需要登入。

### 目前完成的範圍

001–006 六個子功能都已完成並合併到 `main`，所有按鈕都連到真正的伺服器與 Google，不再有「模擬模式」。模擬實作只留給自動化測試使用。

| 子功能 | 內容 | 狀態 |
| --- | --- | --- |
| 001 畫面與流程原型 | 老師端與學生端的所有頁面與流程 | 完成 |
| 002 老師登入 | 以 Google 登入，同時取得試算表授權 | 完成 |
| 003 匯入學習單 | 從 Google 雲端硬碟挑選學習單，解析題目與題組 | 完成 |
| 004 活動與階段同步 | 建立活動、學生選組加入、逐題開放與結束，所有分頁同步切換 | 完成；200 名學生的負載測試通過 |
| 005 搶答與判定 | 各組送出答案，老師依送出順序接受或不接受 | 完成；負載測試通過 |
| 006 結果與寫回 | 公布每題與全部結果，把搶答成功的答案寫回原學習單（寫回前先備份工作表） | 完成 |

### 測試

```bash
npm test                  # 前端與伺服器的單元、元件與整合測試
npm run test:e2e          # 瀏覽器端對端測試（第一次執行前先 npx playwright install chromium）
npm run typecheck         # shared、前端與伺服器的型別檢查
npm run lint              # 前端的 ESLint 檢查
npm run check:secrets     # 檢查 repo 中沒有誤加的金鑰
```

只跑其中一邊：`npm test -w frontend`、`npm run test:server`。

自動化測試以替身取代 Google，不需要 `.env`。

負載測試（各執行 20 次，結果記在 `specs/004-buzzer-session/load-test.md`、`specs/005-buzz-submission/load-test.md`）：

```bash
npm run test:load:activity -w server    # 200 名學生同時加入與階段同步
npm run test:load:submission -w server  # 200 名學生在 1 秒內送出 1,000 筆答案
```

## 使用流程

老師：

1. 首頁按「我是老師」，再按「用 Google 登入」。
2. 按「從 Google 雲端硬碟挑選」選擇學習單，確認辨識出的題目後，按「確認匯入，下一步」。
3. 在活動設定頁設定組數，按「建立活動」，等學生加入。開放第 1 題之前可以按「取消活動」。
4. 按「開放第 1 題」。各組送出後，依送出順序按「接受」或「不接受」。接受後這一題自動結束，並公布本題結果；也可以按「結束這一題」→「結束並公布結果」提前結束。
5. 按「開放第 N 題」繼續下一題。最後一題結束後，活動也跟著結束，畫面進入結果頁。
6. 在結果頁按「寫回 Google Sheets」，再按「寫回」。系統先確認學習單的版面和匯入時一樣，接著在同一份試算表建立備份工作表，最後才把搶答成功的答案寫進填空格。任何一步失敗都不會寫入。

學生：

1. 首頁按「我是學生」，選擇組別後按「加入第 N 組」。不需要登入，同一組可以有多位組員。
2. 等老師開放題目，畫面會自動切換到作答頁。填好答案後按「整組送出」。題組的所有小題一次送出，任一組員送出就代表全組，每組每題只能送出一次。
3. 一題結束後看本題結果；活動結束後看全部結果。

## 開發流程

每個子功能依 [`CLAUDE.md`](CLAUDE.md) 第 2 節的步驟開發：specify（同時畫三張圖）→ clarify → plan → tasks → analyze → implement → 圖表一致性驗證。前一步的通過條件成立後，才進入下一步。最高原則見 [`.specify/memory/constitution.md`](.specify/memory/constitution.md)。

每個子功能的產出：

| 位置 | 內容 |
| --- | --- |
| `specs/NNN-*/spec.md` | 需求與驗收準則，每條都能追溯到 `docs/assignment.md` |
| `diagrams/NNN-component`、`NNN-class`、`NNN-sequence`（`.puml` 與 `.png`） | 組件圖、類別圖、時序圖，是 plan 與實作的藍圖 |
| `specs/NNN-*/plan.md`、`research.md`、`data-model.md`、`contracts/` | 技術選型與設計 |
| `specs/NNN-*/tasks.md` | 實作任務與順序 |
| `specs/NNN-*/analyze-report.md` | spec、plan、tasks 的一致性分析 |
| `specs/NNN-*/diagram-verification.md` | 程式碼與三張圖的比對結果 |
| `specs/NNN-*/manual-verification.md` | 人工驗證紀錄 |

分支、commit 與 PR 規則見 [`CONTRIBUTING.md`](CONTRIBUTING.md)。

## Repo 內容

| 路徑 | 用途 |
| --- | --- |
| `frontend/` | 前端（React + Vite），老師與學生的所有頁面 |
| `server/` | 伺服器（Fastify + Socket.IO）：Google 登入、匯入、活動與階段同步、搶答判定、結果與寫回 |
| `shared/` | 前端與伺服器共用的資料型別 |
| `specs/`、`diagrams/` | 001–006 各子功能的規格、設計、任務、分析報告、圖表一致性驗證與人工驗證紀錄，以及 PlantUML 圖與 PNG |
| `scripts/` | `npm run setup`、`npm start`、`npm run check:secrets` 使用的腳本 |
| `.specify/` | SpecKit 設定與範本；專案憲法在 `memory/constitution.md` |
| `.claude/` | Claude Code 的 SpecKit 指令、commit 檢查 skill 與專案共用設定 |
| `docs/assignment.md` | 作業說明中與系統相關段落的原文摘錄，以及助教補充的原文 |
| `docs/templates/` | 助教提供的 Guided Notes 範本樣本，供規格分析使用 |
| `docs/feature-split.md` | 子功能拆分：各子功能涵蓋的需求、分支名稱與跨子功能的分工 |
| `docs/design/`、`docs/images/` | UI 設計稿（每個畫面一個 HTML，深色與淺色）與總覽圖 |
| `docs/privacy-policy.md` | Google 登入用的隱私權政策 |
| `CONTRIBUTING.md` | Git 協作規範 |
| `CLAUDE.md` | Claude Code 的工作規則：規則來源、功能開發流程、停止條件 |

## Google 登入設定

老師以 Google 帳號登入，同一次登入取得讀寫老師挑選的試算表的授權（`drive.file`）。執行系統的人需先在 Google Cloud 完成下列設定（只需做一次）：

1. 在 Google Cloud 建立專案，啟用 **Google Sheets API**、**Google Drive API**、**Google Picker API**。
2. OAuth 同意畫面：類型「外部」；範圍加入 `openid`、`email`、`.../auth/drive.file`。狀態為「測試」時，只有加入測試使用者的 Google 帳號能登入；發布為「正式版」後任何 Google 帳號都能登入（這三個範圍都不屬於需要 Google 審查的範圍）。
3. 憑證 → 建立 OAuth 用戶端 ID，類型「網頁應用程式」，**已授權的 JavaScript 來源**填 `http://localhost:5173`（不需要重新導向 URI）。
4. 憑證 → 建立 API 金鑰，限制為「Google Picker API」、網站來源 `http://localhost:5173/*`。
5. 專案編號（數字）就是 `GOOGLE_APP_ID`。
6. 在伺服器的環境變數設定下列名稱（可寫在 `server/.env`，已被 `.gitignore` 排除；格式見 `server/.env.example`）：

   | 變數 | 內容 |
   | --- | --- |
   | `GOOGLE_CLIENT_ID` | 第 3 步的用戶端 ID |
   | `GOOGLE_CLIENT_SECRET` | 第 3 步的用戶端密鑰 |
   | `GOOGLE_API_KEY` | 第 4 步的 API 金鑰 |
   | `GOOGLE_APP_ID` | 第 5 步的專案編號 |
   | `PORT`（可省略） | 伺服器埠，預設 3000 |

不要把任何值寫進 repo、文件或對話。缺少任一個 Google 變數時伺服器仍會啟動，log 會列出缺少的變數名稱，登入頁則顯示「伺服器尚未設定 Google 登入，請參考 README 設定環境變數」。
