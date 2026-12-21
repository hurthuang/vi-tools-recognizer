# 開發筆記

## 背景（2026-11-05）

- 需求：音樂班術科（樂理）試題的譜例要轉點字，原本手打 ABC；試務單位闈場不能用網路。
- 114 南區樂理試題實測（手打 ABC 為準）：
  - homr 0.7：鋼琴譜很準（題組二 96% 音高與節奏全對），但一組超過兩行的總譜（三重奏）會把行數、小節弄亂。
  - Audiveris 5.11：總譜可以；節奏（附點十六分）常錯、和弦漏音、認不出中途換譜號（低一大截）。
  - 兩個工具交叉比對抓到手打的錯：題組一鋼琴左手 5 處、題組二左手 A♯（兩個工具一致、跟手打不同）。

## 做法要點

- **放大**：PDF 內嵌的掃描圖線距只有 8～14 px，Audiveris 會拒絕（「interline too low」）。`prepare.normalize` 估主要譜表線距（取各組最大，三重奏的弦樂譜表比鋼琴小），放大到約 32 px（1～4 倍）。
- **找五線**：每列黑點比例 > 45% 的列當譜線，連續五條等距才算一組（全寬、左半、右半各找一次容忍歪斜）；純文字頁會略過。
- **PDF**：pypdfium2 抽內嵌圖（面積 > 頁面 8%、找得到五線）；沒有就整頁 300 dpi。
- **homr 的路徑**：OpenCV 在 Windows 讀不了中文路徑，homr 在純英文的暫存資料夾跑（`engines._ascii_tempdir`）。
- **編碼**：Windows 預設 cp950，homr 依賴的 musicxml 套件讀 xsd 會錯；一律 `-X utf8`／`PYTHONUTF8=1`。
- **比對**（`compare.py`）：以音高多重集合比每行譜每小節；有手打參考時分「兩個工具一致、跟手打不同」（最可能手打錯）、「三方都不同」、「只有一個工具不同」。行數不同的工具不逐行比對。
- **離線**：已驗證兩個工具都不連網（Python 擋 socket、Java 指向不存在的 proxy，結果與連網相同）。

## 文字辨識（0.2，`app/ocr.py`）

- RapidOCR 3.10（homr 的相依套件，PP-OCRv6 small 模型已在套件裡），250 dpi；114 試題 14 頁離線 19 秒。
- **浮水印**：灰階 >= 200 改白（114 南區的浮水印約 210）。
- **譜例**：PDF 內嵌的樂譜圖範圍＋偵測到的五線（上 4、下 11 倍線距）不辨識，換成「［譜例］」。
- **長行亂碼**：整頁辨識偶爾把長行認成「「：·0」；信心 < 0.9 的行單獨切出來 `use_det=False` 再認。注意 RapidOCR 的 use_det/use_cls 參數會留在引擎上，每次呼叫都要明講。
- **圈號**：黑底 ❶ 常變 0／O 或不見。直排選項：同一組認得出一個以上就依序補齊；題目（問號結尾）下一行以 0／O 開頭當 ①。橫排選項補不了，列入「請對照原稿」。
- **文字層**：這份 PDF 的文字層沒有圈號（符號字型）也沒有譜例標記，所以預設一律 OCR，文字層是選項。

## 建置

```
python -m pip install --target build\site-packages homr==0.7.0 onnxruntime "pypdfium2>=4,<6"
（homr 模型：從已跑過 homr --init 的環境複製 homr\segmentation\*.onnx、homr\transformer\*.onnx）
build\dl\python-3.12.10-embed-amd64.zip（python.org）
build\audiveris\（Audiveris-5.11.0-windowsConsole-x86_64.msi 用 msiexec /a 解開）
build\site-packages\tokenizers（試卷辨識用；從有 tokenizers 0.22 的環境複製 tokenizers 與 dist-info，不需要 huggingface_hub）
build\models\mfd、build\models\mfr（%APPDATA%\pix2text\1.1\mfd-1.5-onnx、mfr-1.5-onnx 的內容）
python tools\build.py --zip
```

## 試卷辨識（0.3，`app/exam/`）

- 來源：E:\Project\agy-work\20261105-mathocr 的試做（19 份數學試卷、2,028 個算式，跟使用者手打版比對）。
- **模型**：Pix2Text 1.5 的 MFD（找算式，YOLO11m）、MFR（算式 → LaTeX），都只用 onnxruntime 跑，不用 torch（551 MB）。
  - `ort_mfd.py` 照 ultralytics 重寫前處理：letterbox auto（只補到 32 的倍數）、INTER_LINEAR、補 114、置中 round(d±0.1)；輸出 (1,6,N)，conf 0.25、類別位移 NMS iou 0.7、max_det 300；再照 cnstd 排序、去重（部分重疊 0.1）。19 份 2,976 個框跟 torch 版 100% 相同。不用 auto（補成正方形）只有 97.3% 相同。
  - `ort_mfr.py`：DeiT 前處理（384×384 bicubic、(x/255−0.5)/0.5）＋ greedy decode；`pix2text_post.py` 是 Pix2Text 的後處理（MIT）。
  - 授權：模型卡寫 MIT，但 MFD 的 ONNX metadata 寫 AGPL-3.0（Ultralytics）；辨識套件本來就是 AGPL。
