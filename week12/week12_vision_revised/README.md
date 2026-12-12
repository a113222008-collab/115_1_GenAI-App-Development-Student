# 第12週｜圖片理解與Vision・修訂版App

流程：**圖片 → 本機檢查 → A組成「文字＋圖片」content → 模型回答 → 檢查 → 回看原圖**。
搭配上層檔名含「圖片理解與Vision_課堂簡化版_修訂版」的學生／教師Notebook。原課堂簡化版（`week12_vision_simple/`）保留未改。

## 學生操作

1. 開啟學生Notebook，完成A的`build_image_content`並通過自我檢查，再看一次「送出前預覽」。
2. 把同一個函式貼到`student/app.py`的同名函式；圖片檢查、Schema、API與畫面都已完整提供。
3. 先用預設模式（0次API）：選一張範例並提交，看實際送出的PNG與content結構。這不是辨識結果。
4. 有金鑰後勾選真實API，每次選一張圖、一項任務。下載正常與資訊不足兩筆紀錄，回看原圖完成B。API暫時無法使用時，引用老師的實測紀錄（要標明來源）；兩者都沒有才寫「未測」。

## 範例圖片與音檔

`sample_data/`有兩張虛構英文收據與人工基準（和原簡化版逐位元相同）、6-1用的書桌插畫、6-2用的App截圖，以及12-1選讀用的範例音檔：

| 檔案 | 內容 | 人工基準 |
|---|---|---|
| `receipt_clear.png` | DEMO CAFE、Date: 2026-11-11、三個品項、TOTAL TWD 300 | total = 300 |
| `receipt_missing_total.png` | 同上，但沒有總額那一行 | total = null（不可用品項加總推算） |
| `fixture_manifest.json` | 上面兩張圖的人工基準；老闆姓名、電話、地址都不在圖上 | — |
| `desk_scene.png` | 虛構書桌插畫：筆電、藍色馬克杯、黃色鉛筆、紅蘋果、淺綠便利貼（Quiz on Friday）、窗戶 | 筆電1、馬克杯1、鉛筆3、蘋果2、便利貼1、窗戶1；拍攝城市圖上沒有。用來抽取收據時三欄都應為null |
| `app_screenshot.png` | 虛構Streamlit App「讀書計畫產生器」截圖（繁中）：設定側欄、輸入欄、按鈕、紅色錯誤框 | 錯誤訊息「AuthenticationError：本次未取得可保存結果，請檢查設定或稍後手動重試。」；金鑰欄被遮住，無法確認金鑰 |
| `question_total.wav` | 約4秒的電腦合成語音（Windows內建中文語音）：「這張收據的日期和總額是多少？」 | 只給Notebook 12-1使用，App不讀 |

Notebook從`week12`資料夾開啟時會自動找到這些檔案；Colab請把它們上傳到目前資料夾。繁中、手寫與複雜版面都需要另外用合法圖片實測。

> **✏️ 我的作業圖片**（放在本資料夾，不在`sample_data/`）
>
> | 檔案 | 內容 | 人工基準 |
> |---|---|---|
> | `my_receipt_normal.png` | 自製虛構收據「星期三測試咖啡館 WED TEST CAFE」：日期 2026/12/05、品項 170＋60＋60、合計 TWD 290 | date = 2026/12/05；total = 290 |
> | `my_receipt_missing_date.png` | 同上，但第 2 行沒有日期（資訊不足） | date = null；total = 290 |
>
> 兩張都以 Python Pillow 產生（由 Claude 協助製作），圖下方標示「虛構測試資料，非真實收據」，不含個資。

## 安裝與啟動

沿用Windows／Python 3.14；直接依賴版本在`requirements.txt`。既有環境先確認，不要覆蓋原本的`.venv`。

> **✏️ 我的實際版本與模式**
>
> | 項目 | 內容 |
> |---|---|
> | 任務／模式 | 收據抽取／真實 API |
> | 模型與 detail | `gpt-5.4-mini`、`auto` |
> | Python（本機執行 App） | Python 3.13.17 |
> | Python（Colab 執行 Notebook） | 3.13（依 Notebook 安裝輸出） |
> | 套件（`requirements.txt` 固定） | streamlit 1.63.0、openai 2.49.0、python-dotenv 1.2.3、pillow 12.3.0 |
> | 啟動指令 | `.\.venv\Scripts\python.exe -m streamlit run student/app.py`（在 `week12/week12_vision_revised` 資料夾） |
> | 金鑰 | 放在本資料夾的 `.env`，已被 `.gitignore` 排除，沒有上傳 |

