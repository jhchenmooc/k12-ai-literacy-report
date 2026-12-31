# 每日短訊查核紀錄：2026-12-31（0 則）

> 每日短訊例行作業，由排程觸發，在每日短訊專用 session 執行；今天週四，也是本月最後一個週四（加讀月查來源，瀏覽器清單加英國 NEU 與臺灣期刊）。候選池沿用 `2026-12-25_2026-12-31.json`。
> - **檢索：** 四個子代理分頭執行（國際研究、國際政策、臺灣中央來源、週四必查），判讀由本 session 複核。
> - **查詢時間：** 2026-12-31T00:10Z–00:41Z（UTC）。
> - **請求紀錄：**
>   - 都沒帶 email 或 mailto，沒換 User-Agent。無頭瀏覽器只用於回 200 但由網頁程式載入的週四來源（只點 cookie 同意與 Load more 類按鈕）。
>   - Wiley、T&F、EL-IBTIKAR、EDAG Online 回 403；行政院公報開放資料回 Cloudflare 驗證頁（403）。都未繞過。
>   - Lunday（ProxyError）、BIJE（ConnectionError）、RITE（SSLError）各重試一次仍失敗；西班牙教育部、荷蘭 Kennisnet 連線重置（rc=35），三次都失敗，記「讀取失敗」。
>   - 韓國教育部列表與 108206 內頁 connection reset，依例外重試，第 7 次 200。未用 WebFetch。
> - **結果：國際 0 則，臺灣 0 則。** 監測清單內與每日政策來源沒有合格項目；韓國 108206 與清單外研究列管理者決定（見下）。
> - **arXiv：** Wed 30 Dec 批次已讀（cs.CY 11 筆、cs.HC 20 筆，無 K-12 AI 素養）；00:27Z 時 12-31 批次尚未公告。

## 國際

### 研究查詢

| 組 | 查詢 | HTTP | 結果 |
|---|---|---|---|
| Crossref 關鍵詞 6 組 × journal-article／proceedings-article | created 12-30～12-31，每組讀前 60 筆 | 200 | 合併去重 447 筆，AI×教育初篩 149 筆，與既有資料相符 10 筆 |
| Crossref 監測 ISSN J01–J53（6 批） | 不帶／帶 AI 詞 | 200 | 不帶 AI 詞 31 筆；帶 AI 詞 9 筆 |
| 教學代理人 Crossref／OpenAlex／arXiv | 12-24 起 | 200 | Crossref 命中 CAEAI `100707`（概念文，無摘要）；其餘無 K-12 相關 |
| arXiv API 四組 | submitted 12-23～12-31 | 200 | 新見 2 筆（`2612.46110`、`2612.46072`），自動評分基準，判 C |
| arXiv cs.CY／cs.HC pastweek、/new | 12-30、12-31 批次 | 200 | 12-30 批次無 K-12 AI 素養；12-31 尚未公告 |

- **監測清單內：**
  - CAEAI（J02）`10.1016/j.caeai.2026.100709`〈TAIL: Development and Validation of an AI Literacy Knowledge Test for Secondary-School Students and Teachers〉：捷克中學生與教師的 AI 素養知識測驗，A（S-BAS、T-BAS），k12。Crossref 只有 created 12-30、issued 2026-12，沒有 published-online；ScienceDirect 轉址頁無內容，首發日查不到，列瀏覽器清單。
  - EJED（J49）`10.1111/ejed.70994`：534 名 EFL 學習者，樣本學段未寫、作者在師範學院，記 unknown，不收。
  - TPE（J45）`10.1080/1475939x.2026.2784368`：中學生與生成式 AI 協作氣候敘事；Crossref published-online 12-30，T&F 403，Crossref 與 OpenAlex 都無摘要，學段不明，觀察。
