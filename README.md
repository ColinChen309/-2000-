# 國中英文 2000 單字練習網站

這是一個可直接部署到 **Vercel** 或 **GitHub Pages** 的靜態網站。

## 內容
- `index.html`：主網站
- `words.json`：由 PDF 整理出的單字資料，共 1946 筆

## 功能
- 字卡翻牌
- 英文發音
- 50 題隨機測驗
- 英 → 中 / 中 → 英
- ⭐ 不熟單字（localStorage 記錄）

## 使用方式
直接用瀏覽器打開 `index.html` 即可。  
若要上線：
1. 上傳整個資料夾到 GitHub
2. 連接 Vercel 或開 GitHub Pages
3. 分享網址給學生

## 資料來源
使用者提供 PDF：國中2000字-依字母序.pdf


## 修正版說明
新版已加入離線備援：就算直接雙擊 `index.html`，也能從內嵌資料載入，不會再因 `fetch('./words.json')` 被瀏覽器阻擋而顯示「資料載入失敗」。