# 每日短訊查核紀錄：2027-01-01（2 則）

> 每日短訊例行作業，由排程觸發，在每日短訊專用 session 執行；今天週五（元旦），新的一週開始，以 `node research/scaffold-weekly.js 2027-01-01` 建立候選池 `2027-01-01_2027-01-07.json`。
> - **檢索：** 三個子代理分頭執行（國際研究、國際政策、臺灣中央來源），判讀由本 session 複核。
> - **查詢時間：** 2027-01-01T00:24Z–00:40Z（UTC）。
> - **請求紀錄：**
>   - 都沒帶 email 或 mailto，沒換 User-Agent，沒用無頭瀏覽器。
>   - IEEE Xplore 回 202 空頁，IJLA 頁面由網頁程式載入、無內容；行政院公報開放資料回 Cloudflare 驗證頁（403）。都未繞過。
>   - KERIS 보도자료 rc=35，無 HTTP 回應，不屬重試例外，記「讀取失敗」。
>   - UNESCO newsroom 第 1 次 rc=52，重試一次 200，未用 WebFetch。
> - **結果：國際 2 則（研究 2），臺灣 0 則。**
>   - D20270101-01：Frontiers in Education（J29），越南河內國中學生 AI 能力客觀測驗與自陳量表的跨方法比較（A）。
>   - D20270101-02：Technology, Pedagogy and Education（J45），英格蘭中小學生與生成式 AI 協作創作氣候故事（A，書目型）。
> - **arXiv：** Thu 31 Dec 批次已讀（cs.CY 21 筆、cs.HC 24 筆，無 K-12 AI 素養）；00:25Z 時 1-1 批次尚未公告（可能因假期停發）。

## 國際

### 研究查詢

| 組 | 查詢 | HTTP | 結果 |
|---|---|---|---|
| Crossref 關鍵詞 6 組 × journal-article／proceedings-article | created 12-31～01-01，每組讀前 60 筆 | 200 | 合併去重 462 筆，與既有資料相符 34 筆，AI×教育初篩 118 筆 |
| Crossref 監測 ISSN J01–J53（6 批） | 不帶／帶 AI 詞 | 200 | 不帶 AI 詞 25 筆；帶 AI 詞 10 筆 |
| 教學代理人 Crossref／OpenAlex／arXiv | 12-25 起 | 200 | K-12 相關者已併入初篩；OpenAlex、arXiv 0 筆 |
| arXiv API 四組 | submitted 12-24～01-01 | 200 | 7 筆，新見 2 筆，都不是 K-12 AI 素養 |
| arXiv cs.CY／cs.HC pastweek、/new | 12-31、1-1 批次 | 200 | 12-31 批次已讀；1-1 尚未公告 |

- **刊出（監測清單內）：**
  - **D20270101-01** Frontiers in Education（J29）`10.3389/feduc.2026.1996686`：文章頁 Published 31 December 2026（citation_online_date 11-09 為接受日，依 J29 註記不採）；作者摘要型；非介入研究，相關係數等統計結果不寫入。
  - **D20270101-02** Technology, Pedagogy and Education（J45）`10.1080/1475939x.2026.2784368`：Crossref published-online 2026-12-30；T&F 頁 12-31 回 403，Crossref 無摘要；OpenAlex 已補摘要，確認為英格蘭一個小學班與一個中學班共 56 名學生。只發書目型，比照 D20261229-04 以 OpenAlex 摘要句的先例。
- **監測清單內、首發日不明，列瀏覽器清單：**
  - IEEE Transactions on Education（J28）`10.1109/te.2026.3766925`〈A Teacher-AI Synergy Framework and Its Implementation for AI Education in K-12 Schools〉：Crossref 無 published-online、無摘要，IEEE 回 202 空頁。
  - CAEAI（J02）`10.1016/j.caeai.2026.100709`（TAIL）：Crossref 仍無 published-online（issued 2027-06），OpenAlex 只記 2026-12-01。
  - TATE（J20）`10.1016/j.tate.2026.105961`（教師線上社群三年的生成式 AI 討論）：無 published-online、無摘要，觀察。
