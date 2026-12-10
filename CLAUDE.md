# English Daily — 專案說明（給 Claude Code 讀）

## 專案目的

一個每天 10–15 分鐘的英文學習 web app（PWA，可加到手機主畫面）。 使用者每天打開：複習到期項目 → 學 10 個新項目 → 聽力 → 小測驗 → 累積 streak。 詳細規格見 SPEC.md，進度見 PROGRESS.md。

## Tech stack（不要自行更換）

- Vite + React + TypeScript（strict mode）

- 資料存 localStorage，沒有 backend、沒有登入

- 內容放在 src/data/*.json，不呼叫任何外部 API

- 發音用瀏覽器內建 Web Speech API

- 測試：Vitest（unit）+ Playwright（e2e）

- 樣式：純 CSS modules，不加 UI library

- 部署：GitHub Actions → GitHub Pages（main branch 有更新就自動部署）

## 常用指令

- 安裝：npm install

- 開發：npm run dev

- Unit tests：npm test

- E2E tests：npm run test:e2e

- Lint + type check：npm run lint && npm run typecheck

- Build：npm run build

## 完成的定義（Definition of Done）

每個 milestone 必須全部符合才算完成：

- npm run lint、npm run typecheck、npm test、npm run build 全部通過

- 新功能有對應的 unit test；使用者流程有 e2e test

- PROGRESS.md 已更新（做了甚麼、下一步、遇到的問題）

- 一個 milestone 一個 commit，commit message 用英文，格式：feat(M2): ...

- 在 PROGRESS.md 寫一份「**給使用者的試用清單**」（見下方）

## 給使用者的試用清單（非常重要）

使用者是財務總監，不看 code、電腦上沒有安裝任何開發工具，只會用瀏覽器打開 app 試用。 每完成一個 milestone，在 PROGRESS.md 該段落最後加上：

- 如何打開：PR merge 之後，等 2–3 分鐘，打開 GitHub Pages 網址

- 請試這幾件事：3–6 項，每項寫「做甚麼 → 應該看到甚麼」

- 已知限制：這個版本還做不到的事

全部用繁體中文、白話，不用技術術語。PR 描述也要貼上同一份試用清單。

## 環境

- 你在 Claude Code 雲端環境工作，使用者不會在本機執行任何指令

- GitHub Pages 網址格式：https://<GitHub 使用者名稱>.github.io/english-daily/ （Vite 的 base 必須設為 /english-daily/）

- 如果雲端環境無法下載某個工具（例如 Playwright 瀏覽器被網絡擋住）， 記錄在 PROGRESS.md「假設與決定」，改用可行的替代方案，不要停下來

## 工作方式

- 開始前先讀 SPEC.md 和 PROGRESS.md，從第一個未完成的 milestone 繼續。

- 一次只做一個 milestone，不要提前做後面的功能。

- 規格不清楚時，不要停下來問：選最簡單合理的做法，記錄在 PROGRESS.md「假設與決定」。

- Tests 失敗就自己修。同一個問題修 3 次仍失敗，記錄在 PROGRESS.md「卡住的問題」，然後停止。

- 新增 npm 套件前，在 PROGRESS.md 寫一句用途；只用下載量大、知名的套件。

## 禁止事項

- 這是 public repo：不准放入任何個人資料、公司資料、密碼或 API key

- 不准新增任何需要 API key 或付費的服務

- 不准刪除或改弱現有 tests 來讓 tests 通過

- 不准 push 到 main；一律開新 branch 和 PR，由使用者 merge

- 不准修改 CLAUDE.md（除非使用者明確要求）
