# 每日短訊查核紀錄：2026-12-02（4 則）

> 每日短訊例行作業，由排程觸發，在每日短訊專用 session 執行。今天週三。
> - **檢索：** 三個子代理分頭執行（國際研究、國際政策、臺灣中央來源），判讀由本 session 複核。只查一次。
> - **查詢時間：** 2026-12-02T00:23Z–00:45Z（UTC）。
> - **請求紀錄：**
>   - 都沒帶 email 或 mailto，沒換 User-Agent，沒用無頭瀏覽器。
>   - **arXiv API 今天回 403，未繞過**；arXiv 部分改以 cs.CY、cs.HC /new 頁與 alphaXiv 補查。
>   - T&F、ScienceDirect、MDPI 出版社頁回 403，未繞過。
>   - 行政院公報 zip 第一次逾時，延長逾時後重抓成功。
> - **管理者決定（2026-12-01 回覆「依照建議」）：** 中國教育部工作動態欄目（https://www.moe.gov.cn/jyb_xwfb/gzdt_gzdt/）自本期起加入每日政策檢索。policy-monitoring-sources.md 的修改須由管理者轉告編輯 session。
> - **結果：國際 3 則，臺灣 1 則。** 知識庫 KB-2026-0643～0646（候選 W2026-11-27-A15～A18）。
>   - D20261202-01 Educational Technology Research and Development 10754（A）
>   - D20261202-02 Journal of Science Education and Technology 10376（A）
>   - D20261202-03 arXiv 2611.41631（預印本，A）
>   - D20261202-04 國教署高職教師赴業界 AI 研習（A，臺灣）
> - **第二輪：** 隔離子代理逐句對照原文，同一模型，非獨立審閱。
>   - ETR&D：需修改。摘要改為各組影片並拆分研究問題；頁面未寫夏令營地點，不推定國別。已修正。
>   - JSET：通過，分類理由調整。
>   - arXiv：書目行占位字修正。
>   - 臺灣：需修改。「全國 30 位教師」改為群科限定，分類理由改引貼切內涵。已修正。

## 國際

### 研究查詢

| 來源 | 查詢 | 狀態 | 結果 |
|---|---|---|---|
| Crossref | from／until-created 12-01～12-02，六組關鍵詞，rows=60 | 200 | 836／4249／912／1121／2194／1319 |
| Crossref（proceedings-article） | 同日期 | 200 | 320／395／35／435／423／479，無合格項目 |
| Crossref（監測期刊 ISSN，J01–J53，6 批） | 帶與不帶 AI 詞 | 200 | 不帶 194 筆，帶 AI 詞 28 筆 |
| 教學代理人 | Crossref、OpenAlex（11-24 起） | 200 | 無新合格項目；arXiv 組 403 |
| arXiv API | 三組 | **403（讀取失敗）** | — |
| arXiv /new | cs.CY、cs.HC（12-01 批次） | 200 | 2611.41631 收錄 |
| alphaXiv | discover_papers，11-24 後 | 成功 | 12 筆，已見或不符 |

**收錄：**
- **D20261202-01** ETR&D `10.1007/s11423-026-10754-4`（J07）
  - 首發：Published: 01 December 2026。
  - 研究內容：一週住宿型夏令營中 33 名 12–14 歲國中女生使用生成式 AI 製作資安影片的集體個案研究。
  - 摘錄：摘要第 3、4 句；發現不寫入。
  - 判定：A（S-ETH、S-BAS）。
- **D20261202-02** JSET `10.1007/s10956-026-10376-8`（J37）
  - 首發：Published: 01 December 2026。
  - 研究內容：中國東部一所國小 416 名六年級學生的 AI 倫理素養橫斷問卷。
  - 判定：A（S-ETH）。
- **D20261202-03** arXiv `2611.41631`〈What Comes Next? Teens Learning About and Designing Markov Chains Through Unplugged AI Activities〉
  - 首發：v1 11-30；作者註明 Accepted to EAAI 2027。
  - 研究內容：19 名 14–15 歲青少年的不插電活動工作坊經驗報告。
  - 判定：A（S-BAS、S-SYS）。
  - 註記：作者群與 12-01 刊出的 2611.36017 部分重疊。

**待管理者決定：**
- Discover Education `10.1007/s44217-026-02503-9`〈Swedish preschool teachers' sensemaking of artificial intelligence in organisational practice〉（J32，Published 12-01）
  - 研究內容：瑞典 6 名幼教教師訪談，另以 131 名幼教人員問卷作脈絡。
  - 內容屬 A，但瑞典 förskola 收 1–5 歲，幼兒年齡無法判斷是否多數為 3–6 歲。
  - **建議不發，轉月報背景。**
- 前期：Universal Access in the Information Society 01411、AI, Brain and Child 49、JEA 0137、Frontiers 1993600。