- **清單外、列管理者決定（見下）：** CEDTECH `20261`、IJOFE `2046840`、Lunday `202612310112`。
- **清單外、觀察：** IJGGSD `274`、ASSRJ `01.06.07`、JITSS `679`、SIGn JSS `829`；只有 Crossref 摘要者 BIJE `8810`、EL-IBTIKAR `25255`、RITE `45.e6`；IEEE `11845541`、`11850748`（無摘要、無日期）。
- **學段不明：** JEEF `1101`、Abant İzzet Baysal `1991590`、IJRD `ijrdv13n3s134`（含大學教師，比例未寫）。
- **不收：**
  - poster：epiSTEME 11 `31`（`30` 明日確認）。
  - 大學、師培或成人：LEA `105507`、CAEO `100446`、İnönü `2055923`、IOJPE 兩篇、EJED `70984`、`71018` 等。
  - C 類：AIET `100015`、Lifelong Education `13630`（11 年級 38 人，但 AI 只是背景，未測師生 AI 使用）。
  - 品質或出處依先例：IJRIAS `11120161`、IJRISS `101200872`、HRMARS `29764`、AJESS `123595`。
  - 非實證、學段不明或社區服務：Horyzonty Wychowania、Sumy、Memorare、CEF、JPIPK、Scaffolding、Sarwahita、JPM、Soft Measurements 三篇。
  - 首發早於 12-24：PTSE `64`、Japend `283`、JCN `242`、`62071`。
- **回查：**
  - MDPI Behavioral Sciences `bs0004777031`：Crossref／OpenAlex 摘要只寫 rural teachers，學段仍不明，記 unknown（瀏覽器清單續列）。
  - EDAG Online `49`：仍 403，OpenAlex 摘要與 Crossref 相同（小學生成式 AI 初步綜整），維持只能書目型；清單外，不收。
  - IEEE 兩篇、EduLearn 三篇、C&E 兩篇、NBER、CAEAI 100705、L&I、IJER、IEEE 四篇：Crossref 未變。

### 政策查詢

| 來源 | HTTP | 列表最新 | 新項目 | 命中 |
|---|---|---|---|---|
| GOV.UK DfE／Ofqual／Ofsted、全站 12-30 全日 | 200 | DfE 12-30 | DfE 1（workforce MI）；全站 215 則，教育相關 3 則都不涉 AI；AI 查詢 15 則不涉教育 | 0 |
| DfE 諮詢網站 | 200 | 無變動 | 0 | 0 |
| Federal Register（ED、ED×AI、"AI literacy"）、public inspection | 200 | ED 2026-26578（12-30，已處理） | 0 | 0 |
| MEXT 新着 RSS、報道発表 | 200 | 無變動（年末休） | 0 | 0 |
| 中教審 002／004／101／129、總會、chukyo3、chukyo18 | 200 | 無變動 | 0 | 0 |
| 中國教育部 要聞、發布會、文件 | 200 | 12-28；發布會最新 12-04 | 0 | 0 |
| 中國教育部 工作動態 | 200 | 12-29 | 1（AI 賦能高等教育主題活動，higher_ed） | 0 |
| 中國政府網 | 200 | 12-30 | 3，非 AI | 0 |
| 香港新聞公報 | 200 | 12-30 全日 38 則；12-31 尚未上載 | AI 1 則（金融管理局 AI 網安，判 C） | 0 |
| 韓國教育部 보도자료 | 第 7 次 200 | 108207（12-30） | 2 | **1（邊界）** |
| KICE 보도자료 | 200 | 12-31（2028 수능 안내자료） | 1，非 AI | 0 |
| KICE 研究板、KERIS | 200 | 無新上傳 | 0 | 0 |
| UNESCO newsroom | 200 | 29 December 2026 | 0 | 0 |
| Eurydice | 200 | 12-18 | 0 | 0 |

