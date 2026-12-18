# Riftbound External Tournament Deck Database (`riftbound-tourney-data`)

本倉庫為《符文戰場 Riftbound》繁體中文攻略站之外接歷屆大賽排位與上位卡組靜態資料庫（透過 GitHub Pages 提供跨網域 JSON 讀取）。

## 檔案路徑結構

- `set3/tournaments.json`：Set 3《潛能怒放 Unleashed》賽季全球 **11 場官方大型公開賽**（含歐美大洋洲 4 大千人級 Regional Qualifier 全 8 席八強與全 40 傳奇官方 Best-Of、歐美 3 站 Showdown Series、中國賽區 4 站 640 人 S3 區域公開賽），共 **217 套** 完整上位牌表（統一 40 張主牌＋3 張戰場＋12 張符文＋10 張備牌）。
- 未來新系列可直接新增 `set4/tournaments.json`、`set5/tournaments.json` 等同結構目錄，主站將自動連線讀取。

## GitHub Pages 啟用確認

1. 進入本倉庫 **Settings → Pages**。
2. **Build and deployment → Source** 選擇 `Deploy from a branch`，Branch 設為 `main`（目錄 `/ (root)`）並儲存。
3. 發佈完成後，主站 `/set3/tournaments` 頁面即會自動連線讀取：
   `https://soluk1231.github.io/riftbound-tourney-data/set3/tournaments.json`
