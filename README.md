# 班朋 M2、M3、M4 小工具

檔案只在瀏覽器裡處理，不會上傳到任何地方；這個 repo 不放任何資料。

| 工具 | 網頁 | 原始檔（banpeng repo） |
| --- | --- | --- |
| 藍雀庫存合併（富華＋榮安 → 一個 CSV） | https://banpeng-crm.github.io/banpeng-tools/ | `tools/M2-藍雀庫存合併.html` → 複製成 `index.html` |
| 平台訂單整理（momo、PChome、好市多、CyberBiz、蝦皮、其他來源 → 一個 CSV） | https://banpeng-crm.github.io/banpeng-tools/orders.html | `tools/M2-平台訂單整理.html` → 複製成 `orders.html` |
| 出貨明細轉檔（Ragic 出貨明細 → 藍雀、協洋、浤盛 Excel） | https://banpeng-crm.github.io/banpeng-tools/ship.html | `tools/M3-出貨明細轉檔.html` → 複製成 `ship.html` |
| 藍雀回傳合併（富華＋榮安出貨回傳檔 → 一個 CSV） | https://banpeng-crm.github.io/banpeng-tools/return.html | `tools/M4-藍雀回傳合併.html` → 複製成 `return.html` |
| 取消訂單整理（CyberBiz 匯出檔 → 一個 CSV） | https://banpeng-crm.github.io/banpeng-tools/cancel.html | `tools/M4-取消訂單整理.html` → 複製成 `cancel.html` |

改 banpeng repo 那邊再複製過來。`vendor/xlsx.full.min.js` 是 SheetJS 0.18.5（Apache-2.0，授權見 `vendor/SheetJS-LICENSE.txt`），用來讀寫 xls／xlsx。