- **文字**：PDF 有文字層時中文、題號、選項讀文字層（`textlayer.py`，pypdfium2 逐字框，濾淺色浮水印，Symbol 字型私用區對照）；算式框裡其實是一行中文的（「圖（二）」被當算式）改回文字。掃描檔、圖檔用 RapidOCR（跟文字辨識共用引擎）。
- **排版**（`mathocr.py`、`layout.py`）：算式沒包到的括號、數字收進算式；算式頭尾的 , . ; 、依前後文移到算式外（冒號不動，比例式）；自動分區塊（題目、選項、附圖、略過…），頁首頁尾重複的略過；輸出 `\( \)` 寫法。
- **版面調整畫面**（`/exam/`，`app/web/exam/`，MathJax 本機檔）：三欄對照、拖曳改框、數字鍵改類型、排順序、重新辨識一塊、修改文字。資料在 `輸出\<資料夾>\試卷資料\`（pNN.png／json、tNN.json、edits.json），每次修改自動重寫上一層的 `試卷.txt`。
- 19 份試做結果（文字層）：題號 99.1%、選項數 91.7%、算式 1,780／2,028 完全相同、文字 93.5%。
- 速度：一頁約 20～60 秒（MFR 逐字解碼最慢）。
- Windows 上 `ThreadingHTTPServer` 預設 SO_REUSEADDR，第二個辨識套件會綁到同一個連接埠、請求被舊的接走；`server.Server` 改成 SO_EXCLUSIVEADDRUSE，佔用時換下一個連接埠。

## 之後

- 外掛模式：vi-tools 轉換器偵測 `http://127.0.0.1:18760～18779/api/info`，出現「辨識樂譜」按鈕（要加 CORS 與來源白名單；Chrome 會詢問本機網路存取）。試卷的「辨識一塊」已經這樣做了（`/api/ocr`，見下面中繼檔一節）。
- 瘦身（0.2 的 zip 347 MB；0.3 加試卷辨識後 528 MB）。

### 0.3 之後補的（2026-11-06，使用者試用回饋）

- 版面調整畫面加「開啟檔案…」（直接辨識新檔）、「刪除區塊」（Delete；0 是略過），右邊窗格題目、大題前空一行。
- **斷行**（`layout.paragraphs`）：上一行寫到區塊右邊（差不到 1.5 個字高）才接起來，否則保留換行；●①(甲)(1) 這類開頭一定換行。題目區塊比較保守（旁邊有附圖時每行都短）：短行還要句尾是標點、或上一段是項目才斷。19 份分數沒變差（題號 460→462）。vi-tools 的「合併換行」只看文字（標點），這裡有位置資訊，所以在辨識端先處理。
- **表格**（`layout.table_grid`／`table_rows`）：區塊改成表格時，框裡的字全收進來（前端 `claimBox`）。橫線用寬度一半的開運算找；直線長度門檻是 1.5 個列高（框常包到表格外的字，不能用框高）。每列檢查直線有沒有穿過，沒穿過就合併成 colspan。框邊也當線，框邊外、沒有直線穿過的那條是表格外的字（上面的接回題幹）。左右整欄空的拿掉。輸出 `<table border="1">`（使用者手打版的格式），右邊窗格只取格子文字重建表格（不直接塞 innerHTML）。
- **附圖裡的字（2026-11-07）**：`textlayer.page_layer` 每頁各自判斷有沒有文字層（少於 20 字＝掃描頁，整頁用 OCR）；有文字層的頁，內嵌圖片範圍（`image_regions`，頁面 0.3%～60%）裡、文字層沒有字的 OCR 行保留（tNN.json 的 `keep_ocr`，項目標 `src='ocr'`）。夠大的內嵌圖片直接當附圖，圖裡的字、旁邊 60 px 內的短標籤、100 px 內 3 字以下的標籤（地圖上的「(丁)」）都歸附圖；第二輪用加上標籤後的範圍收直排座標軸名稱。右邊窗格用灰字顯示圖中的字（`seg.hint`，不輸出；勾「圖裡的字也放進題目」或 E 改寫才輸出）。
- **圖片上的對話框（2026-12-05，115 模擬考數學第 22 題漫畫）**：疊在內嵌圖片上的文字層，原本只有中文 6 字以內、全長 10 字以內才收進附圖，比較長的對話框（「好的，收您這些錢，」）被留在題目裡。`auto_blocks` 加一條：文字層整行在圖片框裡（外擴 4 px）就是圖的字，不管多長；圖片蓋住大半頁（掃描頁底圖）、題號、選項不算。`_fig_labels` 用 `group_labels` 把同一個對話框的幾行併成一句（同 vi-tools `vtdoc-build.js groupLabels`：上一行五字以上含國字、下一行左邊對齊、緊接、字一樣大；上下重疊的算同一排，排內由左往右）。56 份以前辨識過的試卷資料重新分區塊，文字與附圖標籤都沒變。
  - 實際資料：113～115 青年／複習試卷與 115 補充教材 PDF 全部有文字層，附圖幾乎都是內嵌圖片而且多半有字（地理 8／9 張、自然 12／14、補充講義 7／7）；使用者手打版常把附圖內容改寫成文字（氣候資料、表格、地名選項）或標「此題型盲生不適合作答」。
  - 19 份數學卷：附圖 53→55、選項數 424→425、算式 1,778→1,777，其他不變；掃描頁（3b5、mock 共 3 頁）改成整頁辨識。