- **邊界，列管理者決定：** 韓國教育部與文化體育觀光部〈제3차 인문학 및 인문정신문화 진흥 기본계획 발표〉（108206，首發 12-30：hwpx「보도시점 (인터넷)2026. 12. 30.(수)12:00」，12-30 00:24Z 列表尚未列出）。法定五年計畫（2027–2031），主體為人文學振興；其中一項為中小學人文學基礎 AI 倫理教育與教師 AI 倫理研習（新聞稿：「초·중등 학생들이 인공지능(AI)을 주도적·비판적으로 활용할 수 있도록 인문학 기반의 인공지능(AI) 윤리교육도 강화한다.」）。依「主要內容」規則，全文可能不算 AI 素養。
- **補查：** 中國教育部發布會今日讀得到，12-29～12-31 無發布會；KICE 보도자료今日讀得到，沒有 RRC 2026-4 新聞稿；MEXT 12-28 大臣會見文字版仍未上網。
- **E5a：** 12-24～12-31 未見漏收；前兩日讀不到的中國發布會與 KICE 보도자료今日回查亦無漏收。

## 週四必查來源

### 每週 12 站（新項目從 12-24 讀取後起算）

| 來源 | 讀取 | 列表最新 | 新項目 | K-12 AI 命中 |
|---|---|---|---|---|
| 德國 KMK | 200 | 17.12.2026 | 0 | — |
| Education International 新聞 | 200 | 29 Dec 2026 | 1（新年賀詞） | 0 |
| 西班牙教育部 | **讀取失敗**（rc=35 三次） | — | 未能讀取 | 未能讀取 |
| 西班牙 INTEF | 200 | 2026-12-22 | 0 | — |
| 挪威 Udir | 無頭 200 | 30.12.2026 | 1（Digital dømmekraft 主題頁，無 AI） | 0 |
| 丹麥 UVM | 無頭 200 | 18.12.2026 | 0 | — |
| 墨西哥 SEP | 200 | 2026-12-30 | 9 | 0（444 號手機限用，無 AI，判 C） |
| 義大利 MIM | 無頭 200 | 29/12/2026 | 2 | 0 |
| Brookings 教育科技 | 200 | November 30, 2026 | 0 | — |
| CRPE | 無頭 200 | November 11, 2026 | 0 | — |
| 美國 AFT 新聞稿 | 200 | 12/30/26 | 2 | 0 |
| UNESCO AI 與教育專頁 | 無頭 200 | 17 December 2026 | 0 | — |

愛沙尼亞教育研究部（每兩週）12-24 已讀，今日不讀。

### 月查 11 站（新項目從 11-26 起算）

| 來源 | 讀取 | 列表最新 | 新項目 | K-12 AI 命中 |
|---|---|---|---|---|
| 芬蘭 EDUFI | 200 | 23.12.2026 | 11 | 0（12-07 青少年數位使用建議 AI 只一句，判 C） |
| UNICEF 新聞稿 | 無頭 200（**部分讀取**：只讀到第 1 頁 12-09～12-28） | 28 December 2026 | 12 | 0 |
| 法國 CNIL | 200 | 21 décembre 2026 | 約 12 | 0 |
| 瑞典 Skolverket | 200 | 2026-12-18 | 5 | 0（11-09 課綱草案回看，無 AI） |
| 捷克教育部 | 無頭 200 | 17. prosince 2026 | 17 | 1（12-07，已過 7 天，記入反思池） |
| 荷蘭 OCW | 無頭 200 | 28-12-2026 | 7 | 1（12-07 Regieplan，已過 7 天，記入反思池） |
| 荷蘭 Kennisnet | **讀取失敗**（rc=35 三次；11-26 亦失敗） | — | 未能讀取 | 未能讀取 |
| 印尼初中等教育部 | 無頭 200（**部分讀取**：只讀到 12-24～12-30） | 30 Desember 2026 | 10 | 0 |
| 英國 EPI | 200 | 7th December 2026 | 2 | 0 |
| EI Worlds of Education | 200 | 10 December 2026 | 3 | 1（11-30 評論，記入反思池） |
| UNICEF Innocenti | 無頭 200 | 15 December 2026 | 報告 5、文章 1 | 1（11-30 文章，記入反思池） |