- **清單外、列管理者決定（見下）：** Adıyaman `1998244`、JETACOMPS `8.4` 與 `8.8`、IJESIM `1849431`、Al Khawarizmi `jfhfe378`、KAER `jss.11.4.22`。
- **清單外、觀察：** Lensa `320-343`（頁面無 Published 日期）、Alifmatika `263-278`（頁面與 meta 日期不一致）、IJTASE `tq1ky726`、JETACOMPS `8.1`（非實證回顧）、Fnon Al-Rafidayn `63805`（學段說法不一）；Insights `6qdtc393`（分量表 α 僅 .15～.16）建議不收。
- **學段或日期不明：** IJLA `97218`（Crossref 只有 2026-12、頁面無內容）、CEJER `17909`（補習班，學段未寫）、arXiv `2612.47427`（非學校情境）、Dniprovsk `156`、Oxford Journal of Student Scholarship（無摘要）。
- **不收：**
  - 大學、師培或成人：Frontiers in Education `1984000`、`2027082`、`2054301`、`2055980`，JCAL `70411`，BJET `70099`，Cogent 三篇，CHBR `101576`，Boğaziçi `1818659` 等。
  - 非實證或學段不明：J Intelligence `0004646039`、IJPHDI `2.2.2`、TRJASW `2015008`、Arshaka `120` 等。
  - poster：epiSTEME `30`（頁面標示 Poster）。
  - C 類或非教育：arXiv `2612.48971`、`47352`、`47473`、`2612.49151` 等。
  - 首發早於 12-25：REVICC `ne27g902`、KHEL `96057`、JATIR `141488`、IJOPER `262` 等。
- **回查：** C&E `105838`、CAEAI `100705`、L&I `102524`、IJER `103186`、IEEE 六篇：Crossref 都未補 published-online 與摘要。

### 政策查詢

| 來源 | HTTP | 列表最新 | 新項目 | 命中 |
|---|---|---|---|---|
| GOV.UK DfE／Ofqual／Ofsted、全站 12-31 全日 | 200 | DfE 12-31 | DfE 3 則統計預告；全站 276 則，教育相關 12 則都不涉 AI | 0 |
| DfE 諮詢網站 | 200 | 無變動 | 0 | 0 |
| Federal Register（ED、ED×AI、"AI literacy"）、public inspection 01-04、01-05 | 200 | ED 2026-26578（已處理） | 0 | 0 |
| MEXT 新着 RSS、報道発表；中教審各部會 | 200 | 無變動（年末年始休） | 0 | 0 |
| 中國教育部、中國政府網 | 200 | 中國政府網 12-31 | 2，非 AI | 0 |
| 香港新聞公報 | 200 | 12-31 全日約 56 則；1-1 讀取時 1 則 | 教育相關 2 則，非 AI | 0 |
| 韓國教育部 보도자료 | 200 | 108207（12-30） | 0 | 0 |
| KICE 보도자료、研究板 | 200 | 無新項目 | 0 | 0 |
| KERIS 보도자료 | **讀取失敗**（rc=35，未重試） | — | 不明 | — |
| UNESCO newsroom | 第 2 次 200 | 29 December 2026 | 2 | 0（1 則邊界，見下） |
| Eurydice | 200 | 12-18 | 0 | 0 |

- **不發：** UNESCO 終身學習研究所（UIL）〈International Day of Education 2027: The Right to Education Throughout Life in the Age of AI〉（頁面 12-28、更新 12-31）：網路研討會預告，對象為成人與高齡學習者（adult），不屬每日短訊類型；月報背景可參考。
- **補查：** MEXT 12-28 大臣會見文字版仍未上網；香港 12-31 全日公報無 AI×教育；韓國 108207 後無新號。
- **E5a：** 12-25～01-01 未見漏收；KERIS 今日讀不到，無法回查。

## 臺灣

