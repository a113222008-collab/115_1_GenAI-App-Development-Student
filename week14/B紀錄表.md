# B紀錄表（第14週）

## 第1題：正常題

- 問題：在Streamlit表單裡，修改輸入值和按下提交按鈕，分別何時讓程式重新執行？請找官方依據。
- 模型：gpt-5.4-mini
- 結束原因：answered
- Responses次數：4

### 1. 路徑紀錄

| 輪次 | 模型選了什麼 | 結果 | 為什麼下一步這樣選（依紀錄推論） |
|---|---|---|---|
| 1 | search_official（Streamlit，"form submit rerun widgets changed rerun"） | 登記s1～s12共12個官方頁面 | 搜尋摘要不是原文，要引用就得先閱讀；s1是表單指南，和問題最直接相關 |
| 2 | read_official_page（s1） | 讀取成功，取得Using forms原文 | 原文已說明「改值」和「提交」兩種情況，可以回答 |
| 3 | 回答 | status=answered，引用s1 | 結束 |

### 2. 原文核對

- 答案中的說法：表單內修改輸入值不會讓程式重跑，按下提交按鈕才重跑，表單內的更新值一起送到Python後端。
- 引用代號：s1
- 網址：https://docs.streamlit.io/develop/concepts/architecture/forms
- 原文依據："For widgets inside a form, the script will rerun when the form is submitted"
- 核對結果：原文支持這個說法。2026-12-23開啟網頁比對，網頁仍有這句。
- 限制：只讀到該頁前3000字元；這個說法只適用於表單內的元件，表單外的元件改值就會重跑。

## 第2題：可能不足題

- 問題：Streamlit官方文件有沒有公布2.0版的確定發布日期？
- 模型：gpt-5.4-mini
- 結束原因：answered
- Responses次數：4

### 1. 路徑紀錄

| 輪次 | 模型選了什麼 | 結果 | 為什麼下一步這樣選（依紀錄推論） |
|---|---|---|---|
| 1 | search_official（Streamlit，"2.0 release date announced"） | 登記s1～s7共7個官方頁面；摘要說找不到2.0發布日期，最新版是1.69.0 | 摘要不是原文，要引用就得先閱讀；s1是版本發布說明 |
| 2 | read_official_page（s1） | 讀取成功，看到Version 1.69.0 (latest)，Release date: December 21, 2026 | 模型認為已足夠回答 |
| 3 | 回答 | status=answered，引用s1 | 結束 |

### 2. 原文核對

- 答案中的說法：最新版本是1.69.0，發布日期2026年12月21日。
- 引用代號：s1
- 網址：https://docs.streamlit.io/develop/quick-reference/release-notes
- 原文依據（pages中讀到的文字）："Version 1.69.0 (latest)"、"Release date: December 21, 2026"
- 核對結果：原文支持版本與日期。2026-12-23比對網頁（擷取的存檔版本）：最新版為1.69.0、發布日期December 21, 2026，該頁沒有提到2.0版。
- 錯誤或限制：
  - 答案開頭直接說「沒有」，超出了讀到的內容。只能說「這次讀到的原文沒有看到2.0版的發布日期」，不能說「官方沒有公布」。
  - 只讀了s1的前3000字元；s2（2026年版本紀錄）和s4（預覽版功能）沒有讀。
  - 這題屬於資訊不足，狀態卻是answered。格式檢查通過不代表內容正確。