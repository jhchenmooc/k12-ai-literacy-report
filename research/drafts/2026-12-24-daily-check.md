# 每日短訊查核紀錄：2026-12-24（0 則）

> 每日短訊例行作業，由排程觸發，在每日短訊專用 session 執行。今天週四，加查週四來源與瀏覽器清單；候選池沿用 `2026-12-18_2026-12-24.json`。
> - **檢索：** 四個子代理分頭執行（國際研究、國際政策、臺灣中央來源含週四加查、週四必查來源），判讀由本 session 複核。每個來源原則上只查一次，例外見下。
> - **查詢時間：** 2026-12-24T00:23Z–00:40Z（UTC）。
> - **請求紀錄：**
>   - 都沒帶 email 或 mailto，沒換 User-Agent。無頭瀏覽器只用於回 200 但由網頁程式載入的週四來源（Udir、UVM、MIM、CRPE、UNESCO AI 與教育專頁、INTEF 內嵌行事曆）。
>   - SAGE 回 403、Elsevier 只回轉址腳本、行政院公報開放資料回 Cloudflare 驗證頁（403），都未繞過。Crossref 兩次 429，間隔後重試取得 200。
>   - 例外：韓國教育部 보도자료重試 7 次都是 rc=35（proxy 診斷 ws_closed_mid_exchange），讀取失敗；UNESCO newsroom rc=52，重試一次仍失敗；教育部主管法規查詢系統第 1 次 rc=52，重試一次 200；西班牙教育部一則 curl 000，重試 200；丹麥 UVM curl 空回應，改用無頭讀取。
> - **結果：國際 0 則，臺灣 0 則。** 今日研究候選都是監測清單外的出處或邊界案例，依規則先列管理者決定（見「需要管理者處理」）。
> - **週四清單：** 「請管理者用瀏覽器處理」節已完整列出，10:37 由管理者請編輯 session 轉交。
> - **GitHub：** 本 session 的 git 推送仍回 403；依管理者 12-05 指示，經管理者帳號的 Composio GitHub 連線提交、開 PR 與合併。

## 國際

### 研究查詢

| 組 | 查詢 | HTTP | 筆數 |
|---|---|---|---|
| Crossref journal-article | created 12-23～12-24，六組關鍵詞，每組讀前 60 筆 | 200 | 3971／891／694／678／1039／2859 |
| Crossref proceedings-article | 同上 | 200 | 140／64／64／70／87／455 |
| Crossref 監測 ISSN J01–J53（6 批） | 不帶／帶 AI 詞 | 200（兩批先 429，重試後 200） | 3／5／3／42／1／23；2／3／0／7／0／3 |
| 教學代理人 Crossref／OpenAlex／arXiv | 12-17 起 | 200 | 無新合格項目 |
| arXiv API 四組、cs.CY／cs.HC /new | 12-23 批次 | 200 | 1 則列管理者決定（見下）；12-24 批次查詢時（00:26Z）尚未公告 |

- **監測清單內（J01–J53）：** Computers & Education（J01）`10.1016/j.compedu.2026.105826`（學校教育中生成式 AI 使用的系統性回顧與統合分析）與 Learning and Instruction（J15）`10.1016/j.learninstruc.2026.102524`（教師評閱 AI 輔助學生文本的判斷準確度）：Elsevier 只回轉址腳本，Crossref 無摘要、無線上日，列瀏覽器清單。
- **清單外、列管理者決定（見下）：** Edutec `10.21556/edutec.2026.98.5365`、`10.21556/edutec.2026.98.4659`、Journal of Teacher Education and Lifelong Learning `10.51535/tell.1950824`、Management in Education `10.1177/08920206261517215`、arXiv 2612.36039。
- **清單外、建議不收：** JHED `10.22161/jhed.8.6.9`（單一作者無單位、出版者品質無法核實）；Didácticas Específicas `10.15366/didacticas2026.35.003`（教學設計方案、無實證資料）；JSSS `10.84066/jsssv3i82026138`（出版者與作者資料不一致）；CARONG `10.62710/479pc034`（樣本 2 人）；Sohag Journal of Nursing Science `sjns.2026.534107.1141`（12-23 已列不收）。
- **不收：** IJRISS 三篇（依先例）；JSET `10.1177/01626434261520215`（特教教師流程圖，學段不明，同 12-23 JSET 處理）；Frontiers in Education `feduc.2026.2012235`（C）；大學、成人對象、時效不符、非論文與 C 類多筆。
- **回查：** JTPE `jtpe.2025-0401`（仍無 published-online）、CAEAI `100705`（OpenAlex 新增摘要：範圍回顧納入 8 篇，未寫學段；仍無線上日）、Acta Psychologica `108391`、C&E `105830`（篇名無 AI）、ILE `2777775`（OpenAlex 摘要未寫學段，作者在大學，記 unknown）、JCAL `70402`、JER `2779773`、C&E `105827`、ILE `2779343`：都未能解決。