- 斷行規則補充：「圖」「表」結尾的下一行「(四)」不是項目；「甲、冬季…」是項目，「甲、乙兩人」不是。題幹中間的 (Ａ)…(Ｂ) 不一定在最後一段也會拆。跨頁接續（`page_continuations`）：一頁第一塊是文字、上一頁最後是題目或選項，就接回上一行。
- **英文字間的空格（2026-11-15，115 會考英語）**：`chars_of` 原本丟掉所有空白（含 pdfium 自動補的），英語卷單字全部黏在一起（AmandawantstomakefruitteabyfollowingThe…）。現在記下每個字前面有沒有空白（`Ch` 是 tuple 子類別，多一個 `sp`；其他地方照舊當 tuple 用），`spaced` 在一行裡插空格字元（也放進 `chars`，`mathocr.tokens_of`／`render_line` 才保得住）：沒有中文的行照英文規則（字母前、字母後的數字、開引號／括號前；數字跟數字、逗號前不補）；有中文或全形字的行只在兩邊都是兩個字母以上的英文字之間補（Ice Core、Newton’s cannonball；圖上的標籤 AE L、A O 不補）。16 份數學卷＋115 自然段考＋會考自然、社會、國文重算文字層：只差 Ice Core、Newton’s cannonball、表格裡「3389.5 km」。題組說明「(20-21)」原本被收進下面的大附圖當標籤：收附圖標籤時題組說明不算（`group_not_label`；圖上的【1】【甲】照舊是標籤）。直書頁不受影響。
- **選項後面的題組（2026-11-15，自然卷）**：選項後面的文字行原本一律當選項換行的續行，題組說明「【題組八】」和整篇文章被收進前一題的 (D)。`option_ends`：題組開頭（`GROUP_HEAD`：「【」「題組」開頭；行中有「回答（第）N～M題／N至M題」——會考「閱讀下列敘述後，回答42～43題」「閱讀下列選文，回答第44至45題」「請閱讀以下短文，並回答25～26題」、學校卷「※請閱讀下列敘述後…」；英語單獨一行「(20-21)」「(第31-35題，每題2分…)」；「13-14為題組」。寫法是掃 113～115 會考、103～115 會考考古題、113～114 學校段考 PDF 文字層整理的）、比選項起點靠左 0.8 行高以上（選項縮排、文章從欄邊開始）、或隔了 1.5 行高以上的空白 → 另起一塊。跨頁接續遇到 `GROUP_HEAD` 也不接；前一題沒有選項（非選題）時，題目後面的題組說明也另起一塊。115 會考自然、社會、國文有題組的頁：原本 4 處題組說明連文章併進 (D)，現在都分開。自然卷 11 個題組全部分開；16 份數學卷 8 份有變，都是「請閱讀下列敘述後，回答第 24～25 題」「(後面還有題目)」「－第1/3頁－」從 (D) 拆出來。
- **附圖裡的條列、題組的附圖、亂碼算式（2026-11-15，115 會考英語、自然）**：附圖（傳單、實驗裝置）範圍裡的「1. 2. 3.」題號比前面的題目小（從 1 重新數；大題標題後重新算）→ 改成一般文字（`lists_in_figures`，標 `listed`），不當第 1～4 題，文字照樣輸出（數學卷的優惠專案條列、自然卷實驗步驟也一樣）。附圖的「(請參閱附圖)」原本一律標在前一題：前面是題組說明（`GROUP_HEAD`）或這種條列時改標在那一行（圖屬於整個題組，例如「試回答 21～22 題：(請參閱附圖)」、社會卷表(九)從第 45 題回到 46～48 題組）。線條圖範圍裡整個包住的算式（英語卷漫畫被誤認的 `\begin{cases}…`）收進附圖；框裡有中文句子的是文字框（參考公式），不收。題組說明「(22-23)」每頁都在頂端，不再被當成頁首略過（`repeated_to_skip`）。會考自然「回答48～50題」：算式框蓋到「答」「題」的邊，`in_sentence` 原本要求不重疊，被下面的圖表當標籤收走；現在容許重疊半個行高。撇號 A′：`mathocr.tidy` 加 vi-tools `primeTex` 同規則（`A^{^{\prime}}`、`A^{\prime}` → `A'`，三角形、角的字母可接撇號）。16 份數學卷＋自然段考＋會考自然、社會、英語比較：差異都是上面這幾類。
- **附圖處理方式、刪題（2026-11-07）**：附圖區塊 `how`＝mark（只標記，預設）／figtext（標記＋圖中文字，舊的 `figtext: true` 相容）／text（改成文字，不標附圖；按 E 改寫附圖時自動切成 text）／none。題目區塊 `drop: true` → 「N. 「此題型盲生不適合作答」」，後面的選項、文字、附圖都不輸出；`render(drops=[])` 收集、`drop_report` 依大題寫 刪題說明.txt（大題標題的「每題 N 分」算分數；整個大題刪光寫「刪除全部」）。
- **自動表格**：附圖候選（向量或內嵌圖片）有 ≥3 條橫線、≥3 條直線，而且格子 60% 以上有字、不是只有 A、甲、∠ 這種頂點標記（`table_like`）→ 直接當表格、框裡的字全收。19 份數學卷自動轉了 20 個表格、沒有幾何圖誤判；多標附圖 124→115、文字 93.4%→93.6%。地理卷第 2 題的氣候表（文字層畫的表）數字全對。
- **符號裝飾列**（`DECOR`）：三個以上的 (●)(⊗)(♣)… 連在一起拿掉，整行只剩符號的略過。
- **附圖→觸圖（2026-11-07）**：`layout.tactile_figures` 找出輸出方式是 mark／figtext、不在刪掉的題目裡的附圖（標題「第N題」＋圖說，同一題多張加「圖2」）；標籤是框裡的字（算式用 `tex_plain` 轉成 30°、1/2 這類文字，16 字以上、圖說不放）。`review.export_tactile` 每張附圖裁成 PNG（外加 6 px），寫成 vi-tools 觸圖製作的編輯檔 `附圖.tactile`（`pages[].src.{image, labels}`，沒有點陣與紙張，觸圖製作打開時才轉；要 vi-tools `tactile-figures` 分支）。GET `/exam/api/tactile/<資料夾>` 下載，版面調整畫面的「附圖→觸圖（.tactile）」按鈕。地理卷 18 張 790 KB、補充講義 16 張 620 KB。
- **兩欄修正（2026-11-07，使用者回報地理卷「拆分整個亂掉」）**：版面調整畫面拉框新增區塊時，閱讀順序原本只看高度（`box[1] <= 新框上緣` 的都排前面），兩欄時右欄上半部的題目會被插到左欄中間。改成 `newBlockOrder`：排在框住的字或區塊原本最前面的位置；什麼都沒框到就排在同一欄（左右重疊 30% 以上）上方最近那塊後面。自動分區塊：跨兩欄、在頁面上方 1/4 的附圖當頁首（zone 0，扁的改成略過），頁首範圍裡的「二年 班 號 姓名」也排最上面。19 份數學卷多標附圖 115→110，其他不變。
- **表格的輸出方式（2026-11-07）**：表格區塊 `how`＝table（保留 `<table border="1">`，預設）／rows（文字以列為軸：「月均溫：1月 -3.7℃，2月 …」）／cols（以欄為軸：「1月：月均溫 -3.7℃，降水量 3mm」）／mark（只標「(請參閱附表)」，表格下面的字照放）／none。`hrow`、`hcol`（第一列、第一欄是不是標題，沒設＝自動：第一欄不是數字、其他格大多是數字）。`table_text`：合併儲存格的字填到跨的每一格、標題的單位「（℃）」移到數字後面（括號裡有數字的不算單位）、重複的標題列（1～6 月、7～12 月兩段）接成一張、兩層標題列（左上角空白）合成「價格 中杯」。附圖和表格互換類型時清掉 `how`。vi-tools 的 html-table.js（分支 `html-tables`）用同樣的規則，改一邊要一起改。19 份數學卷分數不變。
- **table_text 的規則（2026-12-21 改，同 vi-tools html-table.js，agy、codex 兩輪審查 24 張真實考卷表格）**：整列只有一格、跨滿整列的表名、注意事項、聲明抽出來自己一行（上方的放前面、其他放後面）；資料裡跨欄的格子只寫一次，第一格跨好幾欄當這一列的名稱；兩層標題合併只在第一列真的有跨欄格子時做（原本左上角空白的資料列會被吞掉）；第一列、第一欄都是數字（作答格）不當標題，只有兩欄的「名稱｜數值」、第一欄是短標籤（選項、日期）時第一欄當標題；標題只有數字時「0球：2人」，左上角軸名「進球數(球)」的單位接在數字標題後面，這一列第一個數字標題前面帶軸名（「總重：倒入杯數 2：210克，5：330克」），以欄為軸時軸名放行首（「進球數 0球：人數 2人」）；名稱是不帶中文的區間、算式時前面加軸名與單位（「分數 \(0 \sim20\)分」）；數字標題的表空著的標題寫「（空白）：值」、有標題的空格寫「（空白）」、有名稱整列空著寫「名稱：（空白）」（標題是字的表上下合併的空格不寫）；標題和值都是「……」只寫一個；只包一個數字的算式 \(170\) 算數字，單位接不上時標題保留單位；前一項全形句號結尾不加「，」。限制：辨識結果沒有上下合併的資訊，合併的名稱只出現在它那一列。JS（vi-tools html-table.js）和 Python（辨識套件 layout.table_text）32 張真實表、400 張隨機表一字不差；比較程式在 E:\Project\agy-work\20261221-table-text。
- **選項是圖（2026-11-07）**：使用者手打版的寫法是題幹下一行「(選項請參閱附圖)」、不列 (A)～(D)（113～114 點字試卷各科都這樣）。`empty_options`：選項區塊只有字母沒有內容＝選項是圖 → 輸出一行 `OPT_FIG_TEXT`（右邊窗格同樣顯示；按 E 改寫成文字描述就照老師寫的）。`image_options` 找出這種題目，`is_option_figure`（同一頁、離選項字母 150 px 內、不是整個在選項上面）判斷哪些附圖是選項的圖：題幹不再標「(請參閱附圖)」；觸圖匯出時同一題的選項圖合成一頁「第N題 選項」，選項字母 A～D 當標籤放在原位。19 份：選項數 425→430；手打版有寫的 6 題對 5 題（3b3 第 9 題 (D) 混進試卷代碼沒認出），另 7 題辨識套件判斷是圖選項、手打版多半是刪題（此題視障生不作答）。
- **大框收走圖裡的字（2026-11-07，使用者回報 115 三年級段考地理第 1 題）**：老師拉了一個包住四張選項圖的「選項」大框，圖裡的「原料、市場、勞力、技術」被收進選項，輸出「(B) 原料原料市場…」，附圖 0 個項目。`figures_own_labels`（載入 edits.json 與自動分區塊時都跑）：選項框整個包住兩張以上附圖時，框裡落在那些附圖裡的短字（6 字以內、短算式；選項字母、題號除外）還給附圖。只限包住兩張以上附圖，是因為自動框的附圖有時太大、會包到真的選項值（鳳山 3a2「(A) 30°」）。前端 `claim` 同樣規則：拉選項、文字框時，整個包在框裡的附圖保有圖裡的字。19 份分數不變。
- **工具列整理（2026-11-07，使用者覺得按鈕太多）**：上方只留整份用的：首頁、「開啟檔案…」選單（頁碼＋選檔）、試卷、排順序、復原、「重來」選單（重新自動判斷、清除這一頁／全部頁的區塊）、「輸出」選單（複製、存 .txt、附圖→觸圖、標題標籤）。類型 10 個按鈕改成屬性列的下拉選單（`#p-type`，「4 附圖」這樣寫數字鍵），區塊操作（修改文字、重新辨識、套用到所有頁、刪除；選兩塊以上時是合併）也搬到屬性列（`#blockops`，固定的 HTML；跟類型有關的設定在 `#p-extra`）。選單是 `<details class="menu">`：點外面、選了一項、Esc 收起；靠右的選單換行到左邊時往右展開（`.flip`）。快捷鍵不變。清除區塊（新功能）：`data.blocks[cur] = []` 或全部頁，可以復原。

