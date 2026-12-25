# 抽獎排位賽

聚餐用的賽車小遊戲：起跑、計時賽、進站三關，總分決定抽獎順序。整個遊戲只有 `index.html` 一個檔案。

## 放上 GitHub Pages

1. 建立一個 Public repository，把 `index.html` 上傳到最外層。
2. 到 Settings → Pages，Source 選 Deploy from a branch，Branch 選 `main`、資料夾選 `/ (root)`，按 Save。
3. 等一兩分鐘，網址會是 `https://你的帳號.github.io/repo名稱/`。

## 重新比一場

打開 `index.html`，搜尋 `const ROOM='1225'`，換成另一組 4 位數字再上傳。所有人就能再跑一次正式排位，舊代碼同時失效。

## 規則

- 練習不限次數，賽道隨機。
- 正式排位每個瀏覽器一次，中途離開或重新整理，該關 0 分。
- 紀錄存在玩家自己的瀏覽器，換瀏覽器、無痕視窗或清除資料可以繞過。