- **候選（首發 12-24 以後）：** 無。
- **反思池：** 記入 4 則（荷蘭 OCW 12-07、捷克教育部 12-07、EI Worlds of Education 11-30、UNICEF Innocenti 11-30），見 [reflection-pool.md](reflection-pool.md)。
- **荷蘭 OCW〈Regieplan digitalisering en AI in het funderend onderwijs〉（12-07）** 是國家級中小學 AI 計畫，內容屬 A；OCW 是月查來源，首發時未讀到，已過 7 天，轉月報背景（見「需要管理者處理」）。

## 臺灣

| 來源 | 狀態 | 新筆數（12-30 08:24 後） | AI 命中 |
|---|---|---|---|
| 教育部即時新聞 RSS | 200 | 2 | 1（國教署原住民關鍵領域人才培育計畫；AI 只是課程領域名稱，判 C） |
| 資科司、國教署、師培藝教司、學特司 | 200 | 國教署 1，與教育部 RSS 重複 | — |
| 行政院公報開放資料 | **403**（Cloudflare 驗證頁，連續第八天，未繞過） | 未能讀取 | 未能讀取 |
| 行政院本院新聞、國科會、數位發展部 | 200 | 3 | 0 |

**週四加查：**

| 來源 | 狀態 | 結果 |
|---|---|---|
| 教育部主管法規查詢系統 | 200 | 12-24 後 6 筆，標題都無 AI（含 12-30 國教署處務規程修正、教師成績考核辦法草案預告） |
| 國家教育研究院最新消息 | 200 | 2 筆，無 AI |
| 國科會人工智慧基本法專頁 | 200 | 更新日期 2026/02/10，未更新 |
| OpenAlex（TW，12-24 起） | 200（另以 ID 批次取摘要一次） | 9 筆：TESOL Communications `10.58304/tc.261201`（臺灣五專一年級 111 人英語課 ChatGPT 準實驗，五專依準則屬 higher_ed，列管理者決定）；其餘大學、非 AI 或非臺灣樣本，不收 |
| 教育科學研究期刊 | 200 | **新出現 71(4) 十二月刊「AI倫理與治理」專題**，期次頁尚未列篇目與上線日，列瀏覽器清單 |
| 教育研究集刊、當代教育研究季刊 | 200 | 無新刊 |

- **E5a：** 12-24～12-31 RSS 與 HTML 來源未漏收；公報 115-12-23～12-31 期讀不到，只能以法規系統標題涵蓋教育部與國教署的令。

## 需要管理者處理

**12-30 列出、尚未回覆（請一併決定）：**

- EJED（J49）`10.1111/ejed.70992`（K-12 AI 研究文獻計量，書目型）：建議收（A，k12），期限 1-4。
- arXiv `2612.45142`：建議不收，期限 1-5。
- IJCRSEE `551-560`、Karaganda `224-236`：建議觀察，期限 1-5。
- IJMHP `090814`：建議轉月報背景，期限 1-5。
- Ogma 兩篇、Research Square `rs-12228676`：建議不收。

**本日新列，請決定：**

- **韓國教育部與文化體育觀光部〈제3차 인문학 및 인문정신문화 진흥 기본계획〉（108206）**
  - 內容：人文學振興五年計畫（2027–2031），其中一項為中小學人文學基礎 AI 倫理教育與教師 AI 倫理研習。
  - 判讀：該項可對應 S-ETH「落實AI使用規範與責任」、T-ETH；全文主體不是 AI 素養。
  - 建議：轉月報背景，不發；若要發，只寫該兩點並在範圍說明註明是人文學計畫中的一項。期限 1-5。
- **Contemporary Educational Technology（Bastas，清單外）`10.30935/cedtech/20261`**
  - 內容：賽普勒斯私立中學學生的 AI 能力知覺、內在動機、AI 使用與 AI 素養（問卷 PLS-SEM）。
  - 首發日：期刊頁 Published Online 30 December 2026。
  - 判讀：A（S-BAS、S-LRN）、k12，有作者摘要；人數摘要未寫。同刊 11-15 曾列觀察。
  - 建議：收作者摘要型，期限 1-6。