## 辨識進度視窗（2026-11-07）

- `web/progress.js`（首頁與版面調整畫面共用）：`haodianRun(payload, {onPoll})` 送出工作、每秒問一次，`<dialog>` 顯示第幾頁／共幾頁、經過時間、預估剩下（做完的頁平均，扣掉目前這頁已花的時間）、停止。狀態列只在換頁時更新，NVDA 不會一直念；Esc 不關對話框。
- 後端：`Job.progress(done, total)`、`Job.cancel`（threading.Event）、`POST /api/jobs/<id>/cancel`；`review.process`、`ocr.run`、`job.run` 每頁（張）回報進度，設了 cancel 就做完這頁停下，只留做完的頁；一頁都沒做完時狀態是 `stopped`（不算錯誤、不寫 錯誤.txt）。
- 另一份辨識還在跑時（共用 LOCK）會記「等前一份辨識做完…」。

## 直書（2026-11-07）

- `exam/vertical.py`：直書頁在內部轉成「工作座標」（逆時針轉 90 度，欄變成行），分題、兩欄、表格、附圖照舊。rot＝1；畫面 (dx,dy)→工作 (dy, Wd−dx)。`pNN.png` 直立（畫面、觸圖），`pNNr.png` 轉過（找圖、格線），`pNN.json` 是工作座標。`review.api_state`／`handle` 用 `to_client`／`from_client` 在邊界轉換，前端不用改。
- 判斷：文字層前後字往下接多於往右接（`chars_vertical`），沒有文字層看 OCR 行是不是瘦長（`items_vertical`）。
- 文字層：`textlayer.frame` 修正可見範圍原點（出版社 PDF 的裁切框不是從 0 開始，以前字會偏 39 點；橫書也受影響）、頁面 /Rotate 90（Word 直書）換成畫面座標、裁切框外的字（印刷資訊）丟掉。直書頁照位置排字序（`geometric_order`，pdfium 字序是亂的），直書裡橫寫的兩位數上下疊要倒過來；橫寫字串（頁首課名）另成一行（`horizontal_runs`）；行號丟掉（`drop_line_numbers`）；Word 注音字型標正確字注音留下的小字丟掉（`drop_tiny`）。
- 分段：圖上貫穿的分隔線（`walls`，記上下範圍，線沒經過的標題不切）＋所有行都空的直帶（`gutters`，本文／注釋）；auto_blocks 有 walls 時用它分欄。
- 共用改進：⒈→1.、⑴→(1)（`enclosed`）；括號還沒關的行接下一行；大題標題寫滿折行接回去；直書頁「附圖」裡有 3 個以上文字層國字／注音的（注音方格）不當附圖。
- 19 份數學卷：版面分數不變，文字 35296→35314（⑵→(2)）。
- Word 注音字型：「只印注音」的字型（ZhuYinNR）疊在國字旁＝改錯字題錯字旁標的正確字注音，丟掉；單獨的（寫國字題「「ㄉㄨㄥ」瓜茶」）留著輸出國字（點字照讀音轉就是那個注音）。
- 大題標題折行只接一行，而且上一行要寫滿、下一行不是題號／項目；標題框裡多的行照一般文字輸出（以前只輸出第一行，其他行會不見）。
- 打分數：.doc 用 Word 唯讀讀文字（scratchpad doc2txt.ps1，Open 給假密碼、不轉換、讀 StoryRanges，不存檔），存在 E:\Project\agy-work\20261107-vertical\ref；vert_score.py 逐字比對。16 份國語卷（學用）**95.6%**（隨堂卷 88～99%、月考卷 91～98%）。差異多在注音方格題、選詞表格（Word 表格在參考答案裡的位置與順序也不同）。
- 還沒做：注音方格題（使用者說先跳過）、直書掃描檔、課本插圖與裝飾會被標成很多附圖。

