# 每日短訊查核紀錄：2026-12-19（4 則，含補登 2 則）

> 每日短訊例行作業，由排程觸發，在每日短訊專用 session 執行。今天週六，候選池沿用 `2026-12-18_2026-12-24.json`。
> - **檢索：** 三個子代理分頭執行（國際研究、國際政策、臺灣中央來源），判讀由本 session 複核。每個來源原則上只查一次，例外見下。
> - **查詢時間：** 2026-12-19T00:23Z–00:50Z（UTC）。
> - **請求紀錄：**
>   - 都沒帶 email 或 mailto，沒換 User-Agent，沒用無頭瀏覽器。
>   - Wiley、MDPI、SAGE、SSRN 回 403，Elsevier 只回轉址腳本，unesdoc PDF 回 403，都未繞過。
>   - 例外：韓國教育部列表與單篇頁、附件多次 curl 連線錯誤（rc=35）後才取得，逐次記錄；為版本比對重讀中教審 101 第 24 回與 002 第 166 回資料；另有兩次 HEAD 檢查 Last-Modified。
> - **結果：國際 2 則，臺灣 0 則。** 知識庫 KB-2026-0693、0694（候選 W2026-12-18-A07、A08）。
>   - D20261219-01 Discover Education〈Exploring the use of a customized AI chatbot to support self-regulated learning in high school mathematics classrooms〉（A，作者摘要型）
>   - D20261219-02 Journal of Computer Assisted Learning〈Enhancing Computational Thinking and Academic Achievement With Generative Artificial Intelligence and Personalized Recommendations〉（B，書目型）
> - **第二輪：** 隔離子代理逐句對照原文，同一模型，非獨立審閱。
>   - 01 需小修：依範圍準則「學生以 AI 自主學習的策略與自我調節」及「兩者兼有時判 A」，由 B 改判 A，分類理由補 S-LRN「AI轉化自我、共同與社會調節」；摘要「少有研究」改「所知甚少」。
>   - 02 通過；範圍說明補「另 4 班為對照組」。另依發布閘門（中文譯名不得含「推薦」），譯名「個人化推薦」改為「個人化推送」。
> - **GitHub：** 本 session 的 git 推送仍回 403；依管理者 12-05 指示，經管理者帳號的 Composio GitHub 連線提交、開 PR 與合併。
> - **前日未決：** 12-18 列的 Asia Pacific Education Review `10.1007/s12564-026-10169-z`（期限 12-18）管理者未回覆，依「今日未回覆則不收」不收。

## 國際

### 研究查詢

| 組 | 查詢 | HTTP | 筆數 |
|---|---|---|---|
| Crossref journal-article | created 12-18～12-19，六組關鍵詞，每組讀前 60 筆 | 200 | 4941／1015／789／807／1150／3468 |
| Crossref proceedings-article | 同上 | 200 | 437／271／262／279／289／892 |
| Crossref 監測 ISSN J01–J53（6 批） | 不帶／帶 AI 詞 | 200 | 2／10／6／43／2／198；2／4／0／8／1／8 |
| 教學代理人 Crossref／OpenAlex／arXiv | 12-12 起 | 200 | 無合格項目 |
| arXiv API 四組、cs.CY／cs.HC 列表 | 12-18 批次（去重 58 筆） | 200 | 12-19 週六無公告批次 |

- Crossref 去重後 695 筆。
- **J32 `10.1007/s44217-026-02597-1`**：Springer 頁 200，Published 18 December 2026。全文寫明美國東南部一所郊區公立學校、無對照組。發作者摘要型，只寫研究缺口、設計、樣本與分析方法，結果不寫入。
- **J06 `10.1002/jcal.70399`**：Wiley 403，首發依 Crossref published-online 2026-12-18。發書目型，列入瀏覽器清單待補摘要。
- **arXiv 2612.28477 與 2612.28468**（同一團隊；美國 7–12 年級 399 名學生的 AI 與職涯看法、37 名教師與生成式 AI 共同反思）：12-18 首次出現在 cs.HC 列表，但 abs 頁 Submission history 的 v1 為 2026-10-06。本刊既有 arXiv 各則都以 v1 提交日為首發日，依此已超過 7 天，不發，列管理者決定。
- **回查：** J40 EduAIF、J20 tate、J04 BJET、J52 Behavioral Sciences 都沒有變化（J52 的 MDPI 頁仍 403）。
- **注意：** Educational Psychology Review 12-18 刊出撤稿聲明 `10.1007/s10648-026-10247-z`，撤回 `10.1007/s10648-026-10217-5`（AI 介入後設分析）；該文只出現在 10-09 篩選暫存檔，未進知識庫或刊物，不需更正。

### 政策查詢

