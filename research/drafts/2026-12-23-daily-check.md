# 每日短訊查核紀錄：2026-12-23（5 則，含補登 3 則）

> 每日短訊例行作業，由排程觸發，在每日短訊專用 session 執行。今天週三，候選池沿用 `2026-12-18_2026-12-24.json`。
> - **檢索：** 三個子代理分頭執行（國際研究、國際政策、臺灣中央來源），判讀由本 session 複核。每個來源原則上只查一次，例外見下。
> - **查詢時間：** 2026-12-23T00:23Z–00:36Z（UTC）。
> - **請求紀錄：**
>   - 都沒帶 email 或 mailto，沒換 User-Agent，沒用無頭瀏覽器。
>   - SAGE、T&F、Elsevier、Human Kinetics 回 403；GEHU 與 JPSMM 回機器人驗證頁；都未繞過。Crossref 兩次 429，間隔後重試取得 200。
>   - 例外：韓國教育部 보도자료 重試 9 次都是 rc=35（Connection reset），讀取失敗。UNESCO 一篇單篇第 1 次 rc=52，重試一次取得 200。MEXT 12-18 大臣會見頁因文字版上網重讀一次。本 session 補讀教育部 AI Di+ 原頁一次。
> - **結果：國際 1 則，臺灣 1 則。**
> - **GitHub：** 本 session 的 git 推送仍回 403；依管理者 12-05 指示，經管理者帳號的 Composio GitHub 連線提交、開 PR 與合併。

## 國際

### 研究查詢

| 組 | 查詢 | HTTP | 筆數 |
|---|---|---|---|
| Crossref journal-article | created 12-22～12-23，六組關鍵詞，每組讀前 60 筆 | 200（一組先 429，重試後 200） | 4395／1055／759／823／1158／3226 |
| Crossref proceedings-article | 同上 | 200 | 526／314／307／312／328／471 |
| Crossref 監測 ISSN J01–J53（6 批） | 不帶／帶 AI 詞 | 200（一批先 429，重試後 200） | 4／4／4／51／1／148；2／1／2／4／1／10 |
| 教學代理人 Crossref／OpenAlex／arXiv | 12-16 起 | 200 | 無新合格項目 |
| arXiv API 四組、cs.CY／cs.HC /new | 12-22 批次 | 200 | 1 則發布（見下）；12-23 批次查詢時（00:27Z）尚未公告 |

- **發布：** D20261223-02 arXiv 2612.31569（見「發布」）。
- **監測清單內（J01–J53）：** 今天沒有可發項目。Computers and Education: AI（J02）`10.1016/j.caeai.2026.100705`（以生成式 AI 專題學習培養 AI 素養的範圍回顧）無摘要、無線上日，回顧類需納入研究的學段分布，列瀏覽器清單。ILE（J40）`10.1080/10494820.2026.2777775`（EFL 學習者 AI 輔助口說）無摘要、學段不明，明日回查。
- **清單外、列管理者決定（見下）：** Arşiv Dünyası `10.53474/ad.1920459`、Frontiers in Public Health `10.3389/fpubh.2026.2007928`、Journal of General Education and Humanities `10.58421/gehu.v5i6.2524`、Jurnal Pendidikan Sains Dan Matematik Malaysia `10.37134/jpsmm.vol16.2.5.2026`、Journal of Special Education Technology `10.1177/01626434261520200`。
- **Hold：** Journal of Teaching in Physical Education `10.1123/jtpe.2025-0401`（港澳珠 397 名中小學體育教師的 TPACK 與 AI 素養；Crossref 只有 published-print，首發日不明，比照 11-21 JTPE 先例列瀏覽器清單）；Acta Psychologica `10.1016/j.actpsy.2026.108391`（無摘要、學段不明）。
- **建議不收：** Journal of Insan Mulia Education `joinme.v4i4.1076`（樣本 5 人、審查方式無法核實）；Sohag Journal of Nursing Science `sjns.2026.534107.1141`（護理期刊描述性問卷）；ISophos `isophos/20205`（概念文、單一作者為顧問公司）；UbiComp 2026 Companion 四篇（無摘要，多為 poster 或 demo）。
- **不收：** ZIJE 兩篇、IJRISS 三篇、IGI 書籍章節（依先例）；Informatics in school 兩篇（教學方法文章，依 11-06 決定只收實證研究）；C 類或無 AI、高教師培成人、時效不符者多筆。
- **回查：**
  - Journal of Educational Research `10.1080/00220671.2026.2779773`：OpenAlex 新增摘要（7 名資優小學生、8 週 AI 應用融入自然科），可判 A、k12；但摘要只見於 OpenAlex，比照 ILE `2779343` 等瀏覽器截圖。
  - ILLT `10.1080/17501229.2026.2780762`：OpenAlex 新增摘要，對象為中國 8 所學院與大學的 608 名 EFL 學習者，higher_ed，不收，結案。
  - JCAL `70402`、Computers & Education `105827`、ILE `2779343`、BJET `70105`：沒有實質變化。