## 送到文件整理（2026-11-07）

- 版面調整畫面「輸出」→「送到文件整理」（`sendToVitools`）：先複製到剪貼簿，`window.open(<vi-tools>/pdf-to-accessible.html#from=haodian)`，等對方回 `vitools-ready` 再 `postMessage({type:'haodian-text', name, text, formatted:true})`。vi-tools 位置預設線上版，`localStorage['haodian.vitools']` 可以改（測試用本機副本）。20 秒沒回應就提示貼上。
- 文件整理那邊在 vi-tools `html-tables` 分支（docs/notes/html-table.md）：只收本機來源、開它的視窗送的訊息；已排版時自動調整跳過斷行整理。
- 闈場沒有網路：線上版打不開，要等「文件整理呼叫本機辨識套件」（整合 B）或桌面版。

## 中繼檔 .vtdoc.html（2026-11-07）

- 規格草稿：E:\Project\vtdoc-規格草稿.md（定案後放 vi-tools docs/notes/vtdoc.md）。
- `layout.render_nodes`：render 改成先產生節點 [文字, 標籤, 資訊（kind、頁、區塊、題號、how…）]，`render` 只是把節點接成文字；附圖、表格本身是文字為 None 的節點。56 份試卷新舊 render 逐字相同。
- `exam/vtdoc.py`：節點 → HTML。算式包成 `span.vt-math[data-tex]`，用區塊裡的算式項目對回信心與原卷裁圖；表格用 HTMLParser 讀 `<table border="1">`（辨識套件產生或手打）再輸出 vt-table；附圖裁圖（灰階、長邊 1400、照片用 JPEG）＋圖中文字位置。看得到的文字＝試卷.txt（檢查腳本 scratchpad vt_test.py）。
- 版面調整畫面「存成中繼檔」：GET /exam/api/vtdoc/<資料夾>?images=0|1，前端用 `MathJax.tex2mml` 把每個算式轉成 MathML 再下載；輸出資料夾的那份沒有 MathML。
- 2026-11-08 原卷與位置（vi-tools 規格第 3.9 節）：`?source=0|1`（版面調整「中繼檔包含原卷」，預設勾）。`來源.pdf` 不超過 15 MB 原樣放（base64，`page_map` 記原始頁碼），超過或圖檔來源放每頁灰階 JPEG（長邊 1600）；算式與每個區塊寫 `data-box="頁 x0 y0 x1 y1"`（頁面圖比例，直書用 box_v2d 轉回原卷方向）。測試腳本 scratchpad vt_src_test.py。`meta.omitted`：略過的區塊（skip）、沒被收進任何區塊的字（uncovered，edits.json 手動刪框、縮框之後才有），給 nc 標「要檢查」（vt_omit_test.py 模擬刪框）。輸出資料夾沒有 來源.*（11-07 以前辨識的）時，原卷改放每頁辨識圖。
- **給 vi-tools 的辨識一塊（2026-11-08，`exam/region.py`）**：`GET /api/ocr`（偵測）、`POST /api/ocr`。只有這兩個接受跨來源請求，來源白名單 `VITOOLS_ORIGIN`：線上版 hurthuang.github.io、桌面版 vitools.local、127.0.0.1／localhost；預檢回 `Access-Control-Allow-Private-Network`。送法兩種：圖（`image` dataURL，只用辨識）；PDF（`pdf_sha256`＋`page`＋`box` 比例，辨識套件照 sha256 記住最近 3 份 PDF，沒記住回 `need_pdf`，網頁再連 `pdf` base64 一起送）——PDF 模式跟試卷辨識一樣：整頁 200 DPI 算圖、框裡 MFD／MFR＋OCR、`textlayer.page_layer` 換成文字層、`layout.block_lines` 照區塊類型（`type`：q 題目、opt 選項、其他文字）排成輸出的行（答案欄（ ）、選項拆開、折行接回），算式 `$…$` 換成 `\( \)`；空的算式（bare 沒有英數字）拿掉。`mode=math`：整塊直接 MFR（框只外加 2 px）。直書頁、掃描頁退回只用辨識。數學卷題目一塊約 1 秒（第一次載入模型 18 秒）。之後桌面版的辨識套件提供同樣的 API。測試腳本 scratchpad ocr_api_test.py、ocr_api_test2.py。
- **辨識純文字（2026-11-08）**：`/api/ocr` 多 `mode=text`：`mathocr.raw_items(img, math=False)` 不跑 MFD（國語、社會卷 MFD 常把一般字當算式），PDF 有文字層照樣讀文字層；`GET /api/ocr` 的 `ocr` 清單多 `text`。
- **給 vi-tools 的整份辨識（2026-11-08，`/api/doc`）**：vi-tools 版面整理直接開 PDF／圖檔時用。`POST /api/doc {name, data, pages}` → `{id}`（試卷模式的工作，`Job.from_vitools`；PDF 順便 `region.remember_pdf`，之後辨識一塊不用再送）；`GET /api/doc/<id>` 進度（state、done、total、eta、log 最後 5 行）；`GET /api/doc/<id>/vtdoc` 中繼檔（`review.export_vtdoc`，含原卷與位置，沒有 MathML）；`POST /api/doc/<id>/cancel`。CORS 白名單同 `/api/ocr`；`GET /api/ocr` 回 `doc: true` 讓 vi-tools 知道有這個功能。上限 200 MB（base64 JSON）。只收 PDF 與圖檔（Word 在 vi-tools 自己讀）。測試 scratchpad doc_api_test.py：鳳山 2b1 第 1 頁 26 秒、81 個位置、31 個算式；別的來源 403、docx 400。
- 送到文件整理改成連中繼檔一起送（postMessage 的 vtdoc 欄位），文件整理改完可以「存回中繼檔」。新分頁要在按下去的當下開（不然會被擋），剪貼簿也要在開分頁前開始寫（開了新分頁這頁就失去焦點），等「vitools-ready」的監聽在開分頁時就掛上。