```powershell
cd week12/week12_vision_revised
py -3.14 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\python.exe -m streamlit run student/app.py
```

- 教師版改成`teacher/app.py`。也可從Repo根目錄啟動`python -m streamlit run week12/week12_vision_revised/student/app.py`；範例圖與`.env`依App位置讀取，不受目前目錄影響。
- 部署是選做，步驟沿用[第7週起Git指南](../../week07/生成式AI應用開發_第07週_Git實作教材_學期共用Repo版.md)。Colab只執行Notebook，不架Streamlit。

## 金鑰：本機、Streamlit Cloud與Colab都能執行

App用`read_setting`讀設定：**平台Secrets優先，沒有時讀環境變數，`.env`在啟動時載入成環境變數**。同一份程式不用改，本機與Cloud都能跑。

| 執行位置 | 金鑰放哪裡 | 說明 |
|---|---|---|
| 本機App | 本資料夾的`.env`（由`.env.example`複製） | 學生版、教師版與Notebook共用。也可放`student/`或`teacher/`的`.env`，或用環境變數；兩處都有時以本資料夾的`.env`為準 |
| 本機Notebook | 同上 | 先讀`week12_vision_revised/.env`，再找Notebook所在資料夾往上的`.env` |
| Streamlit Cloud | App設定的**Secrets** | 格式見`student/.streamlit/secrets.example.toml`，寫在最外層，不加區段標題 |
| Colab Notebook | Colab的Secrets，並授權Notebook | 只跑Notebook，不架Streamlit |

部署到Streamlit Community Cloud時：
1. **Main file path**填`week12/week12_vision_revised/student/app.py`（依自己Repo的實際路徑）。
2. 入口同層已附`requirements.txt`（含pillow）；Cloud先找入口同層，再找Repo根目錄，不會往上一層找。
3. 在Advanced settings → Secrets貼上：

```toml
OPENAI_API_KEY = "你的金鑰"
OPENAI_MODEL = "gpt-5.4-mini"
```

真正的`.env`與`secrets.toml`不要提交到GitHub。部署後上傳的圖片一樣會送到OpenAI，請提醒使用者不要上傳個資。

## 本機檢查與圖片處理

- 原檔1 byte～2 MB、每邊1～2048像素；轉成PNG後最多4 MB。這是課堂限制，不是平台上限。
- 實際解碼確認PNG、JPEG、WEBP或單張GIF，不相信副檔名；拒絕動畫、多影格、損壞或超限的圖，不自動裁切或縮圖。
- 依EXIF轉正、透明處補白底，另存新PNG，不保留原本的EXIF與文字metadata。畫面裡的資料仍然存在。
- 預覽與送出的是同一張PNG；紀錄保留原檔與送出PNG各自的SHA-256。Base64不是壓縮、加密或Embedding；畫面只顯示開頭。

## 兩種任務

| 任務 | 輸入 | 輸出與檢查 |
|---|---|---|
| 圖片問答 | 自己寫問題（1～300字元）；選「書桌場景範例」或「App截圖範例」時，預設問題換成6-1描述題或6-2截圖題 | 文字回答；拒答、未完成、空白都不保存。內容要人回看原圖核對 |
| 收據抽取 | 固定任務（畫面不顯示問題欄） | strict JSON Schema五欄：merchant、date、total、visible_text、warnings。看不到填null並寫原因；total不由品項推算 |

- 每次有效提交最多1次Responses；只有勾選真實API才傳送圖片。沒有Files API或Vector Store操作。
- `max_retries=0`、`timeout=60`、`max_output_tokens=1200`、`store=False`。逾時不保證服務端沒處理、沒收費。
- 新提交先清掉舊結果；切換任務、圖片來源或模式、按清除、送出失敗都會移除結果。表單裡換圖、問題或detail要重新提交。rerun、展開區塊與下載都不會再呼叫API。
- 下載的`vision_record.json`含任務、問題、detail、模型、檔名、兩種SHA-256、尺寸、結果與usage；不含原圖、Base64或金鑰。原圖請另外保留供B核對。
- 下載後把`vision_record.json`和原圖一起放到Notebook所在的資料夾（Colab拖進左側「檔案」窗格），執行10-1讀回格：用SHA-256確認原圖就是這份紀錄送出的圖，再列出結果。用範例圖時從`sample_data`複製過去。0次API。
- 格式通過仍要回看原圖：visible_text也是模型寫的，可能和值一起抄錯。

