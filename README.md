# PDF 轉 MD

在瀏覽器裡把 PDF 批次轉成 Markdown。檔案不會上傳，轉檔由您自己的電腦執行。

使用網址：https://john5200843.github.io/pdf-to-md/

- 可一次選多份 PDF 或整個資料夾，全部下載成一個 ZIP
- 也可以下載 `index.html`，離線雙擊使用
- 逐頁檢查漏字，發現明顯漏字時自動用第二套工具補上，並標明頁碼
- 沒有 OCR 功能，只有圖片的掃描頁讀不到文字
- 引用表格、數字與頁碼前，請對照原 PDF

轉檔核心使用 [pdf-inspector](https://github.com/firecrawl/pdf-inspector) 1.27.2（MIT 授權，見 LICENSE），漏字檢查使用 [PDF.js](https://github.com/mozilla/pdf.js) 5.7.284（Apache 2.0 授權，見 LICENSE-pdfjs；字元對照表見 LICENSE-cmaps）。