## 算式整理：夾中文、被斷行切開（2026-11-08）

- `mathocr.split_cjk`：MFR 把中間的中文一起辨識成一個算式（`2 \frac{1}{3} 是 4 \frac{1}{9}`），`edge_punct` 先拆開，中文變成文字 token（位置照字數比例分）。只看最外層，`\frac{甲}{乙}` 不拆；`\text{是}` 內容全中文也算文字。不拆的話點字裡後一個算式少了數字記號。
- `vtdoc.join_tail`：原卷斷行把算式切開（`\sqrt{48\frac{8}{9}}` 換行 `<7`），算式後面緊接「< > = ≤ ≥ ≠＋數字或單一字母」收回算式；`inline` 對回辨識結果時完全相同的優先，其次辨識結果是開頭的。
- vi-tools 那邊同規則（vtdoc.js `splitCjk`、`joinTail`、`splitMathEls`），nc 開舊的中繼檔時也會整理。

## 文字辨識不做方向分類（2026-11-09）

- `ocr.py`、`exam/mathocr.py` 呼叫 RapidOCR 時 `use_cls=False`。方向分類會把正常的行誤判成顛倒、轉過去認成亂碼（例：「1.（）△ABC中，若∠A=…」變成「1)()=(+)=())=（))」）。
- 19 份試卷第 1 頁（200 DPI 圖，PDF 文字層當標準答案）：中文召回 96.5% → 99.1%、英數 93.2% → 97.5%（E:\Project\agy-work\20261108-ocr-web）。
- 代價：整頁上下顛倒的掃描檔不會自動轉正，要另外處理。

