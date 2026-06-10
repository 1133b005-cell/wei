# 鬼屋探險 (Haunted House Adventure)

這是一個精美且氛圍感十足的網頁文字冒險遊戲《鬼屋探險》。玩家將置身於一棟陰森的鬼屋中，透過選擇不同的行動來尋求生路。遊戲中包含精美的 CSS 漸層場景、動態的 SVG 鬼怪視覺效果、震撼的 Jump Scare 畫面以及血量與勝敗判定系統。

## 🎮 遊戲特點

*   **純前端架構**：完全基於 HTML5、CSS3 和 JavaScript 撰寫，無額外框架依賴，極速載入。
*   **動態視覺特效**：
    *   利用 CSS 漸層與動畫模擬微弱的燭光搖曳、腳步聲殘影與畫面震動效果。
    *   內置 6 種完全用 SVG 繪製的經典鬼怪面容（女鬼、能面鬼、巨骨怪、怨靈、裂嘴女、般若）。
*   **氛圍感字體**：整合 Google Fonts 載入思源宋體（Noto Serif TC），在各裝置上皆能展現陰鬱典雅的視覺感。
*   **無外部圖片/腳本依賴**：所有資源（包括樣式、邏輯、視覺圖案）皆封裝在單一 HTML 檔案中，極易部署。

## 📂 檔案結構與依賴確認

此專案已完成優化，僅包含以下檔案：

1.  [`index.html`](index.html)：遊戲的核心網頁（包含結構、樣式、SVG 向量圖與遊戲邏輯）。
2.  [`.gitignore`](.gitignore)：排除作業系統垃圾檔案（如 `.DS_Store`），保持 Git 倉庫乾淨。
3.  [`README.md`](README.md)：專案說明文件（本檔案）。

**依賴確認**：
*   **網路依賴**：僅在載入時從 Google Fonts CDN 獲取思源宋體字型。若無網路，將自動回退至系統預設宋體/明體（serif），不影響核心遊戲功能。
*   **本機依賴**：完全無需執行 `npm install` 或配置任何伺服器環境，直接用瀏覽器開啟 `index.html` 即可遊玩。

---

## 🚀 GitHub 手動部署指南 (GitHub Pages)

這是一個靜態網頁專案，最適合使用免費的 **GitHub Pages** 服務進行部署。以下是手動部署的步驟：

### 第一步：初始化 Git 並提交程式碼
如果您尚未初始化 Git，請在終端機中專案根目錄下執行以下指令：

```bash
# 初始化 Git 倉庫
git init

# 將所有檔案加入暫存區
git add .

# 提交變更
git commit -m "Initialize Haunted House game for GitHub Pages deployment"
```

### 第二步：推送至 GitHub 倉庫
1. 在 GitHub 上建立一個新的儲存庫（Repository），例如命名為 `haunted-house-adventure`（建議設為 **Public** 以使用免費的 GitHub Pages）。
2. 複製 GitHub 給您的遠端倉庫網址，並執行以下指令將本機代碼推送上去：

```bash
# 重新命名預設分支為 main（若需要）
git branch -M main

# 新增遠端倉庫連結（請替換為您實際的 GitHub 網址）
git remote add origin https://github.com/您的帳號/haunted-house-adventure.git

# 推送代碼
git push -u origin main
```

### 第三步：啟用 GitHub Pages 網頁託管
1. 開啟您的 GitHub 倉庫網頁。
2. 點擊頂部選單的 **Settings**（設定）。
3. 在左側欄中找到並點擊 **Pages**。
4. 在 **Build and deployment** 下方的 **Source** 選擇 **Deploy from a branch**。
5. 在 **Branch** 選項中，將分支設為 `main`，資料夾設為 `/ (root)`，然後點擊 **Save**（儲存）。
6. 等待約 1 到 2 分鐘，重新整理該頁面，您將會在上方看到 GitHub Pages 產生的專屬網址（例如：`https://您的帳號.github.io/haunted-house-adventure/`）。

現在，任何人都可以透過該網址線上遊玩您的《鬼屋探險》遊戲了！