| 來源 | 狀態 | 新筆數（12-31 08:24 後） | AI 命中 |
|---|---|---|---|
| 教育部即時新聞 RSS | 200 | 3 | 2（年末假期安全提醒：AI 只在普發現金政策名稱，判 C；公費留學考試錄取：人工智慧只是學門，判 C） |
| 資科司、國教署、師培藝教司、學特司 | 200 | 學特司 1，與教育部 RSS 重複 | — |
| 行政院公報開放資料 | **403**（Cloudflare 驗證頁，連續第九天，未繞過） | 未能讀取 | 未能讀取 |
| 行政院本院新聞 | 200 | 4 | 2（MyData 資安事件、廚餘養豬 AIoT，判 C） |
| 國科會、數位發展部 | 200 | 0 | — |

- **E5a：** 12-25～01-01 RSS 與 HTML 來源未漏收；公報 115-12-23～12-31 期讀不到。元旦連假期間各司署發稿少，下一個工作日留意補發。

## 需要管理者處理

**12-30、12-31 列出、尚未回覆（請一併決定）：**

- EJED（J49）`10.1111/ejed.70992`：建議收書目型（A），期限 1-4。
- arXiv `2612.45142`：建議不收，期限 1-5。IJCRSEE `551-560`、Karaganda `224-236`：建議觀察，期限 1-5。IJMHP `090814`：建議轉月報背景，期限 1-5。Ogma 兩篇、Research Square `rs-12228676`：建議不收。
- 韓國 108206（人文學振興計畫）：建議轉月報背景，期限 1-5。
- CEDTECH `20261`：建議收作者摘要型，期限 1-6。IJOFE `2046840`：建議讀全文確認學段，期限 1-6。Lunday `202612310112`：建議收書目型，期限 1-7。TESOL Communications `tc.261201`：建議不收。
- 荷蘭 OCW 讀取頻率：建議改回每週讀（若同意，請轉告編輯 session）。

**本日新列，都是清單外：**

- **Adıyaman Üniversitesi Eğitim Bilimleri Dergisi（土耳其，DergiPark）`10.17984/adyuebd.1998244`**
  - 內容：19 名首次接受 AI 教育的五年級學生，五週 AI 課程前後以繪圖與訪談了解其 AI 認知（質性介入研究）。
  - 首發日：DergiPark Publication Date 2026-12-31。
  - 判讀：A（S-BAS、S-ETH）、k12；介入研究，前後差異不寫入。
  - 建議：收作者摘要型（只寫設計），期限 1-7。
- **JETACOMPS（波蘭 University of Rzeszów）`10.15584/jetacomps.2026.8.4`**
  - 內容：捷克 11 名四、五年級小學生對 AI 本質、運作、能力與限制的初始概念，探索性先導研究。
  - 首發日：頁面 Opublikowane 2026-12-30。
  - 判讀：A（S-BAS）、k12。
  - 建議：收作者摘要型，期限 1-6。
- **International Journal of Educational Studies in Mathematics（土耳其，DergiPark）`10.17278/ijesim.1849431`**
  - 內容：伊茲密爾 Buca 區公立學校 214 名數學教師的 AI 素養程度與相關因素（關聯調查）。
  - 首發日：DergiPark Publication Date 2026-12-31。
  - 判讀：A（T-BAS、T-ETH、T-PD）；公立學校在職教師，學段未細分，推定 k12。
  - 建議：收作者摘要型，期限 1-7。
- **JETACOMPS `10.15584/jetacomps.2026.8.8`**：捷克一所中學 30 名學生、兩個月 AI 支援評量與回饋的單組前後測。B（S-LRN）、k12；成效結果不可寫入，摘要只剩設計。建議觀察，期限 1-6。
- **Al Khawarizmi（印尼 UIN Ar-Raniry）`10.22373/jfhfe378`**：6 名高二學生用 AI 解數學文字題的描述性質性研究；投稿到刊出僅 11 天。A（S-LRN、S-ETH）、k12。建議觀察，期限 1-7。
- **KAER《사회과학리뷰》`10.48033/jss.11.4.22`**：韓國全國國高中生（NYPI 2024 調查 3,959 人）的生成式 AI 素養與心理福祉。A（S-ETH、S-BAS）、k12；頁面只寫 2026.12，Crossref published-online 12-30，韓英摘要數字不一致。建議觀察，期限 1-6。