## 公開前整理（0.4.0，2026-11-09）

- 定位：vi-tools 的選裝套件，vi-tools 版面整理是主畫面；自己的首頁上方加「打開 vi-tools 版面整理」，版面調整畫面留著當備用（說明.txt 寫建議改用版面整理）。
- README、說明.txt 改成給老師看（試卷優先、樂譜放後面；Windows SmartScreen 放行、開機自動開、隱私）；repo 加 `LICENSE`（GNU 官方 AGPL-3.0 原文），`dist-files/授權/homr_LICENSE.txt` 原本的 &lt; &gt; 亂碼一起換成官方原文。
- 記憶體：剛開約 40 MB（工作集），辨識試卷後約 1 GB（模型載入後不釋放）。
- 第一版一包完整版（約 528 MB）；之後桌面版（0.5.0）會在同一資料夾找到辨識套件、用到才在背景啟動。

## 0.4.1（2026-11-10）

- `app/word.py`＋`POST /api/word`：用這台電腦的 Word（PowerShell COM，不顯示、唯讀開、給假密碼避免卡在密碼框）另存 PDF（17），.doc 另外存 .docx（16）；同一時間只轉一個。`GET /api/ocr` 多回 `word`（登錄檔有沒有 Word.Application）、`music`。實測 docx→PDF 7～9 秒、.doc 6～7 秒，PDF 頁數跟原本的一樣。
- 試卷版：`tools/build.py --exam`（dist\exam\，不放 Audiveris、homr，zip 約 300 MB）。`engines.music_available()`；試卷版選樂譜回錯誤，首頁樂譜選項變灰。

## 0.4.2：辨識一塊譜例 `/api/omr`（2026-11-11 做好，11-12 發佈）

- 給 vi-tools 文字辨識頁（ocr.html）的「樂譜」模式：老師截一段譜例，網頁送來，辨識成 MusicXML 再送到音樂點字。以後點字樂譜、版面整理的譜例也可以用。
- `app/omr_region.py`：`POST /api/omr {image（base64／dataURL）, engines?}` → `{results:[{engine:'homr'|'audiveris', musicxml | error, sec}], spacing, scale, sec}`。先估譜線間距（長度 ≥ 寬 30% 的細橫線、五條等距），放大到線距約 20 像素（最多 4 倍；找不到譜線就把短邊放大到 600）；Audiveris、homr 各一個行程同時跑（各 300 秒逾時），同一時間只辨識一塊（`_LOCK`）。透明的截圖底色當白色。
- `server.py`：路由、CORS 白名單同 `/api/ocr`；試卷版（沒有 Audiveris、homr）回 409「這是試卷版，沒有樂譜辨識」；`GET /api/ocr` 多回 `omr`（＝`music_available()`），網頁看這個才出現「樂譜」。
- 圖的大小限制（2026-11-11，codex 程式碼審查發現）：解碼前先看尺寸，超過 4 千萬像素回 400「圖太大，請裁小一點」（檔案小、尺寸大的圖解碼後會吃光記憶體）；照線距放大後長邊最多 12,000 像素；壞掉的 base64、不是圖片都回 400。
- 實測（音樂班試題譜例縮成截圖大小）：115 單行旋律 1206×132（線距 9.5 → 放大 2.1 倍）6 秒，兩個引擎音高大致對，homr 認成 4/8、Audiveris 2/4；114 鋼琴譜 844×274（線距 8 → 2.5 倍）10 秒，homr 少很多音、Audiveris 讀到的比較多。仍然只是草稿（方框當小節線、調號常漏）。

## 0.4.3：自己更新程式（2026-11-13 做好、發佈）
- 0.4.0 之後的 0.4.1、0.4.2、0.4.3 都只改了 app\（約 3 MB），整包 300～530 MB 大多是 runtime\（Python 與套件、模型、Audiveris），很少改。所以新版只換 app\。
- Release 多附兩個檔（`tools/build.py --zip` 產生，試卷版、完整版共用）：`vi-tools-recognizer-<版本>-app.zip`（zip 裡是 app/...）、`update.json`（version、runtime、app 的 name／size／sha256）。
- runtime 版本：`tools/build.py` 的 `RUNTIME`（加了套件、換了模型就加 1），寫到 `runtime\runtime.txt`；沒有這個檔＝1。update.json 的 runtime 比裝的大 → 不能只換 app\，回 409 請使用者下載整包。
- `app/update.py`：`status()` 查 GitHub API releases/latest 的 update.json（一小時查一次）；`apply()` 下載 app zip → 核對大小、sha256 → 只收 `app/` 底下、沒有 `..` 的路徑 → app\ 備份成 app.bak\ → 新檔寫進 app\、刪掉新版沒有的檔（寫到一半失敗從 app.bak\ 還原）；`restart()` 用同樣的 Python 再開一個（`--no-browser`，環境變數 VITOOLS_PORT 指定同一個連接埠，`serve()` 最多等 20 秒讓舊的放掉），這個 `os._exit(0)`。命令提示字元開的，新的接著用同一個視窗；桌面版開的留在同一個 Job 物件，app 關掉時一起關（桌面版 StartAsync 先 ping，找得到新的）。
- `server.py`：`GET /api/update`（狀態）、`POST /api/update`（更新；有辨識在跑 → 409），vi-tools 網頁或自己的頁面才可以；`GET /api/ocr` 多回 `update: true`，網頁看這個才出現「更新辨識套件」按鈕。測試：`VITOOLS_UPDATE_API` 指到假的 Release JSON（`E:\Project\agy-work\20261112-subsup\t_update.py`：雜湊值不符、runtime 不夠、正常更新＋重新啟動同一個連接埠、新增／刪掉的檔案、app.bak，10 項全過；網頁按鈕整套也測過）。