## 選讀：用說的問收據（Notebook 12-1）

App沒有錄音功能，語音的部分只在Notebook做：範例音檔 → `gpt-transcribe`轉成文字 → 用修正表確認錯字 → 沿用同一個`ask_vision`問清楚收據。
- 兩個開關`RUN_TRANSCRIBE`、`RUN_VOICE_QA`預設False；預設使用離線示意文字（刻意放一個同音錯字），不是辨識成果。
- 想用自己的聲音：手機錄一句關於收據的問題（m4a、mp3、wav都可以，最多25 MB），放到Notebook所在的資料夾，改`VOICE_FILE`。只錄自己的聲音，不放個資。本資料夾的`.gitignore`已排除wav／m4a／mp3，避免把錄音推送到GitHub（範例音檔除外）。
- 把回答唸出來（語音合成）不寫程式：OpenAI現有的語音合成模型將於2027-01-06停用，詳見Notebook 12-1與教師導讀。

## 請求次數

| 動作 | 請求次數 |
|---|---|
| App本機檢查與送出前預覽 | 0次 |
| App真實模式，每次提交 | 1次Responses |
| Notebook第6節圖片問答（老師示範2題） | 2次 |
| Notebook 6-1一般圖片描述（老師示範2題） | 2次 |
| Notebook 6-2截圖理解（老師示範2題） | 2次 |
| Notebook第7節收據抽取（老師示範2張圖） | 2次 |
| Notebook 12-1選讀（語音轉文字＋圖片問答） | 預設0次；兩個開關都打開時共2次 |

學生正常與不足兩筆共2次（課堂B與作業可共用）；detail選做加1次，額外重跑另記。

> **✏️ 我的實際請求次數**
>
> | 項目 | 次數 |
> |---|---|
> | 作業：App 收據抽取，正常＋資訊不足各 1 次 | 2 次（input 各 1,267 tokens；output 211、157） |
> | 課堂示範：Notebook 第 6、6-1、6-2、7 節各 2 次 | 8 次 |
> | 額外：App 圖片問答、範例收據（`vision_record.json`） | 1 次 |
> | detail 比較、語音選讀（12-1） | 0 次（未做） |
> | 合計 | 11 次 |
>
> 改滑桿、rerun、下載紀錄與 10-1 讀回都沒有再呼叫 API。

## 教師實測紀錄（API出問題時的備援）

老師課前在Notebook第6節、6-1、6-2與第7節開啟`RUN_VISION_API`、`RUN_SCENE_API`、`RUN_SCREEN_API`與`RUN_RECEIPT_API`實跑（共8次），再開啟第8節的`SAVE_TEACHER_RECORD`，就會在Notebook資料夾存下`teacher_vision_record.json`（日期、模型、送出圖片的SHA-256、回答或抽取結果與usage，不含金鑰、原圖或Base64）。
學生都用自己的金鑰實跑；額度、權限、網路或限流出問題時，把這個檔案發給學生，放在Notebook所在資料夾即可讀取，也可拿來對照自己的結果；第9節的逐欄對照也能用它。學生在B表要標明「教師實測紀錄」。本資料夾不附這個檔案，因為它必須是真實執行的結果。

## 練習與作業

- A是唯一的程式實作；B是回看原圖判讀：看錯、補造、格式失敗、合理看不到要分開記。核心150分鐘＋休息10分鐘＋排障20分鐘。
- 課後45～60分鐘：同一個App選問答或抽取，換一張自己製作或有授權、沒有個資的圖片；交學生Notebook、App、原圖、正常與不足兩份紀錄與README。至少核對一個日期或數字及它在原圖上的位置，以及一個錯誤或邊界的處理與重測。
- 評量40／30／20／10：A與輸入、B證據、錯誤修正、可重現與反思。不需要部署、OCR或雲端資源。沿用整學期Repo與既有表單，教師答案不隨學生包發放。

