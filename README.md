# 札幌・福岡行程

2027 年 1 月札幌、福岡九天行程的共同編輯網頁。打開旅伴分享的連結（含 `?t=` 旅行代碼）就能一起編輯，資料存在 Firebase Firestore，會即時同步。

- `index.html`：整個網頁
- `intro.js`：地圖上點開景點時顯示的簡介
- `*.pmtiles`：札幌（含旭川、美瑛、富良野）、福岡街道圖（Overture Maps、OpenStreetMap、國土數值情報），用 HTTP Range 只讀需要的部分
- `vendor/`：MapLibre GL、PMTiles、Firebase、SortableJS、SheetJS
- `sw.js`：離線快取
