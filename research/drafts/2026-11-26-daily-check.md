# 每日短訊查核紀錄：2026-11-26（5 則）

> 每日短訊例行作業，由排程觸發，在每日短訊專用 session 執行。今天週四（本月最後一個週四），候選池沿用 2026-11-20_2026-11-26。
> - **檢索：** 四個子代理分頭執行（國際研究、國際政策、週四必查來源、臺灣中央來源）；判讀由本 session 複核。只查一次。
> - **查詢時間：** 2026-11-26T00:24Z–01:10Z（UTC）。
> - **請求紀錄：** 都沒帶 email 或 mailto；沒換 User-Agent。無頭瀏覽器只用於回 200 但由網頁程式載入的站（捷克教育部、挪威 Udir、丹麥 UVM、荷蘭 OCW、義大利 MIM、印尼、CRPE、UNESCO AI 專頁），未登入。Emerald、Wiley、T&F、e-Gov、OECD、美國教育部、法國教育部回 403，EI Worlds of Education 與 GPA 英文 PDF 回機器人驗證頁，皆未繞過。
> - **結果：5 則。** 國際研究 4 則：D20261126-04 PLOS One 0360430（A，T-PD）、D20261126-05 Disciplinary and Interdisciplinary Science Education Research 00181（A，S-ETH）為清單外單篇例外（管理者 2026-11-26 回覆「PLOS 收、DISER 收」）；D20261126-01 Frontiers in Education 1960948（A，T-PD）、D20261126-02 Discover Education 02457（A，S-BAS）；國際政策 1 則：D20261126-03 丹麥教育部生成式 AI 國家指引（A，S-BAS、T-ETH）。臺灣 0 則。
>   - 知識庫：KB-2026-0624～0628（候選 W2026-11-20-A14～A18）。
>   - 第二輪：隔離子代理逐句對照；Frontiers 通過（「橫斷面設計」用詞）；Discover Education 需修改（知識庫主題不標生成式 AI、「期末學業成就」、範圍補 47 所學校與便利抽樣）；丹麥需修改（摘要補「主張」與末句「宜」保留 bør 的建議語氣、locator 改寫 PDF 上架日敘述）。皆已修正。同一模型，非獨立審閱。
> - **GitHub 寫入：** 2026-11-24 起 git 推送回 403；本分支接在本機未推送的 11-24、11-25 之後。週四瀏覽器清單因此無法在臺灣時間 10:30 前合併到 main，改在本 session 直接列給管理者。

## 國際

### 研究查詢

| 來源 | 查詢 | 狀態 | 結果 |
|---|---|---|---|
| Crossref | from／until-created 11-25～11-26，六組關鍵詞，rows=60 | 200 | 642／2969／815／924／1796／1110 |
| Crossref（proceedings-article） | 同日期 | 200 | 135／191／37／430／166／287，無合格項目 |
| Crossref（監測期刊 ISSN，J01–J53，6 批） | 帶與不帶 AI 詞 | 200 | 不帶 239 筆、帶 AI 詞 36 筆 |
| 教學代理人 | Crossref、OpenAlex（11-18 起）、arXiv | 200 | 無新合格項目 |
| arXiv | API（索引落後）；cs.CY、cs.HC /new（11-25 批） | 200 | 無 K-12 正式論文 |
| alphaXiv | discover_papers，11-18 後 | 成功 | 11 筆皆預印本，不收 |

**收錄：**
- **D20261126-01** Frontiers in Education `10.3389/feduc.2026.1960948`（J29）：Published 25 November 2026（citation_online_date 11/10 為接受日，不採用）；中國恩施州 379 名小學（55.1%）與初中（44.9%）教師的橫斷面自陳問卷；A（T-PD）；摘要寫入作者自述的共同方法偏差與四因素結構未獲支持。
- **D20261126-02** Discover Education `10.1007/s44217-026-02457-y`（J32）：Published: 25 November 2026；克羅埃西亞 47 所中學 1,394 名學生對 AI 的態度；A（S-BAS）。