- **Uluslararası Alan Eğitimi Dergisi（IJOFE，Yıldız Teknik Üniversitesi，清單外）`10.32570/ijofe.2046840`**
  - 內容：522 名社會科教師的 AI 素養量表發展。
  - 首發日：DergiPark 頁 Publication Date December 30, 2026。
  - 判讀：A（T-BAS）；摘要只寫「working in different schools」，未寫學段；依土耳其學制社會科由小學與國中教師任教，可推定 k12，嚴格依規則應記 unknown。
  - 建議：讀全文方法節確認學段後再決定（比照 sobad 2047482），期限 1-6。
- **Lunday（Bulacan State University，菲律賓，清單外）`10.67741/202612310112`**
  - 內容：菲律賓 60 名國中語文教師的 AI 使用與倫理疑慮調查。
  - 首發日：Crossref published-online 12-31；頁面讀取失敗，只有 Crossref 摘要，只能書目型。
  - 判讀：A（T-ETH、T-TEA）、k12；樣本含菲律賓中學教師，在 12-29 擴大後的菲律賓例外範圍內。
  - 建議：收書目型，期限 1-7。
- **TESOL Communications（清單外）`10.58304/tc.261201`**：臺灣五專一年級（16–17 歲）英語課 ChatGPT 準實驗。依準則專科屬 higher_ed；是否把五專前三年視為 k12 請決定。建議不收。
- **荷蘭 OCW 讀取頻率：** 12-07 國家級中小學 AI 計畫因 OCW 為月查來源而漏收。建議 OCW 改回每週讀（讀新聞列表而非首頁）。這涉及來源清單文件，若同意請轉告編輯 session。

**其他待轉告與權限：**

- **請轉告編輯 session：** 荷蘭 OCW 讀取頻率（見上），若管理者同意。
- **GitHub 權限：** 本 session 推送主 repo 仍回 403，經管理者帳號的 Composio GitHub 連線提交；受限 repo 可直接推送。

## 請管理者用瀏覽器處理（2026-12-31）

已寫入本節，10:37 由管理者請編輯 session 轉交本機 session。