**待補：**
- ILE `10.1080/10494820.2026.2765313`（J40）：AI 融入 5E 教學模式與國中生學習，Crossref published-online 12-01，無摘要、T&F 403，可能為 B。
- Computers & Education Open `10.1016/j.caeo.2026.100437`（J41）：伊朗與迦納中小學教師 AI-TPACK 準備度，無 published-online 與摘要、ScienceDirect 403，可能為 A。
- 回查：Computers and Education: AI 100700 仍無線上日期與摘要；Education Sciences 2028 比例仍不明，明日到期。

**清單外觀察：**
- Foreign Language Annals 70097（高中西語課 ChatGPT 故事）
- 韓國 Journal of Curriculum and Evaluation 三篇（無摘要）
- Informática na educação（巴西小學 AI 素養經驗報告）
- 其他新興期刊

**不收：** 高教、職前、回顧與非 AI 多篇（見子代理紀錄）。

### 政策查詢

| 來源 | 狀態 | 結果 |
|---|---|---|
| GOV.UK DfE、Ofqual、Ofsted | 200 | 9＋4＋2 件新項目，無 K-12 AI；Ofsted Big Listen 10 月報告全文無 AI |
| GOV.UK 全站 AI × education | 200 | 國防 AI、防詐規則，C |
| 英國國定課程諮詢後續 | 200 | 11-30 後無新文件 |
| Federal Register | 200 | 12-02 期查詢時 0 筆（可能尚未上線）；public inspection 無 ED 或 AI |
| MEXT | 200 | 大臣記者會見錄 12-01（不屬每日類型）等，無 AI；指引頁未改版 |
| 中國教育部（要聞、發布會、文件、工作動態） | 200 | 工作動態 3 則外事會見，含〈任友群會見英國教育部早期教育、數字教育與人工智能部長〉，外事會見，C |
| 香港政府新聞公報 | 200 | 12-01 英、中各 39 則，無 AI 教育；12-02 尚無 |
| 韓國教育部 | 200（第 2 次） | 107922 數位安全論壇（AI 為背景，活動預告，C）；107918 青年招募（補讀，C）；107941 世界公民教育成果分享（AI 為四項之一，C）；107940 無 AI |
| KICE、KERIS、UNESCO、Eurydice | 200 | 無 AI 新項目；KICE 研究板仍為 3948 |

- **E5a：** 11-25～12-02 未見 K-12 漏收。
  - DCMS〈The Essential Digital Skills Framework〉（11-30，納入 AI 工具使用）前幾日未記；對象為成人與雇主，不收，補記為月報背景。

## 臺灣

| 來源 | 狀態 | 新筆數（12-01 08:23 後） | AI 命中 |
|---|---|---|---|
| 教育部即時新聞 RSS | 200 | 5 | **國教署高職教師赴業界研習（收錄）**；教育基金會年會（AI 為多項議題之一，C）；全民國防融入式教案（22 件中 1 件含 AI，C）；U-start、大專特教主管會議（大專） |
| 國教署即時新聞 | 200 | 1（重複） | — |
| 資科司、師培藝教司、學特司 RSS | 200 | 0 或重複 | — |
| 行政院公報開放資料 | 200 | 115-12-01 期 22 筆 | 教育部 4 筆無 AI；AI 命中 2 筆為勞動部 |
| 行政院本院新聞 RSS、HTML 列表 | 200 | 0 | 兩者都停在 11-26 |
| 國科會、數位部 | 200 | 0 | — |

**收錄：**
- **D20261202-04** 〈115年度高級中等學校專業群科教師赴公民營機構研習 促進技職教育與產業接軌〉（國教署，12-01 10:29）
  - 補助計畫涵蓋 AI、淨零永續、產業新科技等類別。
  - 三個示範研習中兩個為 AI 實作（AI 影像辨識與模型應用、AI 影像工具）。
  - 判定：依教師 AI 研習規則判 A（T-BAS、T-PD）。對象為高職教師，屬 k12。
- **E5a：** 11-25～12-02 未漏收。

## 需要管理者處理

- **單篇例外與邊界待定：**
  - Discover Education 02503（瑞典幼教教師，建議不發）
  - Universal Access in the Information Society 01411
  - AI, Brain and Child 49（12-03 到期）
  - JEA 0137（12-04 到期）
  - Frontiers 1993600（12-03 到期）
- **來源清單修改：** 中國教育部工作動態欄目已實際加查；請轉告編輯 session 更新 policy-monitoring-sources.md。
- **arXiv API 403：** 若明天仍 403，arXiv 只能靠 /new 頁補查。

## 請管理者用瀏覽器處理（2026-12-02）

| 序 | 項目 | 要什麼 | 期限 |
|---|---|---|---|
| 1 | https://doi.org/10.1111/bjet.70103 （J04；D20261128-03 書目型；11-28 列） | Wiley 文章頁摘要截圖或全文 PDF（可升作者摘要型） | 12-03 |
| 2 | https://doi.org/10.1080/10494820.2026.2765313 （J40；AI 融入 5E 教學與國中生；本期新列） | T&F 文章頁日期與摘要截圖 | 12-08 |
| 3 | https://doi.org/10.1016/j.caeo.2026.100437 （J41；中小學教師 AI-TPACK；本期新列） | ScienceDirect 文章頁 Available online 日期與摘要截圖 | 依頁面日期起算 7 天 |
| 4 | https://doi.org/10.1016/j.caeai.2026.100700 （J02；11-30 列） | ScienceDirect 文章頁 Available online 日期與摘要截圖 | 依頁面日期起算 7 天 |
| 5 | https://doi.org/10.3390/educsci16122028 （J47；11-27 列） | MDPI 文章頁方法節截圖（職前與在職教師比例） | 12-03 |
| 6 | 11-26 週四政策列表掃描與臺灣期刊清單（見 2026-11-26-daily-check） | 各站 11-19 後新項目、臺灣期刊相關篇目 | 政策 12-03；期刊今天 12-02 |