### 政策查詢

| 來源 | HTTP | 列表最新 | 新項目 |
|---|---|---|---|
| GOV.UK DfE／Ofqual／Ofsted、全站 12-22 全日 | 200 | 12-22 | DfE 8；全站 AI 相關 1（首相主持 AI 內閣委員會，不涉教育）；0 命中 |
| DfE 諮詢網站 | 200 | 無變動 | 0 |
| Federal Register、public inspection 12-22 | 200 | ED 4 則（TEACH Grant 資料蒐集），非 AI | 0；12-23 尚未上架 |
| MEXT RSS、報道発表 | 200 | 12-22 | 4，0 命中；12-18 大臣會見文字版已上網，無 AI×教育內容 |
| 中教審 002／004／101／129、總會、chukyo3 | 200 | 無變動 | 0；第 146 回（12-24）會前資料尚未上網 |
| 中國教育部、中國政府網 | 200 | 12-22／12-15 | 4，0 命中；文件欄計數增加但第 1 頁無新件，無法辨識 |
| 香港新聞公報 | 200 | 12-22 全日 21 則 | 0 |
| 韓國教育部 보도자료 | **讀取失敗**（9 次 rc=35） | — | 未能讀取 |
| KICE、KERIS | 200 | 12-23／12-22 | KICE 新聞稿 1（內部行政，C）、研究板議題報告 4（2 份涉 AI，見下）；KERIS 1（公益活動） |
| UNESCO newsroom | 200 | 12-22 | 6，0 命中 |
| Eurydice | 200 | 12-18 | 0 |

- **KICE 議題報告〈서·논술형 평가의 신뢰성 제고 방안〉（ORM 2026-42-27）、〈고교 내신 제도 개선에 대한 인식과 요구 조사〉（ORM 2026-42-15）**：推定 12-22 上架（頁面無登錄日）；主題為中學論述題評量信度與高中內申制度，AI 只占少數段落（AI 時代評量、AI 評量支援），依主要內容不判 A／B，不發。
- **UNESCO〈Building AI ethics capacities in the Republic of Korea〉**（12-22）：對象為跨部門成人專業人員，不發；**〈The Philippines to host Global MIL Week 2027〉**：媒體與資訊素養活動預告，不發。
- **E5a：** 12-16～12-23 未漏收；韓國教育部今日讀不到，這段無法補查。另發現中教審「教育振興基本計画部会」（chukyo18）第 3 回 12-24 開會，不在每日讀取的部會之內，列管理者決定是否加讀。

## 臺灣

| 來源 | 狀態 | 新筆數（12-22 08:24 後） | AI 命中 |
|---|---|---|---|
| 教育部即時新聞 RSS | 200 | 2 | 1（AI Di+，發布） |
| 國教署、資科司、師培藝教司、學特司 | 200 | 0（國教署 1 則與教育部 RSS 重複） | — |
| 行政院公報開放資料 | 200 | 115-12-22 期 13 筆 | 教育部與國教署 0 筆 |
| 行政院本院新聞 | 200 | 2 | 2，C（災害防救、警政） |
| 國科會、數位部 | 200 | 0 | — |

- **E5a：** 12-16～12-23 未漏收；公報 115-12-23 期查詢時尚未上架，明日補查。

## 發布