| 來源 | HTTP | 命中 |
|---|---|---|
| GOV.UK DfE／Ofqual／Ofsted、全站 AI 搜尋 | 200 | Oak 職能與經費（邊界，見下）；其餘 C |
| DfE 諮詢網站 | 200 | 無變動 |
| Federal Register | 200 | 12-18 期 ED 0 筆；public inspection 有 Upward Bound 競賽公告（邊界） |
| MEXT RSS、報道発表 | 200 | 無 AI |
| 中教審 002／004／101／129、總會、chukyo3 | 200 | 初中分科會第 156 回（12-18）轉載答申案，與 12-07 版實質相同；第 146 回總會會前資料未上網 |
| 中國教育部、中國政府網 | 200 | C |
| 香港新聞公報 | 200 | 12-18 全日無 AI；12-19 讀取時尚無稿 |
| 韓國教育部 보도자료 | 200（第 5 次） | 108102、108115 補讀都判 C；108116 後無新稿 |
| KICE、KERIS | 200 | C |
| UNESCO newsroom | 200 | 特別大會預告（邊界） |
| Eurydice | 200 | 塞爾維亞 AI 素養框架，原頁 2026-06-26，已過 7 天，轉月報背景 |

- **英國 DfE〈Oak National Academy: strategic remit and funding〉**（12-18）：主體是 Oak 的職能與經費，AI 只散見數段。建議 C、不發，列管理者決定。
- **美國 Federal Register 2026-25945 Upward Bound 競賽公告**（public inspection 12-18）：AI 只是引用既有五項優先事項之一。建議 C、不發。
- **UNESCO〈Extraordinary Session of UNESCO's General Conference …〉**（12-18）：會議預告，不是政策，不發。實質文件（unesdoc pf0000400075、pf0000399997）回 403，列瀏覽器清單。
- **中教審初中分科會第 156 回**：答申案為 12-07 版轉載，已發 D20261209-01，不另發；學校安全推進計畫議論整理中 AI 只占少數條目，C。
- **韓國 108102（學生參與論壇）**：AI 只出現在學生提案，C。**108115（青少年國會）**：無 AI，C。
- **E5a：** 12-12～12-19 未漏收。

## 臺灣

| 來源 | 狀態 | 新筆數（12-18 08:23 後） | AI 命中 |
|---|---|---|---|
| 教育部即時新聞 RSS | 200 | 4 | 2（見下） |
| 國教署即時新聞 | 200 | 1（與教育部重複） | 0 |
| 資科司、師培藝教司、學特司 RSS | 200 | 1／1／1（都重複） | 同下 |
| 行政院公報開放資料 | 200 | 115-12-18 期 17 筆；12-19 未出刊 | 0（院會決定事項 AI 字樣為資安、產業語境，C） |
| 行政院本院新聞 | 200 | 2 | 2，都判 C |
| 國科會、數位部 | 200 | 0／0 | — |

- **教育部〈2026智慧創新跨域競賽／極客挑戰賽聯合頒獎典禮〉**（12-18）：大專競賽，higher_ed，不進每日短訊。
- **教育部〈115年教育部生命教育特色學校、績優人員及短片競賽頒獎典禮〉**（12-18）：主體是生命教育，AI 只是背景語境，C。
- **行政院政府服務獎、台北金融科技展**：公務與金融 AI，C。
- **E5a：** 12-12～12-19 未漏收。

## 需要管理者處理

- **本日新列：**
  - arXiv 2612.28477、2612.28468：依 v1 提交日（10-06）已過 7 天，不發；若管理者認定以 12-18 列表公告日為首發，可於 12-25 前補發（作者摘要型；28468 的學段只見於全文）。
  - CHB Reports `10.1016/j.chbr.2026.101552`（青少年課業依賴生成式 AI）：Elsevier 轉址、Crossref 無日期與摘要；依篇名屬 k12，可能 A。見瀏覽器清單。
  - SSRN `10.2139/ssrn.7829961`（教師端生成式 AI 的全美 K-12 證據）：首次公開日不明，可能有更早工作論文版。見瀏覽器清單。
  - Quaderns d'Italià `10.5565/rev/qdi.711`（清單外；愛爾蘭中學生修訂機器翻譯字幕的 AI 素養試點，12-18）：A、k12，樣本數不明。請決定是否單篇收錄，期限 12-25。
  - IJIET `10.18178/ijiet.2026.16.12.2778`（清單外）、arXiv 2612.24621 Robofest、Revista Interface Tecnológica 兩篇、SN Social Sciences `s43545-026-02031-1`：建議不收。
  - 政策：英國 Oak 職能與經費、美國 Upward Bound 競賽公告，建議都不發；UNESCO 青少年與 AI 數位環境建議書預備研究，見瀏覽器清單。
  - 中教審教育振興基本計畫部會（chukyo18）第 3 回已公告，可能有 AI 內容，是否加入每日讀取，請決定。
