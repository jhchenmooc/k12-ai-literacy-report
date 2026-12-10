# 每日短訊查核紀錄：2026-12-10（2 則）

> 每日短訊例行作業，由排程觸發，在每日短訊專用 session 執行。今天週四。
> - **檢索：** 四個子代理分頭執行（國際研究、國際政策、臺灣中央來源、週四試行來源），判讀由本 session 複核。只查一次。
> - **查詢時間：** 2026-12-10T00:23Z–00:37Z（UTC）。
> - **請求紀錄：**
>   - 都沒帶 email 或 mailto，沒換 User-Agent。
>   - 無頭瀏覽器只用在回 200、列表由網頁程式載入的試行來源（挪威 Udir、義大利 MIM、CRPE、UNESCO AI 專頁），未登入；丹麥 UVM 以登記讀法試一次回 502。
>   - ScienceDirect、T&F、SAGE、ACS、MDPI、ACM 出版社頁與歐洲理事會網站回 403，未繞過。韓國教育部單篇頁連線重置，重試後 200。
> - **結果：國際 1 則，臺灣 1 則。** 知識庫 KB-2026-0674～0675（候選 W2026-12-04-A15～A16）。
>   - D20261210-01 Educational Technology Research and Development 10768（J07；A）
>   - D20261210-02 教育部〈2026自主學習節暨AI賦能教與學研討會〉（臺灣；A）
> - **第二輪：** 隔離子代理逐句對照原文，同一模型，非獨立審閱。
>   - ETR&D：需修正，作者順序更正、解讀說明刪除摘要未載的「未設對照組」、摘要改「旨在培養」、中文譯名「影響」改「相關」；已修正。
>   - 教育部：需修正，計畫段改標政務次長發言、補回主詞「教育工作者」、範圍說明更正（補助上限已見於 11-18 新聞）、因原文自述學習成效加 `self_reported_outcome`、分類理由加註邊界；已修正。
> - **GitHub：** 本 session git 推送仍回 403；依管理者 12-05 指示，經管理者帳號的 Composio GitHub 連線提交、開 PR 與合併。

## 國際

### 研究查詢

| 來源 | 查詢 | 狀態 | 結果 |
|---|---|---|---|
| Crossref | from／until-created 12-09～12-10，六組關鍵詞 | 200 | 637／4581／731／942／2161／1214 |
| Crossref（proceedings-article） | 同日期 | 200 | 203／456／535／689／436／504；K-12 相關只有 ACM ICEKI 2026 三篇，無摘要 |
| Crossref（監測期刊 ISSN，J01–J53，6 批） | 帶與不帶 AI 詞 | 200 | 不帶 128 筆，帶 AI 詞 16 筆 |
| 教學代理人 | Crossref（12-02 起，取 100）、OpenAlex（26 筆）、arXiv（0） | 200 | 新項目只有 J01 `compedu.2026.105817`（見待定） |
| arXiv API | 四組，12-02～12-10 | 200 | 0／2／0／0，皆已見 |
| arXiv /new | cs.CY、cs.HC（12-09 批次） | 200 | 無 K-12 項目 |

- Crossref 去重後 826 筆，未見且同時涉 AI 與 K-12 者 106 筆，逐筆人工篩過。alphaXiv 未使用。
- **回查：** J11 `chbr.2026.101519`、J41 `caeo.2026.100441` 的 Crossref 仍無摘要與 published-online（只有卷期日）；OpenAlex 已有摘要，學段仍不明，不列。

**收錄：**
- **D20261210-01** Educational Technology Research and Development `10.1007/s11423-026-10768-y`（J07）
  - 首發：Springer 文章頁 Published 09 December 2026（citation_online_date 2026/12/09；Crossref first_online 同日）；收稿 2024-12-21、接受 2026-11-23；OpenAlex 未見更早預印本。
  - 摘要依據：Abstract 第 3、4 句；作者所述知識、態度與課堂實施的關聯結果不寫入。
  - 判定：A（T-PD、T-TEA），依準則「教師 AI-TPACK 與培訓判 A」；k12（10 名高中 STEM 教師）。