| 序 | 項目 | 要什麼 | 期限 |
|---|---|---|---|
| 1 | **週四政策列表掃描（12 站，月底加 NEU）**：OECD 教育 https://www.oecd.org/en/topics/education.html ；美國教育部 https://www.ed.gov/about/news/press-releases ；歐盟 European Education Area https://education.ec.europa.eu/whats-new ；紐西蘭教育部 https://www.education.govt.nz/news ；新加坡教育部 https://www.moe.gov.sg/news ；法國國民教育部 https://www.education.gouv.fr/actualites ；阿聯教育部 https://www.moe.gov.ae/En/MediaCenter/News/Pages/default.aspx ；澳洲教育部新聞室 https://www.education.gov.au/newsroom ；澳洲教育部長新聞 https://ministers.education.gov.au/news ；澳洲 eSafety https://www.esafety.gov.au/newsroom/media-releases ；印度 PIB（教育部）https://www.pib.gov.in/Allrel.aspx ；英國 NEU（AI 篩選頁）https://neu.org.uk/latest/press-releases?topic[679]=679 | 各站 12-24 以後與中小學 AI 相關的新項目（標題、網址、日期）；NEU 從 11-26 起 | 1-7 |
| 2 | **程式讀不到的週四來源**：西班牙教育部 https://www.educacionfpydeportes.gob.es/prensa/actualidad.html ；荷蘭 Kennisnet https://www.kennisnet.nl/nieuws/ （連續兩次月查失敗）；UNICEF 新聞稿第 2 頁以後 https://www.unicef.org/press-releases （補 11-26～12-08）；印尼初中等教育部新聞稿 https://www.kemendikdasmen.go.id/pencarian/siaran-pers （補 11-26～12-23） | 各站與中小學 AI 相關的新項目（標題、網址、日期） | 1-7 |
| 3 | **臺灣期刊瀏覽器清單（月底週四，供 1-3 月報「臺灣研究」）**：教育研究與發展期刊 https://naeraj.naer.edu.tw/wSite/JERD （入口 https://www.naer.edu.tw/PagePublish?fid=62）；中等教育季刊 https://tecs.otecs.ntnu.edu.tw/index.aspx ；課程與教學季刊（華藝線上圖書館，ISSN 1560-1277）；臺灣教育評論月刊 https://ater.org.tw/wordpress/?page_id=271 | 12 月號或最新一期中與中小學 AI 相關的篇目（篇名、作者、卷期、出刊年月、網址或 DOI） | 1-2 |
| 4 | 教育科學研究期刊 71(4)「AI倫理與治理」專題 https://jories.ntnu.edu.tw/jres/PaperCate.aspx?ItemId=303 （本期新列） | 篇目、作者、DOI 與上線日；哪些篇以中小學為對象或樣本 | 1-2 |
| 5 | https://doi.org/10.1016/j.caeai.2026.100709 （CAEAI，J02，TAIL；本期新列） | ScienceDirect 的 Available online 日期；若在 12-24 以後，可發作者摘要型 | 1-2 |
| 6 | https://doi.org/10.1016/j.compedu.2026.105826 （J01；12-24 列） | ScienceDirect 的 Available online 日期、摘要與納入研究的學段分布 | 12-31（今日到期） |
| 7 | https://doi.org/10.1016/j.learninstruc.2026.102524 （J15；12-24 列） | ScienceDirect 的 Available online 日期，確認教師學段 | 12-31（今日到期） |
| 8 | https://doi.org/10.3386/w36146 （NBER；12-25 列） | NBER 頁的發布日期 | 12-31（今日到期） |
| 9 | https://doi.org/10.3390/bs0004777031 （Behavioral Sciences，J52；12-30 列） | MDPI 文章頁 Published 日期與摘要，確認教師學段 | 1-1 |
| 10 | IEEE Xplore 文件 11839405、11839271、11839347、11839194 （12-26 列） | 摘要與 Date Added to IEEE Xplore，確認學段 | 1-1 |
| 11 | https://doi.org/10.1080/15391523.2026.2780297 （D20261229-04 書目型；12-28 列） | T&F 文章頁摘要截圖，可升為作者摘要型 | 1-2 |
| 12 | https://doi.org/10.1016/j.ijer.2026.103186 （IJER；12-27 列） | ScienceDirect 的 Available online 日期與摘要（確認學段） | 1-2 |
| 13 | https://doi.org/10.1177/01626434261520210 （D20261227-03 書目型；12-27 列） | SAGE 文章頁摘要截圖，可升為作者摘要型 | 1-2 |
| 14 | https://doi.org/10.1002/jcal.70408 （JCAL，J06；12-29 列） | Wiley 文章頁摘要與 7 個教學案例的學段 | 1-3 |
| 15 | https://doi.org/10.1111/ejed.70992 （EJED，J49；12-30 列） | Wiley 文章頁摘要截圖；若管理者決定收，可發作者摘要型 | 1-4 |
| 16 | 行政院公報 https://gazette.nat.gov.tw/ 115-12-23～12-31 期（連續八天程式讀不到） | 教育部與國教署的令與公告標題；重點是 12-23 國教署國際教育經費作業要點修正 | 1-6 |
| 17 | https://doi.org/10.58421/gehu.v5i6.2196 （D20261207-03；12-21 列） | 全文 PDF，核對方法節樣本 | 週報出刊前 |

- **已過期移除（期限 12-30）：** CAEAI `100705`（首發日始終不明，轉月報背景）；MiE `517215`（D20261224-04）、RRQ `70154`（D20261225-02）、AsTEN `4252`（D20261225-03）、Dinamika `63401`（D20261227-02）維持書目型。行政院公報原期限 12-30，因仍讀不到，延長並擴到 12-31 期。
