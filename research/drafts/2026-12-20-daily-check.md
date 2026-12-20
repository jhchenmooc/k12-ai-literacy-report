# 每日短訊查核紀錄：2026-12-20（8 則，管理者決定後發布）

> 每日短訊例行作業，由排程觸發，在每日短訊專用 session 執行。今天週日，候選池沿用 `2026-12-18_2026-12-24.json`。
> - **檢索：** 三個子代理分頭執行（國際研究、國際政策、臺灣中央來源），判讀由本 session 複核。每個來源原則上只查一次，例外見下。
> - **查詢時間：** 2026-12-20T00:23Z–00:31Z（UTC）。
> - **請求紀錄：**
>   - 都沒帶 email 或 mailto，沒換 User-Agent，沒用無頭瀏覽器。
>   - T&F 回 403，Elsevier 只回轉址腳本，JoVE 回 202 空頁，PsyCraft 只有程式殼頁，都未繞過。
>   - 例外：韓國教育部列表第 2 次才取得（第 1 次 rc=35）；站內搜尋「생성형」連續 5 次 rc=35，讀取失敗。行政院公報開放資料回 521（伺服器無回應），重試一次仍 521，與「只查一次」不一致，照實記錄。
> - **結果（例行檢索）：國際 0 則，臺灣 0 則。** 管理者決定後另發 8 則，見文末「管理者決定後發布」。
> - **管理者決定待確認：** 文獻 session 12-19 轉知管理者對累積待決項目回覆「照建議」。依規則，轉達的決定須管理者在本 session 直接確認才發布；本次作業開始時尚未確認，相關項目未發。
> - **GitHub：** 本 session 的 git 推送仍回 403；依管理者 12-05 指示，經管理者帳號的 Composio GitHub 連線提交、開 PR 與合併。

## 國際

### 研究查詢

| 組 | 查詢 | HTTP | 筆數 |
|---|---|---|---|
| Crossref journal-article | created 12-19～12-20，六組關鍵詞，每組讀前 60 筆 | 200（一組先 429，重試後 200） | 2765／645／431／453／639／2532 |
| Crossref proceedings-article | 同上 | 200 | 40／23／19／21／20／41 |
| Crossref 監測 ISSN J01–J53（6 批） | 不帶／帶 AI 詞 | 200（一批先 429，重試後 200） | 1／19／2／22／2／129；1／6／0／3／1／2 |
| 教學代理人 Crossref／OpenAlex／arXiv | 12-13 起 | 200 | 無合格項目 |
| arXiv API 四組、cs.CY／cs.HC／cs.AI pastweek | 週末無公告批次 | 200 | 12-18 批次無晚到 cross-list；cs.AI 教育相關 5 篇都判 C |

- created 12-20 的部分查詢時幾乎還沒登記，實際只涵蓋 12-19 的登記。
- **J40 Interactive Learning Environments `10.1080/10494820.2026.2779343`**（中學生物課結合 AI 學習媒材與線上線下技術；Crossref published-online 2026-12-18；作者在印尼）：T&F 403，Crossref 與 OpenAlex 都沒有摘要，只能依篇名判讀。以往書目型都至少依出版者存入 Crossref 的摘要判讀 A／B 與學段，只有篇名時判讀依據不足，依「不明維持 hold」不發，列瀏覽器清單。
- **CHB Reports `10.1016/j.chbr.2026.101552`**（12-19 列）：OpenAlex 列出 PsyArXiv 預印本 `10.31234/osf.io/2rafb_v1`，posted 2026-07-01，已過 7 天，不收；自瀏覽器清單撤下。
- **J11 CHB Reports `10.1016/j.chbr.2026.101555`**（西班牙中學教師的學科背景與生成式 AI 使用）、**J01 Computers & Education `10.1016/j.compedu.2026.105827`**（生成式 AI 解釋支持學生配對協作創造力）：Elsevier 轉址、Crossref 無線上日期與摘要，首發日無法確立，列瀏覽器清單。
- **J32 Discover Education `10.1007/s44217-026-02476-9`**（非 LLM 的 AI 課堂工具範圍回顧，12-19）：內容兼含高教與 K-12，不專談中小學，不發。
- **回查：**
  - JCAL `jcal.70399`（D20261219-02 書目型）：Crossref 摘要為 Wiley 寄存，出版社頁仍讀不到，維持書目型。
  - SSRN `7829961`：Crossref posted 只有年份，未找到更早版本；張貼日期仍待 SSRN 頁確認。
  - JEEE `jeee-09-2026-1122`：Crossref published-online 2026-12-21，尚未生效。

### 政策查詢

