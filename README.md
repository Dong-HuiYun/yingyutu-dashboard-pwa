# 英語兔影片數據儀表板（PWA）

英語兔（@yingyutu）YouTube 頻道 152 支長影片的探索性數據分析（EDA）儀表板，封裝為 PWA，可安裝到手機／桌面，離線可開啟。

## 固定連結

https://dong-huiyun.github.io/yingyutu-dashboard-pwa/

## 內容

- 資料快照：2026-12-10 擷取，152 支影片，總觀看 12,432,774、觀看中位數 19,684、按讚率中位數 3.25%、問句標題 48.0%
- 篩選：年份、關鍵字、時長、最低觀看、問句標題
- 圖表：觀看分布、Top 15、敘述統計、時長區間、逐年趨勢、散佈與 Spearman 相關、影片明細表
- 只做 EDA，不含 DEA；缺失值留空不猜

## 版本管理

- `index.html`：儀表板本體（由 Muse space 匯出後加上 PWA 標籤與 service worker 註冊，資料內嵌）
- `manifest.webmanifest`、`sw.js`、`icon.svg`、`icon-maskable.svg`：PWA 封裝
- GitHub Pages 設定為 Deploy from a branch（`main`／root），推送到 `main` 後自動更新，固定連結不變