- **前日未決：**
  - 12-15 列，期限 12-21，都建議收：European Journal of Educational Research `10.12973/eu-jer.16.1.329`、Frontiers in Psychology `10.3389/fpsyg.2026.2012687`、Early Childhood Education Journal `10.1007/s10643-026-02392-5`。
  - 12-16 列，期限 12-22：Journal of Computer and Education Research `10.18009/jcer.1913777` 建議收；教育部〈從素養扎根到與AI共學〉判不發。
  - 12-18 列，期限 12-23：International Journal of TESOL Studies `10.58304/ijts.261222`、Power and Education `10.1177/17577438261515464` 建議收；arXiv 2612.24037 請決定（期限 12-22）。
  - 12-18 列，期限 12-24：英國 PISA 2025 英格蘭第 2 冊、Hope for Britain。
- **丹麥 UVM 來源網址：** 請轉告編輯 session，改以 /aktuelt/nyheder 為讀取網址。
- **GitHub 權限：** 本 session 推送仍回 403，請管理者重新連結 GitHub（https://claude.ai/connect-github ）。

## 請管理者用瀏覽器處理（2026-12-19）

| 序 | 項目 | 要什麼 | 期限 |
|---|---|---|---|
| 1 | https://doi.org/10.1080/10494820.2026.2774926 （J40 EduAIF；12-13 列，已判 A、k12） | T&F 文章頁摘要截圖或全文 PDF，可直接補發為作者摘要型 | 12-19（今日到期） |
| 2 | https://doi.org/10.1002/jcal.70399 （J06；D20261219-02 書目型；本期新列） | Wiley 文章頁摘要截圖或全文 PDF，可升為作者摘要型 | 12-25 |
| 3 | https://doi.org/10.1016/j.chbr.2026.101552 （J11；本期新列） | ScienceDirect 的 Available online 日期與摘要截圖，或全文 PDF | 12-25 |
| 4 | https://doi.org/10.2139/ssrn.7829961 （SSRN；本期新列） | SSRN 頁的 Posted 日期與是否有更早版本 | 12-23 |
| 5 | https://unesdoc.unesco.org/ark:/48223/pf0000400075 與 https://unesdoc.unesco.org/ark:/48223/pf0000399997 （UNESCO；本期新列） | 文件上網日期與內容（是否談青少年 AI 素養） | 12-25 |
| 6 | 週四政策列表 11 站（12-18 列，網址見 2026-12-18-daily-check） | 12-10 以後與中小學 AI 相關的新項目 | 12-24 |
| 7 | https://doi.org/10.3390/bs16122419 （J52；D20261218-02 書目型；12-18 列） | MDPI 文章頁摘要與 Published 日期截圖，或全文 PDF | 12-24 |
| 8 | https://doi.org/10.1111/bjet.70105 （J04；12-18 列） | Wiley 文章頁摘要截圖，用來判學段與國別 | 12-23 |
| 9 | https://doi.org/10.1016/j.tate.2026.105955 （J20；12-15 列） | ScienceDirect 的 Available online 日期與摘要截圖，或全文 PDF | 12-21 |

## 補登（2026-12-19，管理者決定後）

- **管理者決定：** 2026-12-19 在每日短訊 session 回覆「arXiv 以公告日收」：arXiv 預印本的首發日以公告日（首次列入 arXiv 列表）計，不以 v1 提交日計。請管理者轉告編輯 session，視需要寫入 research/research-tools-guide.md 3.4。
- **補登 2 則**（KB-2026-0695、0696，候選 W2026-12-18-A09、A10；issues.json 加 revised_on，corrections.json 加 daily-2026-12-19-r1）：
  - D20261219-03 arXiv 2612.28477〈How is AI Relevant to My Future Career? …〉（A，作者摘要型）：美國 5 州 5 校 399 名 7 至 12 年級學生，課程前後評分變化不寫入。
  - D20261219-04 arXiv 2612.28468〈NoticeMore: Human-GenAI Co-Reflection …〉（A，作者摘要型）：37 名教師、70 次反思；學段依全文。
- **首發依據：** 兩篇都列在 cs.HC「Showing new listings for Friday, 18 December 2026」的 New submissions 區段（2026-12-19 讀取 200）；abs 頁 v1 提交日均為 2026-10-06。
- **第二輪：** 隔離子代理逐句對照 abs 頁、全文與 cs.HC 列表，同一模型，非獨立審閱。兩則都需小修：03 解讀說明刪去重複句、範圍說明補兩個實施年度與 15 名授課教師；04 範圍說明「非介入研究」改「無對照組」。04 介於 A 與 B 之間（用生成式 AI 支援教師反思並由教師檢核 AI 產出），依「兩者兼有時判 A」判 A。