| 來源 | HTTP | 列表最新 | 新項目 |
|---|---|---|---|
| GOV.UK DfE／Ofqual／Ofsted、全站 AI 搜尋 | 200 | 12-18 | 0 |
| DfE 諮詢網站 | 200 | 無變動 | 0 |
| Federal Register、public inspection | 200 | 12-21 期 ED 只有已處理的 Upward Bound | 0 |
| MEXT RSS、報道発表 | 200 | 12-18 | 0；12-18 大臣會見文字版尚未上網 |
| 中教審 002／004／101／129、總會、chukyo3 | 200 | 無變動 | 0；第 146 回（12-24）會前資料尚未上網 |
| 中國教育部、中國政府網 | 200 | 12-18／12-15 | 0 |
| 香港新聞公報 | 200 | 12-19 全日 17 則、12-20 讀取時 1 則 | 0（無 AI） |
| 韓國教育部 보도자료 | 200（第 2 次） | 12-17（108116） | 0；站內搜尋讀取失敗，〈학교 생성형 AI 활용 가이드〉列表未見 |
| KICE、KERIS | 200 | 12-18／12-09 | 0 |
| UNESCO newsroom | 200 | 12-19 | 1，不發（見下） |
| Eurydice | 200 | 12-18 | 0 |

- **UNESCO〈From principles to practice: Putting AI ethics to work in London and Ljubljana〉**（12-19）：AI 倫理工作坊報導，對象為研究生與技術人員，higher_ed／adult，不發。
- **E5a：** 12-13～12-20 未漏收。

## 臺灣

| 來源 | 狀態 | 新筆數（12-19 08:23 後） | AI 命中 |
|---|---|---|---|
| 教育部即時新聞 RSS | 200 | 3 | 1，誤判（見下） |
| 國教署、資科司、師培藝教司、學特司 | 200 | 0 | — |
| 行政院公報開放資料 | **521**（重試一次仍 521） | 無法確認 | 無法確認 |
| 行政院本院新聞、國科會、數位部 | 200 | 0 | — |

- **教育部〈第八屆高中孝道教育微電影競賽〉**（12-19）：唯一的「AI」是臉書網址字串，與人工智慧無關，C。
- **行政院公報：** 12-19、12-20 是否出刊今天無法確認（伺服器 521），明日補查。
- **E5a：** 12-13～12-20 每日來源未漏收；公報 12-19、12-20 待確認。

## 需要管理者處理

- **請在本 session 直接確認（文獻 session 12-19 轉知「照建議」）：**
  - 依建議要發：European Journal of Educational Research `10.12973/eu-jer.16.1.329`、Frontiers in Psychology `10.3389/fpsyg.2026.2012687`、Early Childhood Education Journal `10.1007/s10643-026-02392-5`（以上期限 12-21）、Journal of Computer and Education Research `10.18009/jcer.1913777`（期限 12-22）、International Journal of TESOL Studies `10.58304/ijts.261222`、Power and Education `10.1177/17577438261515464`（書目型；以上期限 12-23）。
  - 原本沒給建議、需要決定：arXiv 2612.24037（期限 12-22）、Quaderns d'Italià `10.5565/rev/qdi.711`（期限 12-25）。
- **本日新列：**
  - Journal of Education, Society & Multiculturalism `10.2478/jesm-2026-0024`（清單外；羅馬尼亞大學作者，大學前教師對生成式 AI 的看法、做法與倫理觀，質性研究，12-18）：A、k12。建議單篇收錄（作者摘要型），期限 12-25。
  - Convergências `10.59616/conehd.v5i12.3474`（清單外；巴西一所公立學校 48 名教師，會議專刊）：建議暫不收。
  - PsyCraft Journal `10.29228/psycraft.94196`（清單外；伊斯坦堡 20 名中小學校長）：出處品質無法核實，建議不收。
  - IJSIS `10.65339/ijsis.v1.i5.342`：建議不收（新刊、作者研究自己的學校）。
  - JEEE `10.1108/jeee-09-2026-1122`（伊朗小學生 AI 教學結合創業教育）：12-21 線上後再判，只能書目型。
- **前日未決：** 英國 PISA 2025 英格蘭第 2 冊、Hope for Britain（期限 12-24）；BJET `10.1111/bjet.70105` 待瀏覽器確認學段（期限 12-23）；SSRN `10.2139/ssrn.7829961`（期限 12-23）。
- **丹麥 UVM 來源網址：** 請轉告編輯 session，改以 /aktuelt/nyheder 為讀取網址。
- **arXiv 首發日規則：** 請轉告編輯 session，把管理者 12-19 的決定（以公告日為首發日）寫入 research/research-tools-guide.md 3.4。
- **GitHub 權限：** 本 session 推送仍回 403，請管理者重新連結 GitHub（https://claude.ai/connect-github ）。

## 請管理者用瀏覽器處理（2026-12-20）