### 政策查詢

| 來源 | HTTP | 列表最新 | 新項目 |
|---|---|---|---|
| GOV.UK DfE／Ofqual／Ofsted、全站 12-23 全日 | 200 | 12-23 | DfE 3、Ofsted 1；0 命中（見下） |
| DfE 諮詢網站 | 200 | 無新開放 | 0 |
| Federal Register、public inspection 12-23 | 200 | ED 1 件（Ed-Flex 申請資料蒐集），無 AI | 0；12-24 尚未上架 |
| MEXT RSS、報道発表 | 200 | 12-24 | 6，0 命中（見下）；12-22 大臣會見文字版仍未上網 |
| 中教審 002／004／101／129、總會、chukyo3 | 200 | 無變動 | 0；第 146 回（12-24 14:00 JST）配付資料讀取時尚未上網 |
| 中國教育部、中國政府網 | 200 | 12-23 | 3，0 命中（學位委員會文件 2、自然保護區批覆 1） |
| 香港新聞公報 | 200 | 12-23 全日 29 則 | 0（見下） |
| 韓國教育部 보도자료 | **讀取失敗**（7 次 rc=35，連續第二天） | — | 未能讀取 |
| KICE、KERIS | 200 | 12-24／12-22 | KICE 1（論述題評分員工作坊，AI 為後端，C） |
| UNESCO newsroom | **讀取失敗**（rc=52 兩次） | — | 未能讀取 |
| Eurydice | 200 | 12-18 | 0 |

- **英國 DfE 等〈Early years safeguarding: digital device, AI and data protection〉**：12-23 只是加連結，首發 2026-12-03，已在 12-04 查核紀錄處理，不重列。
- **MEXT〈デジタルな形態を含む教科書の発行・採択等の指針に関する検討会議・第7回議事録〉**（12-23 上網，會議 11-30）：會議紀錄，AI 只見於零星委員發言，不發。
- **香港律政司〈SJ convenes interdepartmental meeting to take forward work on AI governance and protection of minors using social media〉**（12-23）：AI 法律治理與未成年人保護，非教育機關、非 AI 素養內容，不發。
- **E5a：** 12-17～12-24 未漏收；韓國教育部與 UNESCO 今日讀不到，這段無法補查。

## 週四必查來源

| 來源 | 讀取 | 列表最新 | 新項目（12-18 讀取後） | K-12 AI 命中 |
|---|---|---|---|---|
| 德國 KMK | 200 | 12-17 | 0 | — |
| Education International 新聞 | 200 | 12-21 | 2 | 0（年度回顧重提舊文，C） |
| 西班牙教育部 | 200 | 12-22 | 2 | 0 |
| 西班牙國家教育科技與師資培育研究所（INTEF） | 200 | 12-22 | 1 | 1 邊界，判 C（見下） |
| 挪威 Udir | 無頭 200 | 12-18 | 1（幼兒園收費） | 0 |
| 丹麥 UVM（/aktuelt/nyheder） | curl 空回應；無頭 200 | 12-18 | 1（學校經費分配） | 0 |
| 墨西哥 SEP | 200 | 12-23 | 10 | 0（SaberesMX 線上課程列 AI 為主題之一，一般成人學習，C） |
| 義大利 MIM | 無頭 200 | 12-23 | 4 | 0 |
| Brookings 教育科技 | 200 | 11-30 | 0 | — |
| CRPE | 無頭 200 | 11-11 | 0 | — |
| 美國 AFT 新聞稿 | 200 | 12-18 | 2 | 0 |
| UNESCO AI 與教育專頁 | 無頭 200 | 12-17 | 0 | — |
| 愛沙尼亞教育研究部 RSS（每兩週，12-10 讀取後） | 200 | 12-21 | 5 | 1，記入反思池（12-15 部長年度演說，不在 7 天內） |