**其他待轉告與權限：**

- **請轉告編輯 session：** 荷蘭 OCW 讀取頻率（若管理者同意）。
- **部署：** 12-31 合併 #568 後 Pages 部署因 GitHub artifact 讀取延遲失敗（重跑一次仍失敗）；該次只改 research/drafts，網站內容不受影響，本期合併會重新部署。
- **GitHub 權限：** 本 session 推送主 repo 仍回 403，經管理者帳號的 Composio GitHub 連線提交；受限 repo 可直接推送。

## 請管理者用瀏覽器處理（2027-01-01）

| 序 | 項目 | 要什麼 | 期限 |
|---|---|---|---|
| 1 | https://doi.org/10.1109/te.2026.3766925 （IEEE Transactions on Education，J28；本期新列） | IEEE Xplore 文章頁摘要與 Date of Publication，確認 K-12 學段 | 1-7 |
| 2 | https://doi.org/10.1016/j.caeai.2026.100709 （CAEAI，J02，TAIL；12-31 列） | ScienceDirect 的 Available online 日期；若在 12-25 以後，可發作者摘要型 | 1-2 |
| 3 | https://doi.org/10.1080/1475939x.2026.2784368 （D20270101-02 書目型；本期新列） | T&F 文章頁摘要截圖，可升為作者摘要型 | 1-6 |
| 4 | 教育科學研究期刊 71(4)「AI倫理與治理」專題 https://jories.ntnu.edu.tw/jres/PaperCate.aspx?ItemId=303 （12-31 列） | 篇目、作者、DOI 與上線日；哪些篇以中小學為對象或樣本 | 1-2 |
| 5 | 臺灣期刊瀏覽器清單（12-31 列，見 2026-12-31 daily-check 第 3 項） | 12 月號或最新一期與中小學 AI 相關的篇目 | 1-2 |
| 6 | 週四政策列表掃描與程式讀不到的週四來源（12-31 列，見 2026-12-31 daily-check 第 1、2 項） | 各站 12-24 以後與中小學 AI 相關的新項目 | 1-7 |
| 7 | https://doi.org/10.3390/bs0004777031 （Behavioral Sciences，J52；12-30 列） | MDPI 文章頁 Published 日期與摘要，確認教師學段 | 1-1（今日到期） |
| 8 | IEEE Xplore 文件 11839405、11839271、11839347、11839194 （12-26 列） | 摘要與 Date Added to IEEE Xplore，確認學段 | 1-1（今日到期） |
| 9 | https://doi.org/10.1080/15391523.2026.2780297 （D20261229-04 書目型；12-28 列） | T&F 文章頁摘要截圖，可升為作者摘要型 | 1-2 |
| 10 | https://doi.org/10.1016/j.ijer.2026.103186 （IJER；12-27 列） | ScienceDirect 的 Available online 日期與摘要（確認學段） | 1-2 |
| 11 | https://doi.org/10.1177/01626434261520210 （D20261227-03 書目型；12-27 列） | SAGE 文章頁摘要截圖，可升為作者摘要型 | 1-2 |
| 12 | https://doi.org/10.1002/jcal.70408 （JCAL，J06；12-29 列） | Wiley 文章頁摘要與 7 個教學案例的學段 | 1-3 |
| 13 | https://doi.org/10.1111/ejed.70992 （EJED，J49；12-30 列） | Wiley 文章頁摘要截圖；若管理者決定收，可發作者摘要型 | 1-4 |
| 14 | 行政院公報 https://gazette.nat.gov.tw/ 115-12-23～12-31 期（連續九天程式讀不到） | 教育部與國教署的令與公告標題；重點是 12-23 國教署國際教育經費作業要點修正 | 1-6 |
| 15 | https://doi.org/10.58421/gehu.v5i6.2196 （D20261207-03；12-21 列） | 全文 PDF，核對方法節樣本 | 週報出刊前 |

- **已過期移除（期限 12-31）：** C&E `10.1016/j.compedu.2026.105826`、L&I `10.1016/j.learninstruc.2026.102524`、NBER `w36146`，首發日始終不明，轉月報背景。
