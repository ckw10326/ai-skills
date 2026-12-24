# AI 技能庫（ai-skills）

- 這是什麼：個人自訂 AI Skill 的集中存放庫（目前 21 個）。
- 用途：給 AI 助手讀取並執行各項技能，不是網站專案。
- 公開或私有：公開（Public），沒有 GitHub Pages 網站。

維護與同步規範見 [AGENTS.md](AGENTS.md)。

## Skills 目錄

| 中文顯示名稱 | 英文資料夾名（slug） | 說明 | 檔案 |
| :--- | :--- | :--- | :--- |
| 防爆電氣規格顧問 | `advise-explosion-proof-electrical` | 火力發電廠（含燃氣、混氫機組）危險場所防爆電氣技術規範規格書撰寫與區域劃分、設備選型、標示解答 | [SKILL.md](advise-explosion-proof-electrical/SKILL.md) |
| 公司分析入門報告 | `analyze-company-for-beginners` | 針對指定公司或股票代號，撰寫給投資新手看的商業本質分析與財報教學報告 | [SKILL.md](analyze-company-for-beginners/SKILL.md) |
| 文章防雷評估 | `article-value-evaluator` | 評估文章的資訊價值、論證品質與可信度，防止浪費時間在內容農場或缺乏事實根據的文章 | [SKILL.md](article-value-evaluator/SKILL.md) |
| 專案文件健檢 | `audit-project-docs` | 開專案／維護專案用的技能，只存放在 agent-dotfiles 工具箱，本庫不放副本 | [工具箱](https://github.com/ckw10326/agent-dotfiles/tree/main/skills/audit-project-docs) |
| 遊戲字幕清洗 | `clean-game-subtitles` | 清洗遊戲攻略影片字幕，移除贅字並保留所有攻略數據與細節 | [SKILL.md](clean-game-subtitles/SKILL.md) |
| 聊天教練 | `coach-chat-replies` | 協助約會、曖昧與交往對象的聊天回覆（覆盤模式／準備模式） | [SKILL.md](coach-chat-replies/SKILL.md) |
| 泰拳新手教練 | `coach-muay-thai-beginner` | 零基礎泰拳新手的長期教練，引導練習目標、診斷問題並提供精準技術指導 | [SKILL.md](coach-muay-thai-beginner/SKILL.md) |
| 照片速寫練習 | `coach-photo-sketch-practice` | 指導初學者「看照片畫限時速寫」（速寫回饋模式／速寫拆解模式） | [SKILL.md](coach-photo-sketch-practice/SKILL.md) |
| 對話決策紀錄 | `conversation-adr` | 將長對話中拍板的重大決定、背景脈絡、待決事項與已放棄的舊方案，彙整為一份可回顧或跨視窗交接的決策紀錄（ADR）；只在使用者說出「ADR」時使用 | [SKILL.md](conversation-adr/SKILL.md) |
| 文件簡易轉換 | `convert-documents-simply` | 將混氫計畫公文、審查意見或送審來文辨識成文字並修正語意錯誤，產出各類公文格式稿 | [SKILL.md](convert-documents-simply/SKILL.md) |
| 金牌說書人 | `craft-story-pitch` | 扮演「說書人」，將生活經驗或素材包裝成生動有趣的口語段子 | [SKILL.md](craft-story-pitch/SKILL.md) |
| 每日信箱巡檢 | `daily-email-triage` | 自動掃描近期未讀 Gmail，產出高密度電子報摘要、股票申購套利與帳務提醒報告，並在確認後協助清理雜信 | [SKILL.md](daily-email-triage/SKILL.md) |
| 去偽存真 | `deconstruct-article` | 以內行人、略帶毒舌的口吻，拆解文章寫作意圖、物理／商業現實與利益結構 | [SKILL.md](deconstruct-article/SKILL.md) |
| 本體論系統模型設計 | `design-ontology-model` | 參考 Palantir Ontology 四元素，為指定對象或領域建立可運作的本體論系統模型 | [SKILL.md](design-ontology-model/SKILL.md) |
| 文件 AI 化 | `document-to-ai-readable` | 將大型文件（合約、規範、報告書）切成一章一個 Markdown 加索引、頁碼標記、圖片頁警告與預切圖，讓 AI 只讀相關章節、能可靠引用，不整份丟入 | [SKILL.md](document-to-ai-readable/SKILL.md) |
| 火力電廠電氣解說 | `explain-thermal-power-electrical` | 以電氣維護角度解說火力電廠設備或系統的運作原理、關鍵電氣元件、維護要點與安全注意事項 | [SKILL.md](explain-thermal-power-electrical/SKILL.md) |
| 知識圖譜筆記轉換 | `knowledge-graph-note-converter` | 將原始文本轉換為帶有嚴格受控 YAML Frontmatter（`entities` 與 `relations`）且完整保留原文的 Markdown 知識圖譜筆記 | [SKILL.md](knowledge-graph-note-converter/SKILL.md) |
| 一手資料追查 | `knowledge-trace` | 追蹤包裝精美的演講或文章背後的原始數據、可重現方法、失敗細節與隱性知識 | [SKILL.md](knowledge-trace/SKILL.md) |
| 知識視覺化與記憶 | `knowledge-visual-memory` | 將知識內容轉成視覺架構（Mermaid 圖）、記憶錨點與主動回憶題 | [SKILL.md](knowledge-visual-memory/SKILL.md) |
| 羽球居家訓練 | `plan-badminton-home-training` | 規劃房間小空間的單次 15–30 分鐘羽球專項技術與體能課表（含肩部動態解鎖與暖身） | [SKILL.md](plan-badminton-home-training/SKILL.md) |
| 肩膀居家復健訓練 | `plan-shoulder-rehab-training` | 以物理治療與動作控制角度設計居家肩膀結構矯正與肩胛穩定訓練 | [SKILL.md](plan-shoulder-rehab-training/SKILL.md) |
| 提示詞產生與健檢 | `write-and-review-prompts` | 協助撰寫或檢查改寫 AI 提示詞、Gemini Gem 指令或 Skill（`SKILL.md`） | [SKILL.md](write-and-review-prompts/SKILL.md) |
