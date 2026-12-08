# Willy (Chen Wei-Ting) · AI Application Portfolio｜陳威廷 AI 應用作品集

18 projects built with Claude Code and other AI tools — each with the problem it solves, the approach and the tools behind it. Chinese / English, auto-detected from the browser language (defaults to English), with a toggle in the header.

用 Claude Code 等 AI 工具做出的 18 件作品，中英雙語，依瀏覽器語言自動切換，右上角也能手動切換。

Live: https://singwillychen.github.io/ai-portfolio/

## 修改網站內容（後台）

- 後台：<https://app.pagescms.org/github/singwillychen/ai-portfolio/main>（網站網址加 `#edit` 也會直接跳過去：<https://singwillychen.github.io/ai-portfolio/#edit>）
- 「作品」：新增、刪除、排序作品，改名稱、說明、截圖、連結、設計目的；勾選「放進精選成果」並填大字結果與一句話結果，就會出現在首頁「精選成果」
- 「網站文字」：每個區塊與按鈕的中英文字、一句話主張、我的身份（勾選的會顯示在名字下方）、AI 夥伴、分類與狀態名稱、聯絡方式
- 按 Save 後約 1～2 分鐘網站更新；每次儲存都是一個 commit，可在 GitHub 歷史還原
- 第一次使用：用 GitHub 登入 Pages CMS，安裝 GitHub App 時只勾選 `ai-portfolio`

## 檔案

- `index.html`：版面、樣式與互動（不含任何文字內容）。
- `content/site.json`：網站上所有中英文文字、AI 夥伴、分類與狀態名稱、聯絡方式。
- `content/works.json`：作品資料；`links` 的 `type` 可用 `demo`、`repo`、`video`（YouTube 會自動顯示縮圖），只放公開網址。
- `assets/shots/`：作品首頁截圖；`shot_kind` 標示 `real`（實際畫面）或 `illustration`（示意畫面）。
- `.pages.yml`：Pages CMS 後台的欄位設定。

## 瀏覽方式

- 頂端分類列固定在畫面上方；「分類選單」以樹狀列出各分類與作品，點分類即篩選、點作品直接跳到該卡片。
- 點作品截圖會放大檢視，可用 ← → 切換作品，Esc 關閉。
- 「AI 夥伴」介紹陪我入門的兩代 agent：蝦槓 Shotgun 與蝦寶寶 Shabaobao。

## 快速檢視

每張卡片的「快速檢視」：滑鼠移上去即顯示預覽（截圖、示意畫面或影片縮圖，加上痛點、做法、AI 角色、工具與個人說明）；點擊展開成大視窗，影片可直接播放；Esc 或點背景關閉。