- **西班牙 INTEF〈Nuevo calendario de Formación Abierta para el segundo trimestre del curso 2026/2027〉**（12-22）：11 門線上課程的行事曆，AI 只占 2 門重開班（NOOC Aproximación a la Inteligencia Artificial 第 4 版、Retos y oportunidades de la IA en el hogar 第 3 版），比照 11-19 與 12-18「AI 只是其中一項」的先例判 C，不發。
- **反思池：** 愛沙尼亞教育研究部 2026-12-15 部長 Kristina Kallas 國會年度演說（AI 為三大任務之一並有獨立一節，機會與風險並陳），已記入 research/drafts/reflection-pool.md。
- 英國 NEU 依 2026-11-12 決定只在每月最後一個週四列入（下次 12-31）；美國 FTC 已停查。

## 臺灣

| 來源 | 狀態 | 新筆數（12-23 08:24 後） | AI 命中 |
|---|---|---|---|
| 教育部即時新聞 RSS | 200 | 2 | 1，C（見下） |
| 國教署、資科司、師培藝教司、學特司 | 200 | 0（國教署 2 則與教育部 RSS 重複） | — |
| 行政院公報開放資料 | **403**（Cloudflare 驗證頁，未繞過） | 未能讀取 | 未能讀取 |
| 行政院本院新聞 | 200 | 4 | 0 |
| 國科會新聞資料 | 200 | 2 | 1，C（AI 晶片檢測，產業科研） |
| 數位部 | 200 | 0 | — |

- **教育部〈鼓勵活化課堂教學 引導學生樂於學習 116年度「創新教學獎評選」即日起開始徵件〉**（12-23）：AI 只出現在一件金質獎教案的名稱，新聞未說明師生如何使用或學習 AI，判 C。
- **週四加查：** 教育部主管法規查詢系統（12-18 後新增 4 筆，標題都無 AI；12-23 國教署國際教育經費作業要點修正見公報 115-12-23 期，公報讀不到內文）；國家教育研究院最新消息（無新項目）；國科會人工智慧基本法專頁（更新日期 2026-02-10，無更新）；三份教育期刊（教育科學研究期刊、教育研究集刊、當代教育研究季刊都無 7 天內新刊）；OpenAlex 臺灣機構 5 筆（Behavioral Sciences `bs16122419` 已發 D20261218-02；JBSE `26.25.988` 已於 12-21 列不收；其餘 C 或非 K-12）。
- **E5a：** 12-17～12-24 每日 RSS 未漏收；公報 115-12-23、12-24 期今日讀不到，明日補查。

## 需要管理者處理