**觀察與不收：**
- **D20261126-04（清單外，單篇例外）** PLOS One `10.1371/journal.pone.0360430`：Published: November 25, 2026；中國 353 名中學數學資優教育教師的 AI 素養與終身學習傾向；摘要第 2、3、11 句，統計值不寫入；範圍說明註明學生發展為教師知覺、主要係數經 Holm 校正後不顯著；A（T-PD）。第二輪需修改（句序號），已修正。
- **D20261126-05（清單外，單篇例外；11-25 列觀察）** Disciplinary and Interdisciplinary Science Education Research `10.1186/s43031-026-00181-z`：citation_online_date 2026/11/24；45 名中國十年級學生 10 週 AI 社會性科學議題課程，單組前後測混合方法；摘要第 1、2、3 句，介入成效不寫入；A（S-ETH）。第二輪通過。
- 清單外：Journal of Educational Administration `10.1108/jea-03-2026-0137`（土耳其 415 名學校領導者 AI 自我效能；Crossref published-online 標 11-27，晚於期別，Emerald 403，明日回查）。
- arXiv 2611.32377（AI 素養框架轉小學教材的設計歷程，概念文）、2611.32352（立場文）：不發。
- 職前、高教、C、回顧文多篇不收（TKL 10052、Discover Education 02480、AER 01039、bs 2238、feduc 1903205、1932003、1985942 等）。
- 回查：JLS 2750127、ILE 2755543 仍無 Crossref 摘要、T&F 403；arXiv 2611.21306 無變化。

### 政策查詢（每日）

| 來源 | 狀態 | 結果 |
|---|---|---|
| GOV.UK DfE | 200 | Data protection in schools 更新（只改連結，AI 內容為舊）、DfE Update 等，C |
| GOV.UK Ofqual、Ofsted | 200 | V Level 認證狀態、統計等，無 AI，C |
| Federal Register | 200 | 11-25 期 ED 1 件（IDEA Part C）；public inspection ED 2 件（Title II Part A 調查、認證機構審查），無 AI，C；11-26 期為感恩節 0 件 |
| MEXT | 200 | mext_00753 文字版已上傳（大臣表示學生用生成 AI 指引正檢討、目標年度內改定；記者會不屬每日類型，月報背景）；mext_01705 審議まとめ意見結果（e-Gov 403，未讀）；指引頁仍為 Ver.2.0 |
| 中國教育部 | 200 | 中英教育部長磋商會（「数字与人工智能」為九大合作領域之一），C |
| 香港政府新聞公報 | 200 | 11-25 全日：LCQ7 校園欺凌（只有議員提問提到 AI）等，C |
| 韓國教育部 | 200（第 6 次） | 9105 高校學分制成果分享會（無 AI）、修能考卷保存延長（防弊），C |
| KICE | 200 | 5102261、5102260 無 AI；研究板仍為 3948 |
| KERIS、UNESCO | 200 | 無 AI 教育新項目 |
| Eurydice | 200 | 挪威高等教育 AI 技能與評量改革（11-25，高教），不收，月報背景 |

- **E5a：** 11-19～11-26 未見漏收。

### F2 試行來源（週四；依 policy-monitoring-sources.md「試行來源去留」，管理者 2026-11-12 決定，2026-11-19 起適用）

**(a) 原試行來源**

| 來源 | 讀取狀態 | 列表最新 | 7 天內新項目 | 命中 |
|---|---|---|---|---|
| 德國 KMK（每週） | 200 | 18.11.2026 | 0 | 0 |
| 芬蘭 EDUFI（每月） | 200 | 24.11.2026 | 3 | 0（11-23 對下屆政府建議的數位素養節未提 AI，C） |
| TeachAI | 停查，未讀 | — | — | — |
| 愛沙尼亞教育研究部 RSS（每兩週，首次） | 200 | 2026-11-25 | 5 | 0（11-13 週預告部長出席 EU 理事會「AI 時代學習者的批判思考」，C） |

**F2 組**

| 來源 | 讀取狀態 | 列表最新 | 7 天內新項目 | 命中 |
|---|---|---|---|---|
| UNICEF 新聞稿（每月） | 200 | 25 Nov 2026 | 6 | 0 |
| Education International 新聞（每週） | 200 | 25 Nov 2026 | 4 | 1，反思池（11-20 Google 強推 AI 進校園） |
| 法國 CNIL（每月） | 200 | 24 novembre 2026 | 5 | 2：GPA AI 教育決議（首發 11-18，超出 7 天，反思池）、VYV〈La Voix des jeunesses〉（反思池） |
| 瑞典 Skolverket（每月） | 200 | 2026-11-09 | 0 | 0 |
| 西班牙教育部（每週） | 200 | 25/11/2026 | 10 | 國務秘書出席 EU 理事會（反思池，次要）；EDU-EDIC（C） |
| 西班牙國家教育科技與師資培育研究所（INTEF）（每週） | 200 | 2026-11-23 | 2 | 0 |
| 捷克教育部（每月） | 無頭 200 | 25. listopadu 2026 | 7 | 出席 EU 理事會報導（反思池，次要）；eTwinning 研討會（C） |
| 英國 ICO、美國 NEA、Ada Lovelace、南非 | 停查，未讀 | — | — | — |

**第二批國家教育部門**

