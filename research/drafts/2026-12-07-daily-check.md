# 每日短訊查核紀錄：2026-12-07（例行 0 則；管理者決定後補發 4 則）

> 每日短訊例行作業，由排程觸發，在每日短訊專用 session 執行。今天週一。
> - **檢索：** 三個子代理分頭執行（國際研究、國際政策、臺灣中央來源），判讀由本 session 複核。只查一次。
> - **查詢時間：** 2026-12-07T00:23Z–00:30Z（UTC）。
> - **請求紀錄：** 都沒帶 email 或 mailto，沒換 User-Agent，沒用無頭瀏覽器，沒遇到 403。中國教育部要聞與文件檢索首次 503，重試 200；韓國教育部搜尋頁連線重置 3 次，第 4 次 200；行政院公報開放資料兩頁回 HTTP 521（伺服器端錯誤），今日公報未查；Jurnal Testing dan Implementasi Sistem Informasi 頁回 504；nbpublish 連線重置；Cureus 403，未繞過。
> - **結果：國際 0 則，臺灣 0 則。** 不建頁、不登記，只提交查核紀錄。
> - **GitHub：** 本 session git 推送仍回 403；依管理者 12-05 指示，經管理者帳號的 Composio GitHub 連線提交、開 PR 與合併。

## 國際

### 研究查詢

| 來源 | 查詢 | 狀態 | 結果 |
|---|---|---|---|
| Crossref | from／until-created 12-06～12-07，六組關鍵詞 | 200 | 182／650／250／278／505／239 |
| Crossref（proceedings-article） | 同日期 | 200 | 3／7／3／6／14／5，無合格項目 |
| Crossref（監測期刊 ISSN，J01–J53，6 批） | 帶與不帶 AI 詞 | 200 | 不帶 113 筆，帶 AI 詞 11 筆（週日量少）；監測期刊無合格項目 |
| 教學代理人 | Crossref（11-29 起，取 100）、OpenAlex（38 筆）、arXiv | 200 | 無 K-12 合格項目 |
| arXiv API | 四組，11-29～12-07 | 200 | 0／2／0／0，皆已見；各組最新日期偏舊，可能有索引延遲 |
| arXiv /new | cs.CY、cs.HC | 200 | 週一批次查詢時尚未公告，仍為 12-04 批次 |

- Crossref 去重後 504 筆，未見且同時涉 AI 與 K-12 者 47 筆，逐筆人工篩過。alphaXiv 未使用。

**清單外，列管理者決定（不直接匯入）：**
- Journal of General Education and Humanities `10.58421/gehu.v5i6.2196`〈Lesson Study for Generative AI Integration Indonesia: Effects on Teachers' Artificial Intelligence Literacy, Instructional Innovation, and Professional Self-Efficacy〉
  - 首發：頁面 Published 2026-12-06（DC.Date.issued 11-06 為期號日）。印尼東爪哇 42 名小學教師參與以生成式 AI 為核心的授業研究（Lesson Study）專業發展，混合方法、單組前後測。
  - 判 A（T-PD、T-TEA、T-BAS），k12。本刊依 2026-11-02 決定「命中時逐篇判斷，比照單篇例外」。成效不寫入。**建議收**（性質同 gehu.v5i5.1993）。期限 12-13。
- Malaysian Online Journal of Educational Technology `10.52380/mojet.2027.15.1.682`〈Exploring Students' Thinking Skills in AI-Integrated Block-Based Programming Environments〉
  - 首發：頁面 Published 2026-12-06（Online First）。土耳其 25 名六年級學生以 PictoBlox 進行影像、聲音處理與機器學習積木程式活動的探索性個案研究。
  - 判 A（S-BAS），k12。期刊不在清單、審查品質未核實。**建議收**，摘要只寫設計與描述性觀察，「positively influenced」不轉述。期限 12-13。

**不收或待定：**
- Scientific Reports `10.1038/s41598-026-81660-1`（J48）：同名 OSF 預印本 2026-05-21，首發不在窗口；且師生未直接與 AI 互動，偏 C。
- Journal of Educational Research and Development（Ahmadu Bello University，10.67203）三篇：Crossref 只標年月、審查品質未核實，其中 j2td8cif 與同研究另一論文有拆篇疑慮；不收。
- ZIJE（Federal University Gusau，10.64348）兩篇：投稿日與刊出日同為 12-06，看不出審查流程；不收。
- JPSP `10.33902/jpsp.202650032`（科索沃教師 AI 教學能力量表，A）：未寫任教學段，對象不明，暫不發。
- Asia-Pacific Education Researcher `10.1007/s40299-026-01161-7`：AI 態度只是調節變項，C。
- 其他：印尼 ChatGPT 採用（頁 504）、伊斯蘭宗教教育 GenAI 框架（樣本 9 人）、Социодинамика 莫斯科教師（首發很可能早於 11-30）、Cureus 青少年 AI 陪伴回顧（健康領域）。

**不收：** 首發早於 11-30、職前與高教者多篇（見子代理紀錄）。

### 政策查詢

| 來源 | 狀態 | 結果 |
|---|---|---|
| GOV.UK DfE、Ofqual、Ofsted 與 AI 交叉 | 200 | 無新項目 |
| GOV.UK 全站 AI × education 等 | 200 | 非教育雜訊 |
| DfE 諮詢網站 | 200 | 無變化 |
| Federal Register | 200 | 12-07 期 102 筆無 ED；12-08 期 0 筆；PI 無 ED、無 AI |
| MEXT | 200 | 週末無新稿；ICT 環境整備 WG 第 1 回（12-08）配布資料「順次公開」，尚無 PDF |
| 中國教育部、中國政府網 | 200（要聞、文件重試） | 無新項目 |
| 香港政府新聞公報 | 200 | 12-06 全日無教育、無 AI；12-07 尚無 |
| 韓國教育部 | 200 | 無新稿；〈초‧중등 생성형 인공지능 활용 가이드〉尚未發布 |
| KICE、KERIS、Eurydice | 200 | 無新項目；KICE 研究板仍為 3961 |
| UNESCO newsroom | 200 | 拉丁美洲形成性評量徵件（無 AI，C）；南京國際青年論壇 AI 與文化遺產（活動報導，C） |