- **D20261223-01**（臺灣）教育部〈AI導學 數位賦能─教育部AI Di+實驗方案期中審查暨成果交流會〉（KB-2026-0712，候選 W2026-12-18-A26）：B（S-LRN），k12，官方摘要型；首發日 2026-12-22（RSS 13:32 臺灣時間、原頁上版日期 115-12-22）。受益對象為國中小學生，教學者為大學伴，新聞未說明方案整體的 AI 用法，屬邊界案例；新聞自述已形成支持網絡，加 self_reported_outcome。
- **D20261223-02** arXiv 2612.31569〈Tracing Temporal Profiles of Self-Regulated Learning in AI-Scaffolded Multi-Source Writing〉（KB-2026-0713，候選 W2026-12-18-A27）：A（S-LRN），k12，作者摘要型；首發日依 arXiv 公告日 2026-12-22（cs.HC new 列表），v1 提交 2026-12-18。五國 601 名中學生，研究重點偏學習分析方法，屬邊界案例。
- **第二輪：** 隔離子代理逐句對照原文，兩則都需小修：01 範圍說明與分類理由改為「未說明方案整體的 AI 用法」（第 6 句提及因材網與教育型 AI 學習夥伴），並加 self_reported_outcome；02 範圍說明刪去推論的「非介入研究」，分類理由改寫 A／B 依據，摘要改為「事件紀錄」。同一模型，非獨立審閱。

## 需要管理者處理

- **本日新列（都是清單外，請決定）：**
  - Arşiv Dünyası `10.53474/ad.1920459`（土耳其檔案學會期刊，DergiPark；一所 IB 課程 K-12 學校的個案研究，談生成式 AI 時代的資訊素養與學校圖書館員角色，12-22）：A、k12，頁面有摘要可作者摘要型。建議收，期限 12-29。
  - Frontiers in Public Health `10.3389/fpubh.2026.2007928`（中國東部 2 所公立小學 352 名 4–5 年級學生使用 AI 個人化學習平台的回溯世代研究，12-22）：B、k12，頁面有摘要可作者摘要型（成效不寫入）。建議收，期限 12-29。
  - Journal of General Education and Humanities `10.58421/gehu.v5i6.2524`（印尼一所國中八年級 23 名學生，以研究者設計的 Google AI Studio 鷹架融入論說文教學循環，12-22）：B、k12，只能書目型。建議比照單篇例外收，期限 12-29。
  - Jurnal Pendidikan Sains Dan Matematik Malaysia `10.37134/jpsmm.vol16.2.5.2026`（馬來西亞 92 名中學數學教師的 AI 理解與融入教學準備度，12-17）：A、k12，只能書目型；大學期刊，審查方式未核實。建議暫不收，期限 12-24。
  - Journal of Special Education Technology `10.1177/01626434261520200`（特教教師優化生成式 AI 產出的實務流程，12-22）：A；摘要只寫 IEP 與課堂、未明寫 K-12。若認定 IEP 情境屬中小學，可比照 D20261120-04 發書目型，否則不收，期限 12-29。
  - 中教審「教育振興基本計画部会」（chukyo18）：是否加入每日讀取（12-24 第 3 回議題為 2040 年以後的社會像）。
- **前日未決：** 英國 PISA 2025 英格蘭第 2 冊、Hope for Britain（期限 12-24）。
- **請轉告編輯 session：** 回顧類學段定義（管理者 12-22 確認）寫入 research/ai-literacy-scope-criteria.md；丹麥 UVM 讀取網址改為 /aktuelt/nyheder；arXiv 以公告日為首發日寫入 research-tools-guide.md 3.4；KICE 研究板讀取網址為 `resrchBoard/list.do?cate=0&m=030109&s=kice`。
- **GitHub 權限：** 本 session 推送仍回 403，請管理者重新連結 GitHub（https://claude.ai/connect-github ）。

## 請管理者用瀏覽器處理（2026-12-23）