## 算式辨識加快、三角形、對話分段（2026-11-13，`mfr-kv` 分支）

- 使用者在 i5-5200U（2015 年筆電，2 核心 4 執行緒）上辨識很久。量 113 複習 3b5（17 頁、286 個算式）：算式辨識裡「一個一個吐符號」的 decoder 占 74%，原本每一步把前面的符號整串重算（decoder_model.onnx 沒有 past key/value）。
- `tools/export_mfr_kv.py`：從 decoder_model.onnx 的權重重建 TrOCR decoder（6 層、d=256；post-LN、learned position offset 2、embedding 乘 sqrt(256)），匯出 `decoder_cross.onnx`（encoder 輸出 → 每層 cross-attention 的 K、V，每批圖算一次，4.8 MB）與 `decoder_step.onnx`（這一步的 token＋前面的 self K/V＋cross K/V → logits＋新的 self K/V，27 MB）。要 torch、onnx，只在打包的電腦跑。
- `app/exam/ort_mfr.py`：models\mfr 有這兩個檔就用（`MFR_KV=0` 切回原版），沒有就照原本的方式。前 30 步 logits 最大差 3e-5；286 個算式結果一字不差。
- 速度（綁 4 個邏輯處理器模擬 2 核心 4 執行緒）：整份試卷 391 → 209 秒（掃描模式 389 → 205 秒），試卷.txt 一字不差；只算 MFR：全速 130 → 61 秒、2 執行緒 243 → 87 秒。剩下的時間 encoder 占多數（沒動）。
- `tools/build.py`：`RUNTIME = 2`（models 多兩個檔，要整包更新），打包前檢查兩個檔在 build\models\mfr。
- `mathocr.tidy`：`{\triangle} A B C`、`\triangle{A B C}` → `\triangle ABC`，`\angle` 同規則（vi-tools vtdoc.js triTex）。
- `layout.paragraphs`：「Kelly:」「Mr. Lin:」「小明：」開頭的行另起一段（`SPEAKER`，vi-tools vtdoc-build.js 同規則）；`join_lines` 英文句尾標點接英文字補空格（「prize!」「The」）。

## 算式裡的逗號、頓號拆到算式外（2026-11-14，`math-punct` 分支）
- 為什麼：MFR 只會寫半形逗號，原卷的「A、B」「AB=8，BC=5」被框成同一個算式時，整段變成數學逗號；朗讀會念「逗號」或不停頓，點字是 Nemeth 逗號，學生也不好一個條件一個條件檢查。
- 規則（使用者 2026-11-14 定）：`mathocr.list_cuts`，在 `render_line`（`split_list_toks`）拆成「算式＋中文標點＋算式」
  - 括號裡的逗號（座標、集合、函數參數）不動
  - 前後兩段都有關係符號（= < > ≤ ≥ ≠ ∥ ⊥ …）→ 拆，用「，」
  - PDF 文字層（`textlayer.page_layer` 的 `math_punct`：每個算式框裡原卷的標點）數量對得上 → 頓號、全形逗號照原卷拆；原卷印半形逗號的列舉（x, y, z, w）不拆
  - 沒有文字層（掃描檔）或對不上 → 每一項都很短（字母、點、線段、角、座標）的列舉猜成「、」
  - 舊的 tNN.json 沒有 `math_punct`，當掃描檔猜
- vi-tools 版面整理單獨辨識一個算式（mfr-tidy.js `splitList`）用同規則的猜法版。

- **題組包成 section.vt-group（2026-12-21）**：題組說明（「閱讀下列敘述後，回答42～43題」「【題組一】」「(20-21)」「試回答 21～22 題」）原本是一般文字，被收進前一題的 section.vt-q（vi-tools 朗讀與音檔分段匯出看不到題組文章，115 自然卷回報）。`vtdoc.group_heads` 找開頭（有「題組」或題號範圍；「單選、多選、每題、配分」的大題說明不算），範圍可以在開頭那行或後面的文章裡（算式寫的 `\(48 \sim 50\)` 也認），有範圍就從開頭包到最後一題；範圍跟實際題號對不上（原卷把 49～50 題寫成「回答 19～20 題」）照題數算；題組打開、還沒到題目前文章裡的範圍句不另開。沒有範圍的開頭至少不再放進前一題。26 份輸出重新產生：純文字一字不差，題組 34 個（會考自然、社會、國文、英語、複習卷、115 自然卷題組一～十一）都包對、沒有空的。比較程式 E:\Project\agy-work\20261221-recognizer-group。
- 同時：辨識成一般文字的大題標題「B. 閱讀題組(36題，每題2分，共72分)」（A./B./一、開頭，有「每題」或「共 N 分」）自成大題 h2，不再放進前一題（115 青年 3a2 自然卷第 14 題）；26 份只有這份的兩行改成大題，純文字不變。