| 來源 | 讀取狀態 | 列表最新 | 新項目 | 命中 |
|---|---|---|---|---|
| 挪威 Udir（每週） | 無頭 200 | 25.11.2026 | 7 | 0 |
| 丹麥 UVM（每週） | 無頭 200；單篇與 PDF curl 200 | 25.11.2026 | 3 | **1，收錄 D20261126-03**；11-23 手機禁令與內容過濾，C |
| 荷蘭 OCW（每月） | 無頭 200 | 23-11-2026 | 2（首頁只顯示 3 則） | 0 |
| 荷蘭 Kennisnet（每月） | **讀取失敗**（connection reset，4 次） | — | — | — |
| 墨西哥 SEP（每週） | 200 | 25 nov 2026 | 9 | 0（394 號重述舊措施，C） |
| 義大利 MIM（每週） | 無頭 200 | 25 novembre 2026 | 3＋電子報 290 期 | 0 |
| 印尼初中等教育部（每月） | 無頭 200 | 25 November 2026 | 約 9（11-21 起） | 0（教師節部長演講 PDF 為純影像，未讀） |
| 北愛爾蘭、卑詩省、智利 | 停查，未讀 | — | — | — |

**丙：智庫與工會**

| 來源 | 讀取狀態 | 列表最新 | 新項目 | 命中 |
|---|---|---|---|---|
| 英國 EPI（每月） | 200 | 26th November 2026 | 2 | 0 |
| Brookings 教育科技（每週） | 200 | October 29, 2026 | 0 | 0 |
| CRPE（每週） | 無頭 200 | November 11, 2026 | 0 | 0 |
| 美國 AFT 新聞稿（每週） | 200 | 11/10/26 | 0 | 0 |
| EI Worlds of Education（每月） | **讀取失敗**（機器人驗證頁） | — | — | — |
| UNICEF Innocenti（每月） | 首頁 200 無日期；報告列表 **403** | 無法判定 | 無法判定 | 0 |
| UNESCO AI 與教育專頁（每週） | 無頭 200 | 6 Nov 2026 | 0 | 0 |
| Brookings K-12 | 停查，未讀 | — | — | — |

- **收錄：D20261126-03** 丹麥教育部〈Strakspakke 2: Undervisning i grundskolen bør foregå uden generativ AI〉（頁面日期 25.11.2026）：國民教育（0–9 年級）生成式 AI 國家指引，原則上宜不使用生成式 AI、4–6 年級起學習 AI、最早 7–9 年級才用於課業；官方摘要型，A（S-BAS、T-ETH）；調查數據、部長談話與考試規定不寫入。
- **反思池：** 本日記入 5 則（GPA／CNIL 決議、EI、CNIL／VYV、捷克、西班牙），見 research/drafts/reflection-pool.md。
- **線索：** EU 教育理事會 11-19 通過「AI 技能」結論（原文在 consilium.europa.eu，不在監測清單，未讀），供編輯 session 判斷是否列月報背景。

## 臺灣

| 來源 | 狀態 | 新筆數（11-25 08:23 後） | AI 命中 |
|---|---|---|---|
| 教育部即時新聞 RSS | 200 | 4 | 〈2026 NPDL國際研討會登場 開啟AI、社會情緒學習與評量的跨域對話〉（國教署）：AI 為三主題之一，無具體 AI 教學內涵，C（邊界）；其餘無 AI |
| 國教署即時新聞 | 200 | 3（重複） | — |
| 資科司、學特司 RSS | 200 | 0 | — |
| 師培藝教司 RSS | 200 | 1（美感假日學校，重複） | 0 |
| 行政院公報開放資料 | 200 | 115-11-25 期 9 筆 | 無教育部或國教署項目 |
| 行政院本院新聞 RSS | 200 | 3 | C |
| 國科會 RSS | 200 | 1（生成式 AI 高能效晶片，大學研發） | C |
| 數位部 | 200 | 0 | — |

**週四臺灣來源**

| 來源 | 讀取狀態 | 列表最新 | 新項目 | 命中 |
|---|---|---|---|---|
| 教育部主管法規查詢系統 | 200 | 2026-11-20 | 4（教師請假規則、留職停薪辦法、教師資格考試命題要點、教師證書補發要點） | 0 |
| 國家教育研究院最新消息 | 200 | 2026-11-23 | 2 | 0 |
| 國科會人工智慧基本法專頁 | 200 | 更新日期 2026/02/10 | 0 | 0 |
| OpenAlex（TW） | 200 | — | 9（教育相關 6） | 臺灣刊物 0；國際刊物線索：JACIII `10.20965/jaciii.2026.p2070`（8,022 名八年級生 AI 自我效能，臺灣樣本；期刊不在監測清單） |
| 教育科學研究期刊、教育研究集刊、當代教育研究季刊 | 200 | 71(3)、72(2)、34(3) | 0 | 0 |

- **E5a：** 11-19～11-26 未漏收。
- **資訊月教育部專場論壇（11-14）：** 仍無新聞稿。