- **12-23 待確認（文獻 session 轉知「依照建議」，與本 session 前次處理不同）：** Journal of Special Education Technology `10.1177/01626434261520200` 改為收（認定 IEP 情境屬中小學，書目型，期限 12-29）；中教審「教育振興基本計画部会」（chukyo18）加入每日讀取。請在本 session 直接確認。
- **本日新列（都是清單外，請決定）：**
  - Edutec `10.21556/edutec.2026.98.5365`（西班牙安達魯西亞 360 名非大學各學段教師對教育用 AI 的看法、培訓與數位能力，橫斷面問卷，12-23）：A、k12（各學段可能含幼教或技職），頁面有西文摘要可作者摘要型。建議收，期限 12-30。
  - Edutec `10.21556/edutec.2026.98.4659`（西班牙 218 名中學生在專題式學習中使用生成式 AI 與一般數位工具的準實驗，12-23）：B、k12，作者摘要型（成效不寫入）。建議收，期限 12-30。
  - Journal of Teacher Education and Lifelong Learning `10.51535/tell.1950824`（土耳其 Bolu 376 名學校行政人員與教師對教育用 AI 的看法與期待，混合方法，12-23）：A、k12，作者摘要型。建議收，期限 12-30。
  - Management in Education `10.1177/08920206261517215`（SAGE；土耳其東部 221 名學校行政人員的 AI 態度與概念化，混合方法，12-23）：A、other_stakeholders，SAGE 403，只能書目型。建議收，期限 12-30。
  - arXiv 2612.36039（24 款兒童生成式 AI 工具的家長控制、281 名家長問卷與 21 名 6–11 歲兒童的合作探究，12-23 公告）：A 邊界（S-ETH）、other_stakeholders，非學校情境。建議收，期限 12-30。
- **前日未決：** 英國 PISA 2025 英格蘭第 2 冊、Hope for Britain（期限今日 12-24）。
- **請轉告編輯 session：** 回顧類學段定義（管理者 12-22 確認）寫入 research/ai-literacy-scope-criteria.md；丹麥 UVM 讀取網址改為 /aktuelt/nyheder；arXiv 以公告日為首發日寫入 research-tools-guide.md 3.4；KICE 研究板讀取網址為 `resrchBoard/list.do?cate=0&m=030109&s=kice`；GEHU 本月已收 3 篇（1616、2196、2524），是否列入監測清單待管理者決定。
- **GitHub 權限：** 本 session 推送仍回 403，請管理者重新連結 GitHub（https://claude.ai/connect-github ）。

## 請管理者用瀏覽器處理（2026-12-24）

已寫入本 daily-check，10:37 由管理者請編輯 session 轉交本機 session。