- **E5a：** 11-30～12-07 未見漏收。

## 臺灣

| 來源 | 狀態 | 新筆數（12-06 08:23 後） | AI 命中 |
|---|---|---|---|
| 教育部即時新聞 RSS | 200 | 2 | 海外臺校三長會議（「AI方舟計畫」為介紹的三項計畫之一，C）；青年署 Young 飛計畫（無 AI） |
| 國教署即時新聞 | 200 | 0 | — |
| 資科司、師培藝教司、學特司 RSS | 200 | 0 | — |
| 行政院公報開放資料 | **521** | 未能查 | 明日補查 115-12-07 期 |
| 行政院本院新聞、國科會、數位部 | 200 | 0 | — |

- **E5a：** 11-30～12-07 未漏收（公報 12-07 期待明日補查）。

## 需要管理者處理

- **12-04 列待決（12-10 到期）：** BMC Pediatrics 08124（建議收）、Frontiers in Psychology 2024512（建議不收）、PEMJ 4 篇（建議不擴大例外）、DfE 托育 AI 指引與美國教育部撤銷指引（建議不發，轉月報背景）。
- **12-06 列待決（12-10 到期）：** Journal of Interdisciplinary Studies in Education nt0wan17（建議收）；SOCIAL PRISM 362、Al-Fatih 兩篇（建議不收）。
- **本日新列（12-13 到期）：** Journal of General Education and Humanities gehu.v5i6.2196（建議收）、MOJET 682（建議收）。
- **GitHub 權限：** 本 session 推送仍 403，請管理者重新連結 GitHub（https://claude.ai/connect-github ）。

## 請管理者用瀏覽器處理（2026-12-07）

| 序 | 項目 | 要什麼 | 期限 |
|---|---|---|---|
| 1 | https://doi.org/10.1111/ejed.70967 （J49；D20261205-01 書目型；12-05 列） | Wiley 文章頁摘要截圖或全文 PDF（開放取用，可升作者摘要型） | 12-10 |
| 2 | 12-03 週四政策列表掃描（見 2026-12-03-daily-check；FTC 列略過）；12-03 列 | 各站 11-26 以後與中小學 AI 相關的新項目 | 12-10 |
| 3 | https://unesdoc.unesco.org/ark:/48223/pf0000400135_eng ；12-03 列 | UNESCO IITE 報告出版日期（反思池用） | 今日（12-07）到期 |

## 管理者決定後補發（2026-12-07 晚）

- **管理者決定：** 2026-12-07 在文獻 session 對本 session 累積待決項目回覆「照建議」（文獻 session 轉知），並同日在本 session 指示「用composition」續行發布。依建議：
  - 收：BMC Pediatrics 08124（12-04 列）、Journal of Interdisciplinary Studies in Education nt0wan17（12-06 列）、Journal of General Education and Humanities gehu.v5i6.2196、MOJET 682（12-07 列）。
  - 不收：Frontiers in Psychology 2024512；PEMJ 650704／650705／650803／650702（不擴大 10-18 只收菲律賓高中教師的例外）；SOCIAL PRISM 362；Al-Fatih 2026.30.04.20、.05。
  - 轉月報背景：英國 DfE〈Early years safeguarding: digital device, AI and data protection〉；美國教育部撤銷 118 份指引（FR 2026-24677，含 2024 OCR AI 指引）。
- **本期原為 0 則、未建頁；補發 4 則時建立 2026-12-07 每日頁。** 四篇首次公開均在 7 天內（12-03、12-03、12-06、12-06）。
  - **D20261207-01** BMC Pediatrics `10.1186/s12887-026-08124-3`（清單外）：美國 1,510 名 9～17 歲青少年（另 457 名大學年齡次樣本）的 AI 覺察、使用與知覺影響社經差異；A（S-BAS），k12；數值不寫入。KB-2026-0663。
  - **D20261207-02** Journal of Interdisciplinary Studies in Education `10.32674/nt0wan17`（清單外）：印尼三所中等職業學校十年級 197 名學生的教師引導 AI 輔助個人化學習多個案研究；B（S-LRN、T-TEA），k12；成效不寫入。KB-2026-0664。
  - **D20261207-03** Journal of General Education and Humanities `10.58421/gehu.v5i6.2196`（清單外，依 11-02 決定逐篇判斷）：印尼東爪哇 42 名小學教師的生成式 AI 授業研究專業發展；A（T-PD、T-TEA），k12；單組前後測成效不寫入。KB-2026-0665。
  - **D20261207-04** Malaysian Online Journal of Educational Technology `10.52380/mojet.2027.15.1.682`（清單外）：土耳其 25 名六年級學生的 AI 積木程式探索性個案研究；A（S-BAS），k12；第 5 句成效不寫入。KB-2026-0666。
  - 候選 W2026-12-04-A04～A07。
- **第二輪：** 隔離子代理逐句對照出版社頁。BMC：範圍說明「橫斷」無原文依據，刪除；JISE：範圍說明改為「摘要未述對照組」；GEHU：摘要改為「旨在檢視……的作用」以貼近研究目的；MOJET：通過。同一模型，非獨立審閱。
- **仍待補：** EJED 70967 摘要（12-10 到期）；12-03 週四政策列表掃描（12-10 到期）。
