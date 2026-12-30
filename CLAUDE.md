# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 專案概要

鉉宸有限公司（acμmen.tools）官方網站。純靜態網站：手寫 HTML + 單一 CSS + 原生 JavaScript，沒有建置工具、套件管理或測試框架。以 GitHub Pages 發佈（`CNAME` = `acumen.tools`，push 到 `master` 即上線）。

## 常用指令

```bash
# 本機預覽（任何靜態伺服器皆可）
python3 -m http.server 8000      # 開 http://localhost:8000

# 掃描非台灣用語（應無結果；「智能」只允許出現在產品名稱「AcumenTools SCADA 智能環控系統」）
grep -nE '數據中心|採集|信息|软件|服务器|网络|视频|用户|支持|界面|登录|帐号|邮件|屏幕|默认|优化|智能' *.html
```

沒有 lint 或測試。驗證方式是用瀏覽器（Playwright）在 1440、820、390（iPhone 13）三種寬度截圖檢查，不得有水平溢出。

## 架構

- 五個頁面各自獨立：`index.html`（首屏、服務拼貼、合作流程、聯絡）、`events.html`（策展活動系統）、`marketing.html`（網路行銷）、`scada.html`（AcumenTools SCADA 智能環控系統）、`security.html`（資訊安全）。產品介紹不可混在同一頁，首頁只放總覽。
- **header、nav、footer 在每個 HTML 檔裡各複製一份**（當初由 scratchpad 的一次性產生腳本輸出，該腳本未納入版控）。改選單、頁尾或 `<head>` 時，五個檔案都要同步修改。
- 版面是高雅編輯式：象牙白底、細線分隔、襯線標題、單一朱紅主按鈕。產品頁結構為麵包屑 → `.hero-grid`（文字＋配圖）→ 細線分隔的內容區塊（`.item`、`.rows`、`.step`）→ `#contact` → 頁尾。目前頁面在選單以 `aria-current="page"` 標示。
- `css/styles.css`：所有設計 token 定義在 `:root`（象牙白 `--paper`、墨 `--ink`、深藍 `--blue`、朱紅 `--accent`、細線 `--line`；標題與數字 Noto Serif TC 500/600、內文 Noto Sans TC）。功能圖示是內嵌 SVG（Lucide 造型，`.icon`，1.5 線寬、深藍），只用在策展頁「系統特色」與 SCADA 頁「查看、判讀、處理」，其他區塊刻意不放圖示。斷點只有 `960px`（行動版選單切換點，與 `js/scripts.js` 的 resize 判斷一致）與 `640px`。
- `js/scripts.js`：行動版選單（焦點鎖定、背景 `inert`、Esc 關閉）、頁尾年份（另有 `[data-tabs]` 分頁籤程式，目前頁面未使用）。
- CSS/JS 以查詢字串做快取版本（例如 `styles.css?v=2026-12-30b`），修改 CSS 或 JS 後要在五個 HTML 一起更新 `v=`。
- SEO／GEO：每頁有 `<link rel="canonical">` 與 JSON-LD（首頁 Organization，`@id` 為 `https://acumen.tools/#organization`，各產品頁以此 `@id` 指回公司）；根目錄 `robots.txt`（允許 AI 爬蟲）、`sitemap.xml`、`llms.txt`。改頁面文案、新增頁面或改公司資訊時，這些檔案要一起更新，內容要和頁面可見文字一致。
- 圖片在 `assets/img/`，依產品分子資料夾（`events/`、`scada/`），首屏情境圖（`home-hero.jpg`、`events/checkin.jpg`、`marketing-hero.jpg`、`security-hero.jpg`）是 Codex 生成的寫實圖，產品功能一律用真實截圖。Logo 為業主提供的 `logo.png`／`logo-mark.png`，不可替換。

## 內容規則（業主明確要求）

- 全站繁體中文、台灣用語（資料中心、擷取、支援、介面、軟體、網路、程式）。
- 必須支援 RWD。
- 策展活動系統的展覽公司客戶不願具名：只寫「國內大型策展公司」，實績照「每年超過 80 場展覽」「超過 250 萬會員」寫，不放客戶或展覽名稱。
- 不把給 AI 的指示寫進頁面文案；改版後要抽出全站可見文字逐句檢查。
- 新增圖片前，以原始解析度檢查小字（人名、帳號、IP、活動名稱、客戶資料），需要時先模糊處理。背景與拼貼用有內容的圖（產品截圖、簡報圖），不用程式生成的抽象圖或簡單幾何向量圖。
- SCADA 頁：事實以 `~/git/AcumenTools-SCADA/README.md` 為準，不加 README 沒有的宣稱；不放系統架構圖或技術堆疊名稱、不寫 RTO／「設計目標」、不提開源／AGPL；截圖要裁掉左側功能選單。
- 資安與 SCADA 是無關的兩個產品，資安文案不提 OT／ICS。`security.html` 的服務內容是暫定文案（HTML 註解標「待業主確認」），改動前先問業主實際能力與交付物。
- 每頁頁尾的「公司資訊」區塊（法定名稱、統一編號、地址、電話）是 Facebook 商家驗證要求的，五頁要保持一致，且要和 `index.html` 的 JSON-LD 相符；電話格式不加連字號。
- 版面或圖片改動上線前，把截圖交給 Codex 審查（`codex exec -i 截圖.png`）。
