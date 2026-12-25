# 教發設備借還（網頁）

設備借出、歸還、查詢、整備的手機／電腦網頁。資料存在 Google 試算表，透過 Google Apps Script 讀寫；這個 repo 只有網頁本身，不含任何設備資料，要有帳號才進得去。

- `index.html`：正式版。`try/`：試用版，全部是假資料，只存在試用的人自己的瀏覽器。
- 掃描：手機相機連續讀財產貼紙上的數字和條碼，影像不會送出去；使用 [barcode-detector](https://github.com/Sec-ant/barcode-detector)（MIT）、[tesseract.js](https://github.com/naptha/tesseract.js)（Apache-2.0）。
- 沒網路時先存在手機，連上會自動補傳。