**清單外，列管理者決定：**
- Educational Management Administration & Leadership `10.1177/17411432261510866`〈An empirical exploration of school leadership practices in the age of artificial intelligence〉：蘇格蘭 41 名中小學學校領導者的訪談研究。首發依 Crossref published-online 2026-12-09（SAGE 403），Crossref 存有摘要。判 A（T-BAS「參與AI校園治理部署與決策」），other_stakeholders。同刊 12-09 已收一篇。**建議收**（書目型）。期限 12-16。
- Journal of Chemical Education（ACS）`10.1021/acs.jchemed.6c00659`〈Empowering High School Students in Chemical Inquiry: Using the Qianwen Large Language Model as a Cognitive Tool for Data Analysis…〉：中國 46 名高中生以通義千問進行化學實驗資料分析，探索性單組實施。首發依 Crossref published-online 2026-12-09（ACS 403），Crossref 存有摘要。判 B（S-LRN），k12；介入研究，成效不寫入。**建議收**（書目型）。期限 12-16。
- MDPI Children `10.3390/children13121742`〈Growing Up with AI: A Family AI Ecology Model of Young Children's AI Literacy〉：上海 1,413 個家庭、家長填報 2–6 歲幼兒 AI 素養。首發依 Crossref published-online 2026-12-09（MDPI 403）。判 A（S-BAS）；依學前規則須看 0–3 歲比例，摘要未載。**建議暫不收**，除非管理者提供全文確認多數為 3–6 歲。期限 12-16。
- Philology and Culture `10.26907/2782-4756-2026-86-4-351-356`（俄文期刊）：韃靼斯坦 6 所幼兒園 207 名 4–7 歲幼兒的雙語外語發展模式準實驗，AI 素養為評量向度之一。頁面 citation_date 2026-12-09。判 B 邊界（S-LRN）。**建議不收**（AI 為次要、刊物品質未核實）。

**監測清單內待定（列瀏覽器清單）：**
- J01 Computers & Education `10.1016/j.compedu.2026.105817`〈Integrating a generative AI-powered tutor agent with adaptive and fixed heuristic scaffolding: Effects on primary school students' learning outcomes, AI literacy…〉：依篇名為 A（S-LRN、S-BAS）、k12、介入研究；ScienceDirect 403，Crossref 無 published-online 與摘要（created 2026-12-09），OpenAlex 404，首發日不明。
- J40 Interactive Learning Environments `10.1080/10494820.2026.2769416`〈Human-AI collaboration competency framework〉（Thomas K. F. Chiu）：Crossref published-online 2026-12-08，無摘要；T&F 403；學段不明。

**觀察：** IJLD（Macrothink）`ijld.v16i4.24196`（泰國 160 名教師 AI 教學媒體培訓）、IJMRA `v9-i12-13`（泰國高中生 AI 依賴；出版社頁 JS cookie 驗證，未繞過）品質未核實，不列建議。ACM ICEKI 2026 三篇、Educational Studies `03055698.2026.2774727`、HRMARS `29577` 均無摘要。

**不收：** J08 `15391523.2026.2754727`（有 2026-06 arXiv 預印本）、J07 `s11423-026-10769-x`（不涉 AI）、J52 `bs16122360`、J49 `ejed.70980`、J05 `s10639-026-14179-7`、J29 `feduc.2026.2036047`（高教或概念文）；PEMJ 兩篇（依前例）；Journal of Sports Sciences `02640414.2026.2775744`（C）；專書各章；首發早於 12-03 者多篇。

### 政策查詢

| 來源 | 狀態 | 結果 |
|---|---|---|
| GOV.UK DfE、Ofqual、Ofsted | 200 | DfE 約 21 則、Ofqual 5 則、Ofsted 0，均無 AI |
| GOV.UK 全站 AI × education | 200 | National Cyber Action Plan（12-09，資安人才，C）、CMA 調查 Meta AI 代理、Digital Skills Council，皆 C |
| DfE 諮詢網站 | 200 | 無變化；托育 AI 指引 change_history 未更新 |
| Federal Register | 200 | 12-10、12-11 期 API 尚無；12-09 期 ED 0、AI 0；public inspection ED 0 |
| MEXT | 200 | 新着 6 則、報道発表 2 則無 AI；mext_02412 無變化；12-08 大臣記者會文字版仍未上傳 |
| **中教審部會索引頁（自本日起每日）** | 200 | **002 教員養成部會**：最新第 166 回 12-03，無新資料。**004 教育課程部會**：最新資料第 137 回 11-30；第 138 回 12-11 只有開催案內（議題「答申（案）について」），無新資料。**101 教育課程企畫特別部會**：最新第 24 回 12-07（已刊 D20261209-01），無新資料。**129 次期 ICT 環境整備 WG**：最新第 1 回 12-08，無新資料 |
| 中國教育部、中國政府網 | 200 | 要聞與工作動態新增懷進鵬接受新華社專訪（學校黨建；AI 只在高校科研段，C）；發布會、政府網無變化 |
| 香港政府新聞公報 | 200 | 12-09 全日無 AI 教育稿；12-10 尚未發稿（08:30 HKT 讀取） |
| 韓國教育部 | 200（單篇重試） | 108055 學校創業教育（AI 只為背景語，C）、108042、108041、108040 無 AI；108055 附件 a 連線重置未讀到 |
| KICE、KERIS | 200 | 無新項目；KICE 研究板仍為 3961 |
| UNESCO newsroom、Eurydice | 200 | UNESCO 7 則無 K-12 AI 素養項目；Eurydice 無新項目 |