| 序 | 項目 | 要什麼 | 期限 |
|---|---|---|---|
| 1 | https://doi.org/10.1080/10494820.2026.2779343 （J40；本期新列） | T&F 文章頁摘要截圖或全文 PDF，用來判 A／B 與樣本 | 12-25 |
| 2 | https://doi.org/10.1016/j.chbr.2026.101555 （J11；本期新列） | ScienceDirect 的 Available online 日期與摘要截圖 | 12-26 |
| 3 | https://doi.org/10.1016/j.compedu.2026.105827 （J01；本期新列） | ScienceDirect 的 Available online 日期與摘要截圖，用來判學段 | 12-26 |
| 4 | https://doi.org/10.1002/jcal.70399 （J06；D20261219-02 書目型；12-19 列） | Wiley 文章頁摘要截圖，可升為作者摘要型 | 12-25 |
| 5 | https://doi.org/10.2139/ssrn.7829961 （12-19 列） | SSRN 頁的 Posted 日期與是否有更早版本 | 12-23 |
| 6 | https://unesdoc.unesco.org/ark:/48223/pf0000400075 與 pf0000399997 （12-19 列） | 文件上網日期與內容 | 12-25 |
| 7 | 週四政策列表 11 站（12-18 列，網址見 2026-12-18-daily-check） | 12-10 以後與中小學 AI 相關的新項目 | 12-24 |
| 8 | https://doi.org/10.3390/bs16122419 （J52；D20261218-02 書目型；12-18 列） | MDPI 文章頁摘要與 Published 日期截圖 | 12-24 |
| 9 | https://doi.org/10.1111/bjet.70105 （J04；12-18 列） | Wiley 文章頁摘要截圖，用來判學段與國別 | 12-23 |
| 10 | https://doi.org/10.1016/j.tate.2026.105955 （J20；12-15 列） | ScienceDirect 的 Available online 日期與摘要截圖 | 12-21 |

- 撤下：CHB Reports `10.1016/j.chbr.2026.101552`（有 2026-07-01 預印本，已過 7 天）。
- 已過期移除：J40 EduAIF `10.1080/10494820.2026.2774926`（期限 12-19），轉週報或月報背景。

## 管理者決定後發布（2026-12-20）

- **管理者決定：** 2026-12-20 在每日短訊 session 回覆「6 篇照建議發」，再回覆「arXiv 2612.24037 不收，Quaderns d'Italià 和 JESM 收」。
- **發布 8 則**（KB-2026-0697～0704，候選 W2026-12-18-A11～A18；本期新建頁面）：
  - D20261220-01 European Journal of Educational Research〈Artificial Intelligence Competencies and Perceptions Toward AI Integration Among Islamic Education Teachers in Jordan …〉（A，作者摘要型）
  - D20261220-02 Frontiers in Psychology〈How do the cognitive and behavioral patterns of primary school students with high and low self-efficacy differ …〉（A，作者摘要型；12-15 初判 B，依「學生使用 AI 時的提問、依賴行為」與「兩者兼有時判 A」改判 A）
  - D20261220-03 Early Childhood Education Journal〈Enhancing Kindergarten Teachers’ Generative AI Literacy Through Co-Designed Professional Development …〉（A，作者摘要型；成效不寫入）
  - D20261220-04 Journal of Computer and Education Research〈The Effect of Structured AI-Supported Vocabulary Learning …〉（B，作者摘要型；成效不寫入；B 屬邊界）
  - D20261220-05 International Journal of TESOL Studies〈Pedagogically Customized AI and Teacher-Mediated Scaffolding …〉（A，作者摘要型；成效不寫入）
  - D20261220-06 Power and Education〈Developing and validating the AI literacy instrument for teachers in inclusive STEM education (AILI-TISE) …〉（A，書目型；SAGE 403）
  - D20261220-07 Quaderns d’Italià〈Traduzione automatica e alfabetizzazione all’intelligenza artificiale …〉（A，作者摘要型；義大利文摘要）
  - D20261220-08 Journal of Education, Society & Multiculturalism〈How do teachers keep their pedagogical compass facing generative AI?〉（A，作者摘要型）
- **原文重讀：** 12-15、12-16 列的四篇原存檔隨容器重建遺失，2026-12-20 由子代理重讀出版社頁（皆 200）；Early Childhood Education Journal 全文為付費牆，只用摘要。
- **首發日：** 皆在本期前 7 天內（12-14～12-18）。
- **第二輪：** 隔離子代理逐句對照原文，同一模型，非獨立審閱。01 通過；其餘 7 則需小修：02、06 書目行作者順序照 Crossref；03 中文譯名刪去帶評價意味的「增進」；04 中文譯名改為「字彙成就與學習者自主性」；05 摘要首句照原文語氣、刪去原文沒有的「只」，範圍說明刪去未經證實的「作者為教師研究者」；07 範圍說明改為「摘要未寫有無對照組」；08 出版者改為 Valahia University of Targoviste（Sciendo 為託管平台）。
- **不收：** arXiv 2612.24037（管理者決定）。
- **瀏覽器清單新增：** https://doi.org/10.1177/17577438261515464 （D20261220-06 書目型）SAGE 文章頁摘要截圖，可升為作者摘要型，期限 12-23。
