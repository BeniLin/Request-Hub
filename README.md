# 需求工作區

用 Claude 討論需求、建立 Jira 單，以及協助人工審查的共用工作區。所有人使用同一套規則（Skill）與連線設定，讓產出的需求格式一致。

完整流程說明見 [`docs/workflow.md`](docs/workflow.md)。

---

## 使用者：第一次設定

**需要準備**

- 公司 Claude 組織帳號，並安裝 Claude Desktop
- 能存取各專案 repo 的 GitHub 帳號
- Jira Cloud 帳號

**步驟**

1. clone 這個 repo
2. Windows：雙擊根目錄的 `setup.cmd`；Mac / Linux：執行 `bash scripts/setup.sh`
   - 會自動安裝需要的工具，並開啟瀏覽器登入 GitHub
   - 最後會檢查每個專案是否讀得到，有紅色訊息請通知管理員
3. 開啟 Claude Desktop → **Code** 分頁 → 選擇這個資料夾 → 信任資料夾
4. 輸入 `/mcp`，選擇 `jira`，用瀏覽器登入 Atlassian 帳號

完成。整個過程不需要複製或貼上任何金鑰。

## 使用者：日常使用

直接用一般的話描述你要做的事：

| 你想做的事 | 可以這樣說 |
|---|---|
| 討論新需求 | 「我想討論一個 SHOP 的新需求」 |
| 處理 AI 卡住的單 | 「看一下待人工處理的單」 |
| 審查規格 | 「幫我審 SHOP-123 的規格」 |
| Code Review | 「幫我看待審查的單」 |
| 上版核准 | 「看一下準備上版的單」 |
| 查現有規則 | 「SHOP 現在的會員折扣規則是什麼？」 |

**注意**

- 每次開啟時會自動更新工作區規則。若出現「自動更新失敗」，請手動執行 `git pull`
- 建單、轉換狀態前，Claude 會先讓你預覽，系統也會再跳一次確認視窗，請看清楚再按
- 這個工作區不會修改任何專案的程式碼或文件

---

## 管理員：初次建置

### 1. GitHub

- 建立這個 repo，成員設定為 **Read** 權限（或允許發 PR、只有管理員能 merge）
- 確認 `.gitattributes` 有一起 commit，否則 Windows 上的 `.sh` 腳本會因換行格式錯誤而無法執行

### 2. 填入專案資訊

雙擊根目錄的 `add-project.cmd`，依問答輸入專案資訊，會自動寫入：

- `projects/registry.csv`：專案清單（Key、repo、分支、可讀取的資料夾、Jira 專案 Key、元件）。一個 Jira 專案有多個系統（各自一個 repo）時，每個系統各一行，Key 用系統代號（例如 `ABC_POS`），`jira_key` 填共用的 Jira 專案 Key，`component` 填系統的元件
- `projects/<KEY>.md`：專案說明（簡介、領域名詞、Jira 設定、審查人等）

工具會自動偵測 repo 的主分支、檢查是否有 `INDEX.md`，第一次執行時也會詢問是否刪除範本內建的 `SHOP` 範例。

也可以手動編輯：`registry.csv` 請用記事本或 VS Code 開啟，**不要用 Excel**，`.md` 可參考 `projects/_TEMPLATE.md`。

### 3. 各專案 repo：規格初始化

每個專案第一次接上流程時，需要建立 `specs/INDEX.md`。專案很大或沒有文件時，使用 `spec-init` skill 協助：

1. 雙擊 `install-admin-skills.cmd`，把 skill 安裝到個人的 Claude 設定（只需做一次），然後重新開啟 Claude Desktop
2. 在 Claude Desktop 的 Code 分頁**打開專案 repo**（不是這個工作區）
3. 輸入「初始化規格」
4. Claude 會依序：盤點 repo → 請你確認功能領域與處理範圍 → 建立索引 → （選擇性）逐個領域從程式碼反推現況規格 → 推送分支並開 PR

處理範圍有兩種：

- **只建索引**：快速完成，沒有文件的功能會列在「尚未文件化」
- **索引 + 反推現況規格**：從程式碼整理出目前的行為，建議只挑修改最頻繁的幾個領域

大型專案可以分多次進行，進度記錄在 `specs/.init-progress.md`，下次輸入「初始化規格」會自動接續。反推出來的規格會標示「現況反推，待確認」，請熟悉該功能的人確認後移除標記。