## 補登與補齊（2026-12-02，管理者提供全文與截圖）

管理者 2026-12-02 提供 4 份 PDF 與 1 張文章頁截圖，已存入私人 repo（from-editor-session/daily-pdfs/，FULLTEXT-INDEX 已登記）。

- **補登 D20261202-05：** Interactive Learning Environments `10.1080/10494820.2026.2765313`（J40）。
  - 來源：文章頁截圖，Published online: 01 Dec 2026。
  - 研究內容：68 名國中生、兩班隨機分派為實驗組與對照組的 AI 融入 5E 科學教學研究。
  - 摘要只寫設計，組間結果不寫入。
  - 判定：B（S-LRN）。
  - 知識庫 KB-2026-0647（候選 W2026-11-27-A19）。
  - 本期加 revised_on，corrections 加一筆。
- **補齊 D20261128-03：** BJET `10.1111/bjet.70103`。
  - 依出版者 PDF，由書目型改為作者摘要歸屬型（摘要第 3～5 句）；介入結果不寫入。
  - 首發日仍依 Crossref published-online（2026-11-26），PDF 本身無上線日。
  - 11-28 期加 revised_on，corrections 加一筆。
- **不發：** Education Sciences `10.3390/educsci16122028`。PDF 方法節為職前 207 人、在職 112 人，在職未過半，依混合樣本看多數規則不發。
- **仍暫緩：** Computers and Education: AI 100700（Accepted 11-27）與 Computers and Education Open 100437（Accepted 11-30）。
  - 兩份都是 Journal Pre-proof，PDF 無上線日，Crossref 只有 published-print 年月，首發日無法確定。
  - 需要 ScienceDirect 文章頁的 Available online 日期。
- **第二輪：**
  - BJET：通過，「增長」改為「前後測變化」。
  - ILE：需修改，「兩班隨機分派」、範圍說明改為解釋性循序混合方法研究，已修正。
  - 同一模型，非獨立審閱。
- **管理者決定（2026-12-02 回覆「依照建議」）：** Discover Education 02503（瑞典幼教教師）不發，轉月報背景。

## 補登 r2（2026-12-02，管理者在本 session 確認「1、2、3、5 收」）

- **D20261202-06** Universal Access in the Information Society `10.1007/s10209-026-01411-x`（清單外）
  - 首發：Published 30 November 2026。
  - 研究內容：土耳其科學與藝術中心 196 名五至八年級資優學生的運算思維與 AI 覺知問卷，另訪談 34 人。
  - 判定：A（S-BAS）。
  - 知識庫 KB-2026-0648。
- **D20261202-07** AI, Brain and Child `10.1007/s44436-026-00049-z`（觀察池）
  - 首發：Published 26 November 2026。
  - 研究內容：中國一所小學兩個二年級班級共 87 人，AI 機器人中文課準實驗；組間結果不寫入。
  - 判定：B（S-LRN）。
  - 知識庫 KB-2026-0649。
- **D20261202-08** Journal of Educational Administration `10.1108/jea-03-2026-0137`（清單外，書目型）
  - 首發：依 Crossref published-online 2026-11-27（Emerald 403）。
  - 研究內容：土耳其 415 名學校領導者的 AI 自我效能。
  - 判定：A（T-BAS），對象為其他教育關係人。
  - 知識庫 KB-2026-0650。
- **D20261202-09** Frontiers in Education `10.3389/feduc.2026.1993600`（J29）
  - 首發：Published 26 November 2026。
  - 研究內容：薩爾瓦多 AI 家教試辦公布成績的篩選推算，屬二次分析的邊界案例；推算比例不寫入。
  - 判定：B（S-LRN）。
  - 知識庫 KB-2026-0651。
- **候選：** W2026-11-27-A20～A23。12-02 期再加一筆 corrections。
- **第二輪：** 同一模型，非獨立審閱。
  - UAIS：「國中階段」改為「土耳其中學階段，五至八年級」，刪除摘錄無依據的 S-ETH。
  - AI, Brain and Child：補完被截斷的分組句、補摘要第 1 句為依據、譯名改「中文課堂」。
  - JEA：刪除扣連較弱的 T-PD。
  - Frontiers 1993600：通過。
- **REVEAL（Frontiers in Education 2020573）：** 管理者 11-30 已定不發，本 session 未收到改變決定的直接指示，維持不發。文獻 session 轉知的「5 篇都收」以本 session 直接確認為準。
