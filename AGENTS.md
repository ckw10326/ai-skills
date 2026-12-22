# AGENTS.md — 跨模型 AI 技能庫管理與同步規範

本檔案為 `ckw10326/ai-skills`（https://github.com/ckw10326/ai-skills）的 AI 行為準則。任何讀取或連接本專案的 AI 助手（包含但不限於 GPT / Codex、Claude、Gemini / Antigravity、Grok、Muse）在執行、新增、修改或比對 Skill 時，均須遵守以下規範。

---

## 1. 專案定位（Single Source of Truth）

- 本倉庫為使用者所有**個人自訂 AI Skill 的唯一中央真實來源（Single Source of Truth）**。
- 本倉庫純粹存放供 AI 讀取執行的技能定義檔，並非網站專案，不啟用 GitHub Pages。
- 當使用者在任何 AI 平台新增或修改個人 Skill 時，最終都應同步歸檔回本倉庫，避免技能散落於單一平台的私有設定中。

---

## 2. 目錄結構與檔案放置規則

所有技能在倉庫中的放置位置必須嚴格一致，不得隨意變更層級或命名：

```text
ai-skills/
├── AGENTS.md                         # 跨模型 AI 管理與同步規範（本檔案）
├── README.md                         # 人類可讀的技能總數與目錄索引表
└── <skill-name>/                     # 每個技能獨立一個同名資料夾（kebab-case）
    ├── SKILL.md                      # 技能主檔（必須為全大寫 SKILL.md）
    ├── scripts/                      # （選用）該技能專屬的輔助腳本
    ├── references/                   # （選用）該技能專屬的參考文件或知識檔
    └── assets/                       # （選用）該技能專屬的範本或靜態素材
```

### 放置與命名鐵律
1. **一技能一資料夾**：所有技能一律放在根目錄下的 `<skill-name>/SKILL.md`，不得直接把技能 `.md` 檔丟在根目錄，也不得將附屬檔案散落於技能資料夾之外。
2. **`skill-name` 命名格式**：
   - 一律採用 `kebab-case`（全小寫英文字母加連字號 `-`，例如 `analyze-company-for-beginners`），長度 64 字元以內，建議以動詞開頭。
   - **資料夾名稱必須與 `SKILL.md` YAML Frontmatter 內的 `name` 欄位完全一致**。
3. **同步更新 `README.md`**：
   - 每當新增、刪除、改名或調整技能的核心說明時，**必須同步更新根目錄 `README.md`**：
     1. 更新檔案上方的技能總數（確保所有標示數量的地方一致）。
     2. 在 `## Skills 目錄` 表格中（四欄格式：`中文顯示名稱 | 英文資料夾名（slug） | 說明 | 檔案`），依 **英文資料夾名（`skill-name`）英文字母順序（A–Z）** 插入、更新或移除對應列。

---

## 3. `SKILL.md` 撰寫與跨模型相容規範

### YAML Frontmatter 標準格式
每個 `SKILL.md` 開頭必須包含以 `---` 包夾的合法 YAML：

```yaml
---
name: example-skill-name
description: "以第三人稱說明此技能做什麼、產出什麼。Use when 使用者說「觸發詞A」「觸發詞B」或提出相關需求時。不要用在〇〇情境（那是「另一技能」的範圍）。"
updated: 2026-12-22
requires: []
---
```

- **`name`（必填）**：與資料夾同名的 `kebab-case` 字串。
- **`description`（必填）**：
  - **請一律用雙引號 `""` 包住整段文字**（避免文字內的冒號或特殊符號導致部分模型的 YAML 解析器報錯；若內文需用引號請用「」）。
  - 長度 1024 字元以內，採第三人稱，必須清楚包含：**功能摘要**、**`Use when` 觸發條件／口令關鍵字**、以及**不適用邊界**。
- **`updated`（建議選填）**：格式 `YYYY-MM-DD`，記錄最後一次修改日期，供跨平台對帳時判斷哪一邊是較新版本。
- **`requires`（建議選填）**：標註此技能依賴的外部工具能力（例如 `[web_search]`、`[python]`、`[gmail]`、`[ocr_or_vision]`；純對話技能可填 `[]` 或省略）。

### 跨模型執行與降級（Fallback）原則
- 內文一律使用**台灣繁體中文慣用詞彙**。
- 避免將步驟寫死在單一 AI 廠商專屬的私有語法上。
- **缺少工具時的誠實降級**：若某技能需要特定外部工具（例如讀取 Gmail、執行本地 Python 處理圖片、即時連網搜尋），而當前執行該技能的 AI 模型沒有該工具權限時：
  - **絕對禁止**假裝已執行、編造數據，或偷偷改用技能明令禁止的做法（例如技能禁止 AI 生圖重畫時，不可因沒有 Python 就改用生圖）。
  - **必須主動告知**使用者當前環境缺少哪項工具，並提供替代方案（例如：「我目前無法直接連線讀取你的 Gmail，請把信件內容貼給我，我照規則幫你整理摘要」）。

---

## 4. 手動呼叫之「技能一致性檢查與同步 SOP」