### ✏️ 我的作業紀錄

**繳交檔案：** `student/app.py`（已完成 A：Base64 編碼、組 data URL、回傳「文字＋圖片」兩個 dict）、`my_receipt_normal.png`、`my_receipt_missing_date.png`、`vision_record_normal.json`、`vision_record_missing_date.json`、上層的學生 Notebook（A 自我檢查、課堂 9-1 B 表、作業 B 表、10-1 讀回、邊界測試）與本 README。`vision_record.json` 是額外一筆範例收據的圖片問答紀錄，不屬於作業主要兩筆。B 表全部使用我自己的 API 結果，沒有引用教師實測紀錄。

**1. 正常與資訊不足各一筆（回看原圖後的判斷）**

| 圖片 | 預期 | 模型實際 | 判斷 |
|---|---|---|---|
| `my_receipt_normal.png`（正常） | date = 2026/12/05、total = 290 | merchant = WED TEST CAFE，date = 2026/12/05，total = 290，visible_text 七行都與原圖相同 | 正確。merchant 只取英文名，原圖第 1 行中英文並列，屬合理寫法 |
| `my_receipt_missing_date.png`（資訊不足） | date = null 並寫原因，total = 290 | date = null，warnings 寫「圖片中未見明確日期，因此 date 無法確認」；total = 290 | 合理看不到（date）；沒有補造日期 |

兩份紀錄都用 Notebook 10-1 讀回，原圖的 SHA-256 與紀錄相同（`36142faf…`、`9b9e0060…`）。通過只代表紀錄對得上圖，內容是否正確由我回看原圖判斷。

**2. 人工核對一個日期與一個數字（含原圖位置）：** 正常版的日期在第 2 行「日期：2026/12/05」，總額在第 6 行「合計 TWD 290」，兩者都與模型相同；品項 170 ＋ 60 ＋ 60 ＝ 290，與合計一致。缺日期版的第 2 行是空白，沒有日期。

**3. 一個邊界的處理與重測**

- 預期：空白問題、`detail="ultra"` 都在組 content 時被擋下，不送出請求。
- 實際（假圖，0 次 API）：空白問題 → `ValueError`「問題須為1至300字元」；`detail="ultra"` → `ValueError`「課堂只選auto、low、high」。
- 處理：不需要改程式，輸入檢查在 `build_image_content` 前段就會停止。
- 重測：改成合法輸入（「圖中有什麼？」、auto）後正常組出兩個 dict，印出「重測通過」。

**4. 未測項目與限制**

- 未測：detail 設為 low／high 的比較；Notebook 12-1 語音轉文字與語音問收據；手寫、複雜版面與真實拍攝的收據；Streamlit Cloud 部署。
- 只測了兩張虛構圖，樣本很少，不能據此推論整體準確率。
- 格式通過不代表內容正確；`visible_text` 也是模型寫的，可能和欄位一起抄錯，所以日期與總額都要回看原圖。

**5. 反思：** 這次兩筆都沒有看錯或補造，缺日期那張也正確填了 null，不過原因是圖片簡單、字很清楚。我覺得最重要的習慣是：不要因為 JSON 格式通過就當成正確，還是要自己回看原圖，確認日期在第幾行、總額和品項加總是否一致。

## 重建與驗證

教師重建與檢查（Repo根目錄）：

```powershell
python -X utf8 scripts/build_week12_revised.py
python -X utf8 scripts/verify_week12_revised.py
```

重建會產生雙版Notebook／Markdown、雙版App、設定範本，並從`week12_vision_simple/sample_data`逐位元複製範例圖；不覆蓋本README與教師導讀，也不呼叫API。書桌圖由`scripts/make_week12_scene_sample.py`、App截圖由`scripts/make_week12_screenshot_sample.py`、範例音檔由`scripts/make_week12_voice_sample.ps1`各另外產生一次，build不會覆蓋。已測與未測範圍見[教師導讀](../第12週_課堂簡化版修訂版_教師導讀與修訂紀錄.md)；其他送圖方式的詳細比較見原版[方法比較](../week12_vision_simple/實作方法比較與建議.md)。

官方說明：[Images and vision](https://developers.openai.com/api/docs/guides/images-vision)、[Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs)、[GPT-5.4 mini](https://developers.openai.com/api/docs/models/gpt-5.4-mini)。