| 序 | 項目 | 要什麼 | 期限 |
|---|---|---|---|
| 1 | https://doi.org/10.1111/bjet.70105 （J04；12-18 列） | Wiley 文章頁摘要截圖，用來判學段與國別 | 12-23（今日到期） |
| 2 | https://doi.org/10.1177/17577438261515464 （D20261220-06 書目型；12-20 列） | SAGE 文章頁摘要截圖，可升為作者摘要型 | 12-23（今日到期） |
| 3 | https://doi.org/10.2139/ssrn.7829961 （12-19 列） | SSRN 頁的 Posted 日期與是否有更早版本 | 12-23（今日到期） |
| 4 | https://doi.org/10.3390/bs16122419 （D20261218-02 書目型；12-18 列） | MDPI 文章頁摘要與 Published 日期截圖 | 12-24 |
| 5 | 週四政策列表 11 站（12-18 列，網址見 2026-12-18-daily-check） | 12-10 以後與中小學 AI 相關的新項目 | 12-24 |
| 6 | https://doi.org/10.1080/10494820.2026.2779343 （J40；12-20 列） | T&F 文章頁摘要截圖或全文 PDF | 12-25 |
| 7 | https://doi.org/10.1002/jcal.70399 （D20261219-02 書目型；12-19 列） | Wiley 文章頁摘要截圖，可升為作者摘要型 | 12-25 |
| 8 | https://unesdoc.unesco.org/ark:/48223/pf0000400075 與 pf0000399997 （12-19 列） | 文件上網日期與內容 | 12-25 |
| 9 | https://doi.org/10.1016/j.compedu.2026.105827 （J01；12-20 列） | ScienceDirect 的 Available online 日期與摘要截圖 | 12-26 |
| 10 | https://doi.org/10.33225/jbse/26.25.1087 （D20261221-02 書目型；12-21 列） | 文章頁摘要截圖，可升為作者摘要型 | 12-26 |
| 11 | https://doi.org/10.1002/jcal.70402 （J06；12-22 列） | Wiley 文章頁或全文方法節，確認數學教師學段 | 12-27 |
| 12 | https://doi.org/10.1080/00220671.2026.2779773 （12-22 列） | T&F 文章頁摘要截圖（OpenAlex 已有摘要，需出版者版本） | 12-27 |
| 13 | https://doi.org/10.58421/gehu.v5i6.1616 （D20261221-03 書目型；12-21 列） | 文章頁摘要截圖，可升為作者摘要型 | 12-27 |
| 14 | https://doi.org/10.3390/educsci16122190 （D20261222-01 書目型；12-22 列） | MDPI 文章頁摘要與 Published 日期截圖 | 12-28 |
| 15 | https://doi.org/10.1123/jtpe.2025-0401 （本期新列） | Human Kinetics 文章頁的 Published online 日期 | 12-29 |
| 16 | https://doi.org/10.1016/j.caeai.2026.100705 （J02；本期新列） | ScienceDirect 的 Available online 日期與納入研究的學段分布 | 12-30 |
| 17 | https://doi.org/10.58421/gehu.v5i6.2196 （D20261207-03；12-21 列） | 全文 PDF，核對方法節樣本 | 週報出刊前 |

- 結案移除：ILLT `10.1080/17501229.2026.2780762`（OpenAlex 摘要顯示為大學生，higher_ed）。

## 補登（2026-12-23，管理者決定後）

- **管理者決定：** 2026-12-23 在每日短訊 session 回覆「依照建議」：Arşiv Dünyası、Frontiers in Public Health、GEHU 2524 收；Jurnal Pendidikan Sains Dan Matematik Malaysia `jpsmm.vol16.2.5.2026`、Journal of Special Education Technology `01626434261520200` 不收。
- **補登 3 則**（KB-2026-0714～0716，候選 W2026-12-18-A28～A30；issues.json 加 revised_on，corrections.json 加 daily-2026-12-23-r1）：
  - D20261223-03 Arşiv Dünyası〈REDEFINING INFORMATION LITERACY AND SCHOOL LIBRARIANSHIP IN THE AGE OF GENERATIVE ARTIFICIAL INTELLIGENCE …〉（A，作者摘要型；DergiPark 頁 200，Publication Date 2026-12-22）
  - D20261223-04 Frontiers in Public Health〈Research on the relationship between the use of artificial intelligence personalized learning platforms …〉（B，作者摘要型；Frontiers 頁 200，Published 2026-12-22；組間差異與效果量不寫入）
  - D20261223-05 Journal of General Education and Humanities〈Integrating Generative AI Scaffolding into the Teaching–Learning Cycle …〉（B，書目型；出版社頁為機器人驗證頁，首發日依 Crossref published-online 2026-12-22）
- **第二輪：** 隔離子代理逐句對照原文。03 需小修：中文譯名改為「學校圖書館專業」，摘要歸屬改為「研究結果指出」，分類理由分開觀察內容與資訊查證，書目行補註國別土耳其；04 需修正：摘要末句原譯「在螢幕時間較長的情況下」為誤譯（原文指暴露組螢幕時間較長的組間差異），改為作者結論的保留語；改後末句含「因果」被出版閘門擋下，刪去末句與對應摘錄，作者對證據性質的保留改記於範圍說明；05 通過，中文譯名改為「教與學循環」。同一模型，非獨立審閱。
- **瀏覽器清單新增：** https://doi.org/10.58421/gehu.v5i6.2524 （D20261223-05 書目型）文章頁摘要截圖，可升為作者摘要型，期限 12-29。