- 韓國〈초‧중등 생성형 인공지능 활용 가이드〉仍未發布。
- **E5a：** 12-03～12-10 未漏收。中教審教育課程部會第 137 回（11-30）資料 1 於 12-04 換新版 PDF，首發 11-30，已過 7 天，不發。
- **明日補查：** 中教審教育課程部會第 138 回（12-11 15:30 JST）資料於會議開始時上網，12-12 必讀 004 索引頁；若為轉載 12-07 答申案則回溯 D20261209-01，有修改則比對後再判。Federal Register 12-10、12-11 期；香港 12-10 全日；韓國 108055 附件 a。

### 週四試行來源

本週該查 13 個來源，12 個讀到；丹麥 UVM 讀取失敗（curl 連線重置兩次，無頭瀏覽器回 502），列瀏覽器清單。每月來源下次 12-31；愛沙尼亞 RSS 下次 12-24。

| 組 | 來源 | 讀取 | 列表最新 | 7 天內新項目 | 命中 |
|---|---|---|---|---|---|
| 原試行 | 德國 KMK | 200 | 12-07 | 5 | 0 |
| 原試行 | 芬蘭 EDUFI | 本週不查（每月，上次 11-26） | — | — | — |
| 原試行 | 愛沙尼亞 RSS（每兩週） | 200 | 12-09 | 7（自 11-26 起 10） | 1 邊界，C |
| 原試行 | TeachAI | 停查 | — | — | — |
| F2 | Education International 新聞 | 200 | 12-09 | 3 | 0 |
| F2 | 西班牙教育部 | 200 | 12-04 | 2 | 0 |
| F2 | 西班牙 INTEF | 200 | 11-23 | 0 | — |
| F2 | UNICEF、法國 CNIL、瑞典 Skolverket、捷克教育部 | 本週不查（每月，上次 11-26） | — | — | — |
| 第二批國家 | 挪威 Udir | 無頭 200 | 12-09 | 7 | 0 |
| 第二批國家 | 丹麥 UVM（/aktuelt/nyheder） | **讀取失敗** | 不明 | 不明 | 不明 |
| 第二批國家 | 墨西哥 SEP | 200 | 12-09 | 12 | 0 |
| 第二批國家 | 義大利 MIM | 無頭 200 | 12-07 | 2 | 0 |
| 第二批國家 | 荷蘭 OCW、Kennisnet、印尼 | 本週不查（每月，上次 11-26） | — | — | — |
| 丙 | Brookings 教育科技 | 200 | 11-30 | 0 | — |
| 丙 | CRPE | 無頭 200 | 11-11 | 0 | — |
| 丙 | 美國 AFT | 200 | 12-08 | 1 | 0 |
| 丙 | UNESCO AI 與教育專頁 | 無頭 200 | 11-06 | 0 | — |
| 丙 | EPI、EI Worlds of Education、UNICEF Innocenti | 本週不查（每月，上次 11-26） | — | — | — |