| 序 | 項目 | 要什麼 | 期限 |
|---|---|---|---|
| 1 | 週四政策列表掃描（11 站）：OECD 教育 https://www.oecd.org/en/topics/education.html ；美國教育部 https://www.ed.gov/about/news/press-releases ；歐盟 European Education Area https://education.ec.europa.eu/whats-new ；紐西蘭教育部 https://www.education.govt.nz/news ；新加坡教育部 https://www.moe.gov.sg/news ；法國國民教育部 https://www.education.gouv.fr/actualites ；阿聯教育部 https://www.moe.gov.ae/En/MediaCenter/News/Pages/default.aspx ；澳洲教育部新聞室 https://www.education.gov.au/newsroom ；澳洲教育部長新聞 https://ministers.education.gov.au/news ；澳洲 eSafety https://www.esafety.gov.au/newsroom/media-releases ；印度 PIB（教育部）https://www.pib.gov.in/Allrel.aspx | 各站 12-17 以後與中小學 AI 相關的新項目（標題、網址、日期） | 12-31 |
| 2 | https://doi.org/10.3390/bs16122419 （D20261218-02 書目型；12-18 列） | MDPI 文章頁摘要與 Published 日期截圖 | 12-24（今日到期） |
| 3 | https://doi.org/10.1080/10494820.2026.2779343 （J40；12-20 列） | T&F 文章頁摘要截圖或全文 PDF | 12-25 |
| 4 | https://doi.org/10.1002/jcal.70399 （D20261219-02 書目型；12-19 列） | Wiley 文章頁摘要截圖，可升為作者摘要型 | 12-25 |
| 5 | https://unesdoc.unesco.org/ark:/48223/pf0000400075 與 pf0000399997 （12-19 列） | 文件上網日期與內容 | 12-25 |
| 6 | https://doi.org/10.1016/j.compedu.2026.105827 （J01；12-20 列） | ScienceDirect 的 Available online 日期與摘要截圖 | 12-26 |
| 7 | https://doi.org/10.33225/jbse/26.25.1087 （D20261221-02 書目型；12-21 列） | 文章頁摘要截圖，可升為作者摘要型 | 12-26 |
| 8 | https://doi.org/10.1002/jcal.70402 （J06；12-22 列） | Wiley 文章頁或全文方法節，確認數學教師學段 | 12-27 |
| 9 | https://doi.org/10.1080/00220671.2026.2779773 （12-22 列） | T&F 文章頁摘要截圖 | 12-27 |
| 10 | https://doi.org/10.58421/gehu.v5i6.1616 （D20261221-03 書目型；12-21 列） | 文章頁摘要截圖，可升為作者摘要型 | 12-27 |
| 11 | https://doi.org/10.3390/educsci16122190 （D20261222-01 書目型；12-22 列） | MDPI 文章頁摘要與 Published 日期截圖 | 12-28 |
| 12 | https://doi.org/10.1123/jtpe.2025-0401 （12-23 列） | Human Kinetics 文章頁的 Published online 日期 | 12-29 |
| 13 | https://doi.org/10.58421/gehu.v5i6.2524 （D20261223-05 書目型；12-23 列） | 文章頁摘要截圖，可升為作者摘要型 | 12-29 |
| 14 | https://doi.org/10.1016/j.caeai.2026.100705 （J02；12-23 列） | ScienceDirect 的 Available online 日期與納入研究的學段分布 | 12-30 |
| 15 | https://doi.org/10.1016/j.compedu.2026.105826 （J01；本期新列） | ScienceDirect 的 Available online 日期、摘要與納入研究的學段分布 | 12-31 |
| 16 | https://doi.org/10.1016/j.learninstruc.2026.102524 （J15；本期新列） | ScienceDirect 的 Available online 日期與摘要（確認教師學段） | 12-31 |
| 17 | https://doi.org/10.1177/08920206261517215 （本期新列，若決定收） | SAGE 文章頁摘要截圖，可升為作者摘要型 | 12-30 |
| 18 | https://doi.org/10.58421/gehu.v5i6.2196 （D20261207-03；12-21 列） | 全文 PDF，核對方法節樣本 | 週報出刊前 |

- 已過期移除（期限 12-23）：BJET `10.1111/bjet.70105`、Power and Education `10.1177/17577438261515464`（D20261220-06 維持書目型）、SSRN `10.2139/ssrn.7829961`，轉週報或月報背景。
- 行政院公報開放資料今日回 Cloudflare 驗證頁；若明日仍讀不到，再列入本清單。

## 管理者決定與發布（2026-12-24 下午）

- **管理者決定：** 2026-12-24 在每日短訊 session 回覆「好」，清單外 5 篇照建議收。
- **發布：** D20261224-01～05（KB-2026-0717～0721，W2026-12-18-A31～A35），本日短訊因此由 0 則改為 5 則。
  - Edutec `10.21556/edutec.2026.98.5365`：A，作者摘要型，2026-12-24 讀 Edutec 頁（200）。
  - Edutec `10.21556/edutec.2026.98.4659`：B，作者摘要型，介入成效不寫入。
  - TELL `10.51535/tell.1950824`：A，作者摘要型，讀 DergiPark 頁（200）。
  - Management in Education `10.1177/08920206261517215`：A，other_stakeholders，SAGE 403，只發書目。
  - arXiv 2612.36039：A 邊界，other_stakeholders。首發日依公告日 2026-12-23（cs.HC、cs.CY pastweek 列表 Wed, 23 Dec 2026）。
- **第二輪：** 由隔離子代理逐句對照原文。a02 通過；a01、a03、a04、a05 小修（中文譯名、分類理由），已改。同一模型，非獨立審閱。
- **瀏覽器清單：** 第 17 項（MiE）維持，取得出版社頁摘要後可升為作者摘要型。
- **補註（2026-12-25）：** arXiv 2612.36039（D20261224-05）屬非學校、家庭情境的邊界案例；因研究直接處理生成式 AI 工具、兒童為小學年齡（6–11 歲），依管理者決定收錄（文獻 session 12-24 轉知的建議）。