專案文件不多的話，也可以直接參考 `docs/spec-index-template.md` 手寫。

另外，分支命名規則為 `feature/<單號>`（審查 Skill 依此找分支）。

### 4. Jira

- 五個專案共用同一個 Workflow Scheme，狀態名稱與 `docs/workflow.md` 一致
- **Workflow 的初始狀態必須是「待撰寫規格」**，因為建單後不會轉換狀態
- 建立自訂欄位「處理中」與「退回次數」，把欄位 ID 填進各專案的 `projects/<KEY>.md`
- 確認 Atlassian 組織已允許 Rovo MCP 連線

### 5. 確認 Jira MCP 的工具名稱

`.claude/settings.json` 中預先允許的 Jira 查詢工具名稱，是依 Atlassian MCP 常見的命名填入，**請實際確認**：

1. 自己先完成使用者設定
2. 在 Claude Code 輸入 `/mcp` → 選 `jira` → 查看工具清單
3. 把**唯讀**的工具（搜尋、讀取單子、查詢轉換）名稱填入 `permissions.allow`，格式為 `mcp__jira__<工具名稱>`
4. **不要**把建立、修改、轉換狀態類的工具加進 allow，讓它們每次都跳出確認，這是人工確認的最後一道防線

### 6. n8n 格式檢查（步驟 3 開頭）

建議 n8n 在步驟 3 撈到 A 的單子時，先檢查描述中以下段落存在且不為空，缺漏則寫備註並通知建單人：

- `## 背景與目的`
- `## 驗收條件`（至少一條 `AC-`）
- `## 不做的範圍`

模板見 `.claude/skills/jira-ticket/templates/story.md`。

---

## 管理員：日常維護

**新增專案**：執行 `add-project.cmd`，並在該專案 repo 建立 `specs/INDEX.md`，最後 commit 並推上去。

**修改專案設定**：小修改直接編輯 `projects/<KEY>.md`；要改 repo、分支等基本資訊，重新執行 `add-project.cmd` 輸入同一個 Key（注意：會整份覆蓋 `.md`，原本手動補充的內容需重新輸入）。

**修改 Skill**：直接修改 `.claude/skills/` 下的檔案並 commit，成員下次開啟時會自動更新。

**調整 Skill 的建議做法**：上線初期定期檢視大家開出來的單子，留意 AI 常漏問的項目、格式不一致的地方，回頭修改 `requirement-elicitation/checklist.md` 或模板。

## 檔案結構

```
.
├── CLAUDE.md                  每次對話都會載入的規則
├── README.md
├── setup.cmd                  Windows 初始設定（雙擊執行）
├── add-project.cmd            新增／更新專案設定（雙擊執行）
├── install-admin-skills.cmd   安裝管理員用的 skill 到個人設定
├── admin-skills/
│   └── spec-init/             規格初始化（在專案 repo 中使用）
├── automation-skills/         由 Routine 自動執行的 skill（不是給對話用的）
│   ├── README.md              Routine 設定方式
│   ├── jira-spec-writer/      步驟 3：撰寫規格（A → B）
│   ├── jira-test-writer/      步驟 5：撰寫測試（T → C）
│   ├── jira-implementer/      步驟 6：實作（C → E）
│   └── jira-changelog-writer/ 步驟 10：撰寫 ChangeLog（G → H）
├── .mcp.json                  Jira MCP 連線設定
├── .claude/
│   ├── settings.json          權限、自動更新
│   └── skills/
│       ├── requirement-elicitation/   需求訪談
│       ├── spec-lookup/               讀取專案規格
│       ├── requirement-split/         需求拆分
│       ├── jira-ticket/               建立 Jira 單
│       ├── ticket-followup/           處理 D 狀態與補充需求
│       └── review-assist/             協助 B、F、H 關卡審查
├── docs/
│   ├── workflow.md            完整流程說明
│   └── spec-index-template.md 各專案 INDEX.md 範本
├── projects/
│   ├── registry.csv           專案清單
│   ├── _TEMPLATE.md           專案資訊範本
│   └── SHOP.md                範例
└── scripts/
    ├── read-spec.sh           唯讀：讀取專案文件
    ├── read-pr.sh             唯讀：讀取 PR 資訊
    ├── setup.ps1              Windows 設定腳本
    ├── add-project.ps1        新增專案工具
    └── setup.sh               Mac / Linux 設定腳本
```