本專案不依賴複雜的背景自動同步程式，而是採用**「手動呼叫 AI 對帳 ➔ AI 提出差異清單 ➔ 使用者確認後歸位」**的流程。

### 觸發時機
1. **使用者主動要求對帳**：例如說出「檢查技能同步」「比對 Skill」「同步技能庫」「檢查我的 Skill 跟 GitHub 有沒有一致」。
2. **對話中新增或修改了個人 Skill**：AI 在完成新增或修改後，應主動詢問：「是否要將此變更同步回 `ckw10326/ai-skills` 倉庫？」

### 執行三步驟（嚴禁未經確認靜默覆蓋）

#### Step 1：盤點雙方清單（排除系統官方技能）
- 讀取本倉庫根目錄下所有 `<skill-name>/SKILL.md`，以及 `README.md` 的目錄表。
- 盤點當前 AI 環境中已安裝／已載入的**個人自訂技能**。
  > **注意**：比對時必須排除 AI 平台本身內建的官方或系統外掛技能（例如 `github`、`gdrive`、`env-setup`、`generative_ui`、`web-app-development`、`antigravity-guide`、`agy-customizations`、`migrate-workflows` 等非個人技能），只比對使用者的個人技能。

#### Step 2：提出「差異對帳表」請使用者裁示
在動手修改任何檔案前，先將所有不一致項目整理成表格回報使用者，分為以下 4 類：

| 狀態標記 | 意義 | AI 應提出的內容與建議動作 |
| :--- | :--- | :--- |
| 🆕 **僅在當前 AI** | AI 環境裡有此個人技能，但 GitHub Repo 沒有 | 列出技能名稱與簡介；提議新增 `<skill-name>/SKILL.md` 至 Repo 並更新 `README.md`。 |
| 📥 **僅在 GitHub Repo** | GitHub Repo 有此技能，但當前 AI 環境尚未載入 | 列出技能名稱；詢問是否匯入／儲存至當前 AI 的技能區。 |
| ⚠️ **兩邊內容不一致** | 雙方都有同名技能，但 `description` 或內文不同 | 若有 `updated` 日期先標出新舊；**條列摘要兩邊的具體文字或規則差異**，詢問要「以 AI 版覆蓋 Repo」還是「以 Repo 版更新 AI」。 |
| 📋 **Repo 目錄不同步** | Repo 資料夾清單與 `README.md` 表格或總數不符 | 指出漏列、多列或數量不一致處，提議修正 `README.md`。 |

*(完全一致的技能只需回報總數，不必逐一展開洗版。)*

#### Step 3：使用者確認後，依規則放置歸位
獲得使用者明確指示後，依當前 AI 所具備的權限執行：

- **情境 A：當前 AI 具備本地 Git 或 GitHub 寫入權限（如 Antigravity、Claude Code、Codex 等）**
  1. 依第 2、3 節規範寫入 `<skill-name>/SKILL.md`（若使用者同意，順手補上當天的 `updated: YYYY-MM-DD`）。
  2. 同步更新 `README.md` 的技能總數與 A–Z 排序目錄表。
  3. 執行 `git status` 與 `git diff` 確認無誤後建立 Commit（訊息格式範例：`Sync skill: add evaluate-product-rationally` 或 `Sync skill: update daily-email-triage`），並依使用者指示推送至 `origin main`。
- **情境 B：當前 AI 為無 GitHub 寫入權限的對話環境（如網頁版 GPT、Claude、Grok、Muse）**
  1. 清楚標明應放置的目標路徑：`目標路徑：<skill-name>/SKILL.md`，並輸出完整、可直接複製貼上的檔案原始碼區塊。
  2. 一併輸出 `README.md` 應更新的技能總數，以及按字母順序應插入在哪一列之後的 Markdown 表格單行文字，供使用者複製貼上。
- **情境 C：將 Repo 技能同步回當前 AI 環境**
  讀取 Repo 對應的 `<skill-name>/SKILL.md` 原文，呼叫當前平台的技能儲存工具或寫入該平台的本地技能目錄完成同步。

---

## 5. 給外部網頁版 AI（GPT / Claude / Grok / Muse）的全域設定文字

若某個 AI 平台沒有直接掛載本 GitHub 倉庫，請將以下段落貼入該平台的「自訂指令（Custom Instructions）／全域記憶／專案指令」中，讓該 AI 知道如何讀取與同步本技能庫：

```text
我的個人 AI 技能庫統一存放於公開 GitHub 倉庫：https://github.com/ckw10326/ai-skills
管理與同步規範請見：https://raw.githubusercontent.com/ckw10326/ai-skills/main/AGENTS.md
1. 當我要求使用特定技能、新增／修改 Skill，或說出「檢查技能同步」時，請先讀取該倉庫的 README.md 與 AGENTS.md。
2. 發現任何技能不一致或有新增修改時，請依 AGENTS.md 的規範先列出差異對帳表向我確認，再依 `<skill-name>/SKILL.md` 的標準路徑與格式產出或同步檔案，並同步更新 README.md 目錄。
```