- **愛沙尼亞教育研究部〈Ukraina hariduse toetamine tõi Tallinnas kokku üheksa riigi haridusjuhid〉**（12-08）：烏克蘭與北歐波羅的海八國教育部長會議，AI 為三議題之一（介紹 TI-Hüpe 經驗與規劃中的烏克蘭教育 AI 試行計畫）。整篇主軸不是 AI，判 C；列線索，若試行計畫正式公布再判讀。
- **線索：歐洲理事會〈White Paper on the future of teachers and the teaching profession〉**：第 27 屆歐洲理事會教育部長會議（12-03～04，蒙特內哥羅 Podgorica）通過；德國 KMK 12-04 稿全文無 KI，西班牙教育部 12-03 稿引次長談話「La evidencia resulta clave antes de adoptar la inteligencia artificial, la decisión pedagógica debe ser siempre humana」。歐洲理事會網站回 403，未繞過；是否有 AI 專節與首次公開日待瀏覽器核對（列清單）。
- 西班牙教育部 12-03、12-04 稿與墨西哥 SEP Boletín 419、422 有 AI 字樣，均為附帶，C。
- **來源網址：** main 的 policy-monitoring-sources.md 丹麥 UVM 仍寫 /aktuelt；本次依管理者 12-03 決定讀 /aktuelt/nyheder。該檔更新請管理者轉告編輯 session。阿聯教育部網址改為 https://moe.gov.ae/En/MediaCenter/News/Pages/default.aspx （原 www 網址 302 轉址）。
- **反思池：** 本週無新候選。

## 臺灣

| 來源 | 狀態 | 新筆數（12-09 08:23 後） | AI 命中 |
|---|---|---|---|
| 教育部即時新聞 RSS | 200 | 3 | **〈2026自主學習節暨AI賦能教與學研討會〉（收錄，見下）**；教師工作環境、國中科學奧林匹亞無 AI |
| 資科司 ED2700 RSS | 200 | 1（重複） | 同上 |
| 國教署即時新聞 | 200 | 1（重複） | — |
| 師培藝教司、學特司 RSS | 200 | 0／0 | — |
| 行政院公報開放資料 | 200 | 115-12-09 期 11 筆 | 教育部 1 筆（就學貸款辦法），無 AI；運動部數位科技運動補助草案命中「人工智慧」，非教育，C |
| 行政院本院新聞 | 200 | 3 | 國家資通安全會報（AI 資安，C）等 |
| 國科會、數位部 | 200 | 1／1 | 臺德科技合作會議（C）、亞洲 AI 創新論壇（C） |

**週四加查**

| 來源 | 狀態 | 與 12-03 比較 | 判讀 |
|---|---|---|---|
| 教育部主管法規查詢系統 | 200 | 新增 5 筆（12-03～12-09） | 皆已在公報檢查看過，無 AI |
| 國家教育研究院最新消息 | 200 | 無變化（最新 12-01） | — |
| 國科會人工智慧基本法專頁 | 200 | 無變化（更新日期 2026/02/10） | — |
| OpenAlex（臺灣機構，12-03 起） | 200 | 1 筆（廢棄物管理，非教育） | 不收 |
| 教育科學研究期刊、教育研究集刊、當代教育研究季刊 | 200 | 目錄無變化 | — |

**收錄：**
- **D20261210-02** 教育部〈2026自主學習節暨AI賦能教與學研討會 展現數位教學成果與AI賦能學習新樣貌〉 https://www.edu.tw/News_Content.aspx?n=9E7AC85F1954DDA8&s=D51087B4DC7D7A36
  - 首發：RSS pubDate 2026-12-09 14:24（臺灣時間）；上版日期 115-12-09；發布單位資科司。
  - 摘要依據：新聞第 1 段、第 3 段後半（政務次長發言）、第 6 段；自主學習節場次、因材網與「e度」、表揚名單與機構對學習成效的描述不寫入（加 `self_reported_outcome`）。
  - 判定：A（T-TEA、S-BAS），k12；邊界：新聞同時涵蓋自主學習節與數位學習績優表揚，AI 賦能教與學為標題與政策敘述主軸（與 10-29 數學自主學習研討會判 B、高職優20 判 C 有別）。
- **E5a：** 12-03～12-10 未漏收。

## 需要管理者處理

- **本日新列（待決定）：**
  1. EMAL `10.1177/17411432261510866`（清單外，建議收，書目型）——12-16。
  2. Journal of Chemical Education `10.1021/acs.jchemed.6c00659`（清單外，建議收，書目型）——12-16。
  3. MDPI Children `10.3390/children13121742`（清單外，建議暫不收；需全文確認年齡分布）——12-16。
  4. Philology and Culture `2782-4756-2026-86-4-351-356`（清單外，建議不收）。
  5. 丹麥 UVM 網址：policy-monitoring-sources.md 仍為 /aktuelt，請轉告編輯 session 改為 /aktuelt/nyheder（管理者 12-03 已決定）。
