# 霓虹接星者（Neon Star Catcher）

一個零依賴、單一 HTML 檔案即可運行的網頁小遊戲，可直接上傳至 GitHub 並搭配 **GitHub Pages** 發布。

## 檔案結構

- `index.html`：完整遊戲本體（包含 HTML、CSS、Canvas 遊戲邏輯與本機最高分紀錄）
- `README.md`：遊戲說明與部署指南

## 遊戲玩法

操控畫面底部的能量護盾接住掉落的星星與道具，同時避開紅色隕石：

- ⭐ **金星**：`+10 分 × 連擊倍率`
- 💎 **鑽星**：`+30 分 × 連擊倍率`
- 💚 **補血道具**：`+1 生命`（上限 5 顆心）並增加連擊
- ☄️ **紅色隕石**：`-1 生命` 並重置連擊；生命歸零即結束
- **連擊倍率（Combo）**：每連續接住 5 個物品倍率提升 1 倍（最高 `x5`）；漏接星星或鑽星會中斷連擊

## 操作方式

- **鍵盤**：`←` / `→` 或 `A` / `D` 左右移動
- **滑鼠 / 觸控**：在畫布上按住並拖曳
- **快捷鍵**：`P` 暫停/繼續、`R` 重新開始

## 如何放到 GitHub Pages

1. 在 GitHub 建立一個新的 Repository（例如 `neon-star-catcher`）。
2. 解壓縮本 ZIP，將 `index.html` 與 `README.md` 上傳至儲存庫根目錄。
3. 前往 **Settings → Pages**，在 **Build and deployment** 選擇 **Deploy from a branch**，分支選 `main`（資料夾選 `/ (root)`）並儲存。
4. 等待數十秒後即可透過產生的 GitHub Pages 網址遊玩。
