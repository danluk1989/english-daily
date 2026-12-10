# English Daily — 規格與 Backlog

## 目標使用者

- 一般成年學習者，程度 中級（CEFR B1–B2）

- 每天約 10–15 分鐘，手機或電腦瀏覽器都能用

## 每日流程（核心體驗）

- 複習：顯示今天到期的項目（spaced repetition）

- 新內容：每天 10 個新項目，混合「單字」和「實用片語／句子」

- 聽力：聽句子 → 選出正確意思，或聽寫（打出聽到的字）

- 測驗：選擇題 + 拼字題，答錯的項目明天再出現

- 完成：顯示今日成績與 streak（連續天數）

## 資料模型

```ts
type Item = {
  id: string;
  type: "word" | "phrase";      // 單字或片語／句子
  text: string;                  // e.g. "follow up on" / "procrastinate"
  ipa?: string;                  // 單字才需要
  meaningZh: string;             // 繁體中文意思
  example: string;               // 英文例句（B1–B2 程度）
  exampleZh: string;             // 例句中文翻譯
  level: "B1" | "B2";
  topic: string;                 // e.g. "work", "travel", "daily-life"
};
type ReviewState = {
  itemId: string; interval: number;   // 天
  ease: number; dueDate: string;      // YYYY-MM-DD
  reps: number; lapses: number;
};
```

## 內容規則

- 所有內容由 Claude 撰寫，放在 src/data/*.json

- 中文一律用繁體中文

- 例句要自然、實用，避免教科書式句子

- 不可重複；每個項目都要有 example 和 exampleZh

## Milestones（Claude 依序完成，一次一個）

- [ ] M1 專案骨架與部署：Vite + React + TS、Vitest、Playwright、ESLint 全部可執行；首頁顯示 "English Daily"；加入 GitHub Actions workflow，main 更新後自動部署到 GitHub Pages

- [ ] M2 內容資料：src/data/core.json 至少 150 個項目（約 100 單字 + 50 片語），B1–B2，加上檢查資料格式、無重複的 test

- [ ] M3 Spaced repetition：實作 SM-2 演算法於 src/lib/srs.ts；unit test 覆蓋答對、答錯、連續答對 interval 遞增

- [ ] M4 每日學習流程：複習 → 10 個新項目 → 完成頁；進度存 localStorage；e2e test 走完整個流程

- [ ] M5 發音：用瀏覽器內建 Web Speech API 朗讀單字、片語、例句（每張卡有 🔊 按鈕，可調慢速）

- [ ] M6 測驗：選擇題（4 選 1）+ 拼字題；答錯寫回 SRS

- [ ] M7 聽力練習：(a) 聽句子選中文意思；(b) 聽寫：聽句子，填入缺少的字

- [ ] M8 Streak 與統計：連續天數、已學項目數、正確率；跨日邏輯要有 test（用假時間）

- [ ] M9 設定：每日新項目數（5／10／15，預設 10）、朗讀速度、主題篩選

- [ ] M10 PWA 與打磨：可離線使用、可加到手機主畫面；深色模式、手機版排版

## 範圍外（不要做）

- 使用者帳號、雲端同步、付費功能、需要 API key 的服務、錄音評分