## 需要管理者處理

- **GitHub 寫入權限：** 本 session git 推送回 403；請重新連結 GitHub。11-24、11-25、11-26 三期在本機依序待推。
- **觀察：** KICE 11-25 報告會報告上傳；MEXT 學生用生成 AI 指引年度內改定；JEA jea-03-2026-0137（明日回查）。

### 週四政策列表掃描（瀏覽器清單；11-19 以後的新項目）

| 站 | 網址 |
|---|---|
| OECD 教育 | https://www.oecd.org/en/topics/education.html （程式讀取 403，請從首頁導覽確認現行新聞網址） |
| 美國教育部新聞稿 | https://www.ed.gov/about/news/press-releases （程式讀取 403，同上） |
| 歐盟 European Education Area | https://education.ec.europa.eu/whats-new （原 /news 轉址至此） |
| 紐西蘭教育部 | https://www.education.govt.nz/news |
| 新加坡教育部 | https://www.moe.gov.sg/news （原 /news/press-releases 回 404） |
| 法國國民教育部 | https://www.education.gouv.fr/actualites （程式讀取 403） |
| 阿聯教育部 | https://www.moe.gov.ae/En/MediaCenter/News/Pages/default.aspx |
| 澳洲教育部新聞室 | https://www.education.gov.au/newsroom |
| 澳洲教育部長新聞 | https://ministers.education.gov.au/news （程式連線無回應） |
| 澳洲 eSafety | https://www.esafety.gov.au/newsroom/media-releases |
| 印度 PIB（教育部） | https://www.pib.gov.in/Allrel.aspx |
| 英國 NEU AI 篩選頁（月底加列） | https://neu.org.uk/latest/press-releases?topic[679]=679 |

另需瀏覽器補讀：GPA 英文決議 PDF https://globalprivacyassembly.com/wp-content/uploads/2026/11/Resolution-on-AI-in-education.pdf ；EI Worlds of Education https://www.ei-ie.org/en/worlds-of-education ；UNICEF Innocenti 報告列表 https://www.unicef.org/innocenti/reports/view-all ；Kennisnet https://www.kennisnet.nl/nieuws/ ；e-Gov 意見公募結果 https://public-comment.e-gov.go.jp/servlet/Public?CLASSNAME=PCM1040&id=185001511&Mode=1 （月報背景）。

### 臺灣期刊瀏覽器清單（本月最後一個週四，供 12-03 月報「臺灣研究」）

請看各刊最新一期（2026 年 10～11 月出刊者），列出與中小學 AI 相關篇目（篇名、作者、卷期、出刊年月、網址或 DOI）。上月已收：中等教育 77(3)；臺灣教育評論月刊 15(9)、15(10)；教育研究與發展期刊 22(3) 無相關篇目。

| 期刊 | 入口 | 本月要看 |
|---|---|---|
| 教育研究與發展期刊 | https://naeraj.naer.edu.tw/wSite/JERD | 22(3) 之後的新一期 |
| 中等教育季刊 | https://tecs.otecs.ntnu.edu.tw/index.aspx | 77(4)（若已出刊） |
| 課程與教學季刊 | 華藝線上圖書館（ISSN 1560-1277） | 最新一期 |
| 臺灣教育評論月刊 | https://ater.org.tw/wordpress/?page_id=271 | 15(11) |
| 教育科學研究期刊 AI 專刊 | https://jories.ntnu.edu.tw/jres/ | 專刊出刊時 |

## 請管理者用瀏覽器處理（2026-11-26）

| 序 | 項目 | 要什麼 | 期限 |
|---|---|---|---|
| 1 | https://doi.org/10.1111/ejed.70956 （J49；D20261124-01 書目型；11-24 列） | Wiley 文章頁摘要截圖或全文 PDF（可升作者摘要型） | 11-30 |
| 2 | https://doi.org/10.1177/07356331261504306 （J36；D20261124-02 書目型；11-24 列） | Sage 文章頁摘要截圖或全文 PDF（可升作者摘要型） | 11-30 |
| 3 | https://doi.org/10.1080/10508406.2026.2750127 （J16；AI 故事建議與兒童寫作；11-24 列） | T&F 文章頁 Published online 日期與摘要截圖 | 11-30 |
| 4 | https://doi.org/10.1080/10494820.2026.2755543 （J40；元宇宙中幼兒與 AI 虛擬角色；11-25 列） | T&F 文章頁 Published online 日期與摘要截圖（確認幼兒年齡） | 12-01 |
| 5 | 週四政策列表掃描與臺灣期刊清單（見上兩節） | 各站 11-19 後的新項目；臺灣期刊相關篇目 | 政策 12-03；期刊 12-02 |