- **GitHub 權限：** 本 session 推送仍 403，請管理者重新連結 GitHub（https://claude.ai/connect-github ）。

### 週四政策列表掃描（瀏覽器清單；12-03 以後的新項目，期限 12-17）

請逐站看 12-03 之後的新聞或新聞稿，列出與中小學 AI（AI 素養、生成式 AI 指引、AI 課程、教師 AI 研習）相關者：標題、日期、網址。

| 站 | 網址 |
|---|---|
| OECD 教育 | https://www.oecd.org/en/topics/education.html （程式讀取 403，請從首頁導覽確認現行新聞網址） |
| 美國教育部新聞稿 | https://www.ed.gov/about/news/press-releases （程式讀取 403） |
| 歐盟 European Education Area | https://education.ec.europa.eu/whats-new |
| 紐西蘭教育部 | https://www.education.govt.nz/news |
| 新加坡教育部 | https://www.moe.gov.sg/news （轉址至站內新聞篩選頁） |
| 法國國民教育部 | https://www.education.gouv.fr/actualites （程式讀取 403） |
| 阿聯教育部 | https://moe.gov.ae/En/MediaCenter/News/Pages/default.aspx （網址已變） |
| 澳洲教育部新聞室 | https://www.education.gov.au/newsroom （程式無回應） |
| 澳洲教育部長新聞 | https://ministers.education.gov.au/news （程式無回應） |
| 澳洲 eSafety | https://www.esafety.gov.au/newsroom/media-releases （程式無回應） |
| 印度 PIB（教育部） | https://www.pib.gov.in/Allrel.aspx |

另需瀏覽器補讀：
- 丹麥 UVM https://www.uvm.dk/aktuelt/nyheder （程式連線重置，無頭瀏覽器 502）：12-03 以後的新項目。
- 歐洲理事會〈White Paper on the future of teachers and the teaching profession〉（12-03～04 Podgorica 部長會議通過）：請從 https://www.coe.int/en/web/education 找到白皮書，確認首次公開日與是否有 AI 專節（程式讀取 403）。

## 請管理者用瀏覽器處理（2026-12-10）

| 序 | 項目 | 要什麼 | 期限 |
|---|---|---|---|
| 1 | 上表週四政策列表掃描（11 站）與丹麥 UVM 補讀 | 各站 12-03 以後與中小學 AI 相關的新項目（標題、日期、網址） | 12-17 |
| 2 | 歐洲理事會教師白皮書（見上） | 白皮書網址、首次公開日、AI 相關段落截圖或 PDF | 12-11 |
| 3 | https://doi.org/10.1016/j.compedu.2026.105817 （J01；本期新列） | ScienceDirect 文章頁 Available online 日期與摘要截圖，或全文 PDF；可判首發日並以作者摘要型發布 | 12-16 |
| 4 | https://doi.org/10.1080/10494820.2026.2769416 （J40；本期新列） | T&F 文章頁摘要截圖或全文 PDF；用以判學段 | 12-15 |
| 5 | https://doi.org/10.1111/ejed.70967 （J49；D20261205-01 書目型；12-05 列） | Wiley 文章頁摘要截圖或全文 PDF | 12-10（今日到期） |
| 6 | https://doi.org/10.3390/su182312432 （D20261209-02 書目型；12-09 列） | MDPI 文章頁摘要與 Published 日期截圖或全文 PDF | 12-11 |
| 7 | https://doi.org/10.3390/educsci16122094 （J47；D20261208-03 書目型；12-08 列） | MDPI 文章頁摘要與 Published 日期截圖或全文 PDF | 12-12 |
| 8 | https://doi.org/10.3390/bs16122336 （J52；D20261208-01 書目型；12-08 列） | MDPI 文章頁摘要與 Published 日期截圖或全文 PDF | 12-13 |
| 9 | https://doi.org/10.1111/ejed.70964 （J49；D20261208-02 書目型；12-08 列） | Wiley 文章頁摘要截圖或全文 PDF | 12-13 |
| 10 | https://doi.org/10.1177/17411432261509358 （D20261209-03 書目型；12-09 列） | SAGE 文章頁摘要截圖或全文 PDF | 12-15 |

- 12-03 週四政策列表掃描（期限 12-10）由本期第 1 項取代；本機 session 若已回傳 12-03 清單結果，仍依一般規則處理。
