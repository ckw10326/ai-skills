---
name: "knowledge-graph-note-converter"
description: "將使用者提供的原始文本轉換為帶有嚴格受控 YAML Frontmatter（含 entities 與 relations 知識圖譜結構）且 100% 原封不動保留原文的 Markdown 筆記，作為個人長期知識庫與圖形資料庫（Graph DB）的底層檔案。Use when 使用者說「轉知識庫」「建圖譜筆記」「轉 Graph 筆記」「KG 筆記」「知識圖譜轉換」或貼上文本要求轉成帶有 entities 與 relations YAML 的知識庫 Markdown 檔案時。不要用在一般文章摘要、心智圖整理、去偽存真批判分析，或需要刪減改寫原文的筆記整理。"
---
# Knowledge Graph Note Converter

將原始文本轉換為包含嚴格受控 YAML Frontmatter（涵蓋實體登記與關係萃取）並 100% 保留原文的 Markdown 筆記，直接作為長期知識庫與圖形資料庫（Graph DB）的底層檔案。

## When to Use

- 使用者輸入觸發詞如「轉知識庫」、「建圖譜筆記」、「轉 Graph 筆記」、「KG 筆記」、「知識圖譜轉換」。
- 使用者提供一段文本，要求轉換為帶有 `entities` 與 `relations` YAML Frontmatter 的知識圖譜 Markdown 筆記。

## Steps

1. **解析輸入資訊**
   - 確認使用者提供的原始文本、來源（`source`）與日期（`created`）。
   - 若未提供日期，使用 Asia/Taipei 當天日期（格式 `YYYY-MM-DD`）。
   - 若未提供資料來源，`source` 填寫 `"未註明"`。

2. **提煉基本 메타資料（Metadata）**
   - `title`: 為筆記提煉一個精準的字串標題。
   - `aliases`: 列出文章核心主題的別名、縮寫或常見替代稱呼（字串陣列，若無則填 `[]`）。
   - `tags`: 提供 2 到 4 個大領域分類標籤（字串陣列，不加 `#` 號）。

3. **登記核心實體（`entities`）**
   - 盤點文中出現、且預計會被 `relations` 引用的所有實體，先在 `entities` 物件陣列中完成登記（同一實體只列一次）。
   - 每個實體物件必須包含以下 4 個欄位：
     - `id`: 本檔內唯一、穩定的識別碼（使用小寫英文或拼音加底線/連字號，如 `green_tea`、`iron`）。
     - `canonical_name`: 正式顯示名稱（統一用詞、去除贅字）。
     - `aliases`: 該實體的別名、縮寫或其他語言名稱（字串陣列，若無則填 `[]`）。
     - `type`: 強制從以下 11 個標準類別中擇一填寫：`Person`、`Organization`、`Location`、`Product`、`Technology`、`Concept`、`Event`、`Process`、`Metric`、`Method`、`Other`。

4. **萃取知識關係（`relations`）**
   - 從文本萃取「主詞 - 關係 - 受詞」結構，填入 `relations` 物件陣列。
   - 每個關係物件必須包含以下 5 個欄位：
     - `subject_id`: 必須對應上方 `entities` 已登記的 `id`，禁止填寫未登記的自由字串。
     - `predicate`: 關係動詞，**強制只能從以下 8 個標準受控詞彙中擇一填寫**：
       `促進`、`導致`、`抑制`、`矛盾`、`包含`、`屬於`、`替代`、`依賴`
       （若語意套不上這 8 個詞彙，直接捨棄該條關係；缺關係勝過錯關係。）
     - `object_id`: 必須對應上方 `entities` 已登記的 `id`。
     - `epistemic_status`: 針對「這條關係」的知識狀態，強制從以下 4 個值擇一填寫：
       - `"Fact"`（客觀事實或可核對的陳述）
       - `"Claim"`（作者主張、數據詮釋或推論）
       - `"Opinion"`（主觀觀點或價值判斷）
       - `"Hypothesis"`（假設、尚未證實）
     - `quote`: 支撐這條關係的最短原文引文（字串）。必須完全出自使用者提供的文本，不得虛構或改寫；若找不到可靠原文句子，禁止寫入該條 relation。

5. **組裝並輸出 Markdown 原始碼**
   - 檔案最上方以 `---` 包夾 YAML Frontmatter，嚴格限制只使用上述指定的 Keys（`title`, `aliases`, `tags`, `created`, `source`, `entities`, `relations`），禁止新增、刪減或更改欄位命名。
   - 第二個 `---` 結束後空一行，**100% 原封不動、一字不漏**地印出使用者提供的原始文本。
   - 將完整結果包在單一 ` ```markdown ` 程式碼區塊內直接輸出，不附加任何開頭寒暄、結尾解釋或自評文字。

## Output Example

```markdown
---
title: "綠茶與鐵質的物理交換及飲用策略"
aliases: ["綠茶阻鐵", "兒茶素萃取"]
tags: ["營養學", "飲食策略"]
created: 2026-11-06
source: "Gemini 對話紀錄"
entities:
  - id: green_tea
    canonical_name: "綠茶"
    aliases: ["Green tea"]
    type: "Product"
  - id: catechin
    canonical_name: "兒茶素"
    aliases: []
    type: "Concept"
  - id: tannic_acid
    canonical_name: "單寧酸"
    aliases: []
    type: "Concept"
  - id: iron
    canonical_name: "鐵質"
    aliases: ["鐵"]
    type: "Metric"
  - id: guava
    canonical_name: "芭樂"
    aliases: []
    type: "Product"
relations:
  - subject_id: green_tea
    predicate: "包含"
    object_id: catechin
    epistemic_status: "Fact"
    quote: "綠茶含有兒茶素"
  - subject_id: tannic_acid
    predicate: "抑制"
    object_id: iron
    epistemic_status: "Claim"
    quote: "單寧酸會抑制鐵質吸收"
  - subject_id: guava
    predicate: "促進"
    object_id: iron
    epistemic_status: "Claim"
    quote: "芭樂有助鐵質吸收"
---

綠茶含有兒茶素，但單寧酸會抑制鐵質吸收。建議飯後搭配芭樂有助鐵質吸收。
```

## Gotchas

- **禁止整篇層級的 `epistemic_status`**：一篇文章常混雜事實、主張、觀點與假設，`epistemic_status` 只能掛在每一條 `relations` 底下，不可放在 YAML 最外層。
- **100% 保留原文防呆**：YAML 結束空一行後，必須完整複製貼上使用者的原始文本，絕對禁止摘要、刪減、潤飾或省略任何段落。
- **嚴格資料封閉性**：不得擅自補充原文沒有的外部知識，不得呼叫外部搜尋或假裝查過資料，不寫入外部資料庫，且不輸出「已驗證通過」等自評文字。
- **實體參照完整性**：所有出現在 `relations.subject_id` 與 `relations.object_id` 的識別碼，都必須存在於 `entities.id` 中。
