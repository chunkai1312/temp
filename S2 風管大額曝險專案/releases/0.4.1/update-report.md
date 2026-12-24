# 大額暴險申報知識庫 v0.4.1 更新報告

2026 年 12 月 24 日依最新的《永豐金控依金控法第四十六條申報與揭露相關作業說明.pdf》重新封裝 v0.4.1，取代先前的同名安裝包。根目錄與[發布目錄](sinopac-large-exposure-plugin/)中的 Plugin 已同步。

## F19 前 40 大客戶名單

[作業說明](sinopac-large-exposure-plugin/skills/large-exposure-reporting/references/reporting-guide.md) 第 18、24、25 頁列示的單位已一致，均為銀行財務作業中心、永豐金證券及永豐金租賃。

| 頁次 | 與上一包 v0.4.1 的差異 |
|---|---|
| 第 18 頁 | 依新版移除名單中的京城銀行。每月 10 日前上傳、金額以新臺幣千元表示的規定維持原文。 |
| 第 24 頁 | 移除先前標示頁面名單不一致的說明，保留申報步驟。 |
| 第 25 頁 | 名單與第 18、24 頁一致，上傳位置、表格及欄位維持原文。 |

原始 PDF 第 18 頁的「依據」與檔名之間有空白及少量殘留筆畫。已核對畫面，單位名稱、日期及檔名清楚可辨。原始 PDF 保持不變。

## 檢查結果

- 逐頁比對 v0.4.0 與最新 PDF 的文字及畫面。共 27 頁，第 18、24、25 頁有變動，其餘 24 頁相同。
- 5 份來源中僅作業說明同名換版，沒有新增、更名或移除來源。5 份來源均與[來源索引](sinopac-large-exposure-plugin/skills/large-exposure-reporting/references/source-index.md)的 SHA-256 一致。
- 比對前後兩包 v0.4.1，10 個檔案中只有作業說明及來源索引變更。文件路由、回答方式及 QA 引用規則維持原樣。
- [發布驗證](validation-result.json) 通過，錯誤與警告均為 0。已檢查 ZIP 完整性，並在隔離目錄以 Copilot CLI 載入解壓後的 Plugin 及 Skill。
- 本次針對 F19 名單、申報時程、金額單位、上傳位置與表格欄位核對內容，未重跑 11 題離線問答，未部署至 Spade。v0.4.0 及更早的發布版本未變更。

## 檔案識別

| 檔案 | SHA-256 |
|---|---|
| [v0.4.1 安裝包](sinopac-large-exposure-plugin-0.4.1.zip) | `b487c36720c778b9b537f21dc48fdf0979abe201f4cee3184012de282c908474` |
| 作業說明 PDF | `1db9e7368a8556605a094f64d2131f1befa69b367276fe5f6b2ea4041c12cbf3` |
