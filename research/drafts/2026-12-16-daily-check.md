# 每日短訊查核紀錄：2026-12-16（2 則）

> 每日短訊例行作業，由排程觸發，在每日短訊專用 session 執行。今天週三，候選池沿用 `2026-12-11_2026-12-17.json`。
> - **檢索：** 三個子代理分頭執行（國際研究、國際政策、臺灣中央來源），判讀由本 session 複核。每個來源只查一次。
> - **查詢時間：** 2026-12-16T00:23Z–01:02Z（UTC）。
> - **請求紀錄：**
>   - 都沒帶 email 或 mailto，沒換 User-Agent，沒用無頭瀏覽器。
>   - T&F、Emerald 回 403，REDIMAT 回驗證頁，IEEE Xplore 回 202 空頁，都未繞過。
>   - 韓國教育部第 1 次 curl 連線錯誤（rc=35），第 2 次取得。
> - **結果：國際 2 則，臺灣 0 則。** 知識庫 KB-2026-0685～0686（候選 W2026-12-11-A10～A11）。
>   - D20261216-01 Educational Technology Research and Development `10.1007/s11423-026-10770-4`（J07；B）
>   - D20261216-02 Frontiers in Education `10.3389/feduc.2026.1942090`（J29；A）
> - **第二輪：** 隔離子代理逐句對照出版社頁（Frontiers 頁含全文），同一模型，非獨立審閱。
>   - Educational Technology Research and Development：需小修；範圍說明刪去摘要未寫的「單組」「沒有對照組」；摘要改「年幼學習者」（照原文 young learners）、「有序網路分析」；知識庫加 TOPIC_INTERVENTION。
>   - Frontiers in Education：需小修；摘要刪去所引句未寫的「師生」，結果句加「作者報告」；學段代碼依學生 15–19 歲改為 STAGE_UPPER_SECONDARY。摘要未寫國別，國別碼也不在既有對照表，知識庫不標研究國別，國別只寫在範圍說明。
> - **GitHub：** 本 session 的 git 推送仍回 403；依管理者 12-05 指示，經管理者帳號的 Composio GitHub 連線提交、開 PR 與合併。

## 國際

### 研究查詢

| 來源 | 查詢 | 狀態 | 結果 |
|---|---|---|---|
| Crossref | from／until-created 12-15～12-16，六組關鍵詞 | 200 | 740／4235／961／1058／2361／1316（每組依相關度讀前 60 筆） |
| Crossref（proceedings-article） | 同日期 | 200 | 248／311／38／272／301／1886 |
| Crossref（監測期刊 ISSN，J01–J53，6 批） | 帶與不帶 AI 詞 | 200 | 不帶 212 筆，帶 AI 詞 26 筆，全部讀完 |
| 教學代理人 | Crossref（12-08 起，取 100）、OpenAlex（28 筆，未見 4 筆）、arXiv（0） | 200 | 無合格項目 |
| arXiv API | 四組，12-08～12-16 | 200 | 0／1／0／0；唯一一筆 2612.22620 是研究生課程，不收 |
| arXiv /new 與 pastweek | cs.CY、cs.HC | 200 | 週二（12-15）批次已補篩：313 個 ID 中未見 104 個，逐筆篩過；週三批次在 01:01Z 仍未公布，明日補篩 |

- Crossref 去重後 881 筆，其中已見 85 筆；未見且同時涉 AI 與 K-12 的 83 筆逐筆人工篩過。alphaXiv 未使用。
- **回查：**
  - J01 `compedu.2026.105817`、`105820`，J20 `tate.2026.105955`：Crossref 與 OpenAlex 仍然沒有摘要，Crossref 沒有 published-online，學段不明。
  - J40 `10494820.2026.2774926`（EduAIF）：仍只有 OpenAlex 還原摘要，維持 A、k12，等 T&F 頁原文。
  - J26 `17439884.2026.2773371`：OpenAlex 還原摘要（不是原文）顯示，研究對象是智利面向勞動力的 AI 素養計畫，24 名關係人訪談，audience 改判 adult，不收，從瀏覽器清單撤下。

**收錄：**
- **D20261216-01** Educational Technology Research and Development `10.1007/s11423-026-10770-4`〈Beyond revision: understanding collaborative feedback processing with AI-enabled multimodal feedback〉（J07）
  - 首發：Springer 頁 Published 15 December 2026，citation_online_date 與 Crossref published-online 都是 2026-12-15。OpenAlex 篇名查詢未見更早版本。
  - 作者：新加坡南洋理工大學國立教育學院。
  - 摘要依據：Abstract 第 3、4、5 句；學習成果與回饋處理軌跡的關聯等發現、設計建議都不寫入。
  - 判定：B（S-LRN），k12；新加坡兩校四班 82 名國小低年級學生，單組並有前後測，沒有對照組。
  - 同團隊另有一篇質性個案研究刊於 Computer Assisted Language Learning（2026-10-19），不是本篇的早期版本，寫入範圍說明。
- **D20261216-02** Frontiers in Education `10.3389/feduc.2026.1942090`〈AI-first help-seeking: development and validation of a scale for measuring instrumental and executive AI help-seeking〉（J29）
  - 首發：頁面 Published 15 December 2026（citation_online_date 11-04 是接受日），Crossref published-online 2026-12-15。OpenAlex 篇名查詢未見更早版本。
  - 作者：巴勒斯坦 An-Najah National University。
  - 摘要依據：Abstract 第 2、3、4、6 句。
  - 判定：A（S-LRN、S-ETH），k12。研究重點是師生先用 AI 再自己思考的求助與依賴行為，依準則判 A。
  - 摘要沒寫學段與國別，依全文為巴勒斯坦中學生與教師（學生 297 人、教師 208 人），寫入範圍說明；作者自述聚合與區辨效度證據不一。

**列管理者決定：**
- **清單外 Journal of Computer and Education Research `10.18009/jcer.1913777`**〈The Effect of Structured AI-Supported Vocabulary Learning on Vocabulary Achievement and Learner Autonomy among Turkish Eighth-Grade EFL Learners〉
  - DergiPark 出版，首發 2026-12-15（頁面與 Crossref 一致）。
  - 內容：土耳其 60 名八年級學生，四週準實驗，有對照組。
  - 判定：B（S-LRN），k12。
  - 期刊收錄與審查方式未核實。**建議收**，作者摘要型，只寫設計與樣本，效果量與成效不寫入。期限 12-22。

**待定與清單外觀察（不列建議）：**
- arXiv 2612.21169（ASSISTments 團隊）：用 LLM 預先生成並篩選七年級數學錯答提示，21,692 名學生的隨機試驗；學生沒有直接與 AI 互動，B／C 邊界，可能屬系統後端的 C。
- Information and Learning Sciences `ils-04-2026-0122`（Emerald，1–3 年級閱讀共同設計）：Crossref published-online 是未來日期（12-17），同計畫已有 2026 年研討會版本，暫緩。
- Learning: Research and Practice `23735082.2026.2777630`（土耳其中學數學 AI 輔助解題）：T&F 403，沒有摘要；清單外，暫不列瀏覽器清單。
- Open Journal of Social Sciences `jss.2026.1412015`（菲律賓 198 名教師）：出版商品質訊號弱，比照 11-13 前例不收。
- REDIMAT `redimat.18836`：出版社頁是驗證頁，AI 只是部分內容，不收。
- RSIS 兩篇、JARE、Saintek、Arandu Poty、IEEE SMAP 等：品質或日期有疑點，不收。

**不收：** 回顧（Middle Grades Review `mgr.375`、Education 3-13 `2777356`、J29 `1966619`）；大學、研究生或職前（J32、J36、J29 `1956173`、`1882903`、J47、J11 等）；C 類（J06 `jcal.70373`、J47 `16122155` 等）；首發早於 12-09 者。

### 政策查詢

| 來源 | 狀態 | 結果 |
|---|---|---|
| GOV.UK DfE、Ofqual、Ofsted | 200 | DfE 約 12 則、Ofqual 9 則，都沒有 AI；Ofsted 無新項目 |
| GOV.UK 全站 AI × education | 200 | 〈Essential digital skills standards: 2026〉改版（邊界，見下）；首相〈Plan for Britain will treat AI as foundational to the economy〉（C，見下）；Home Office AI 研究合集等 C |
| DfE 諮詢網站 | 200 | 無變動 |
| Federal Register | 200 | 12-15 期 ED 只有 2026-25504（高教，C）；12-16、12-17 期讀取時尚未入庫；public inspection 的 ED 3 筆都是資訊蒐集案，C；"AI literacy" 0 筆 |
| MEXT | 200 | 新着 5 則、報道発表 5 則，都沒有 AI；**12-11 大臣記者會文字版已上網**，「情報の新教科・領域」那段談時數與情報活用能力，全文沒有 AI，C |
| 中教審部會索引頁 | 200 | **002** 最新第 166 回（12-03）、**004** 最新第 138 回（12-11）、**101** 最新第 24 回（12-07）、**129** 最新第 1 回（12-08），四頁都沒有新資料；次期學習指導要領尚無正式答申 |
| 中國教育部、中國政府網 | 200 | 要聞、工作動態等四頁與 12-15 逐位元相同，疑似列表停滯，明日再確認；中國政府網 2 則，與教育無關 |
| 香港政府新聞公報 | 200 | 12-15 全日英 37 則、中 41 則：衞生署屏幕與社交媒體建議、創科局大灣區 AI 大會致辭等，都是 C |
| 韓國教育部 | 200（第 2 次） | 108096～108098 三則；108097 多元文化教育成果分享，AI 只出現在優秀案例清單兩行，C |
| KICE、KERIS | 200 | 無新稿；KICE 研究板仍為 3961 |
| UNESCO newsroom、Eurydice | 200 | UNESCO 5 則文章與 3 則活動頁，都是 C；Eurydice 無變動 |

**收錄：** 無。

**邊界（都不發）：**
- **英國 DfE〈Essential digital skills standards: 2026〉**（change_history 2026-12-15）：標準已納入辨識 AI 生成內容等 AI 相關技能，但對象是成人數位技能資格，不是 k12，不發，可作月報背景。
- **英國首相府〈Prime Minister: Plan for Britain will treat AI as foundational to the economy〉**（12-15）：國家 AI 經濟政策預告，與教育相關只有順帶語句，C。新聞稿說 Plan for Britain 於 12-17 發布，屆時看全文有無學校或 AI 技能章節。

- 韓國〈초‧중등 생성형 인공지능 활용 가이드〉仍未發布。
- **E5a：** 12-09～12-16 未漏收。
- **明日補查（12-17 週四，另有週四必查）：**
  - Federal Register 12-16、12-17 期。
  - 英國 Plan for Britain 全文。
  - MEXT 12-15 大臣記者會文字版。
  - 中教審：004 第 138 回議事録、是否有正式答申、129 WG 第 2 回開催資訊。
  - 中國教育部各列表頁是否停滯。
  - 香港 12-16 全日新聞公報。
  - 韓國生成式 AI 活用指引、KICE 公感論壇會後稿。
  - arXiv 週三批次。

## 臺灣

| 來源 | 狀態 | 新筆數（12-15 08:23 後） | AI 命中 |
|---|---|---|---|
| 教育部即時新聞 RSS | 200 | 3 | 1 則〈從素養扎根到與AI共學，教育部陪伴孩子迎向未來〉（見下，不發）；實習主管會議、技職之光兩則 AI 只是順帶，C |
| 國教署即時新聞 | 200 | 1（與教育部 RSS 重複） | C |
| 資科司 RSS | 200 | 1（與教育部 RSS 重複） | 同下 |
| 師培藝教司、學特司 RSS | 200 | 0／0 | — |
| 行政院公報開放資料 | 200 | 補查 115-12-15 期 14 筆 | 國教署 170136 學生事務補助要點修正，沒有 AI；115-12-16 期查詢時尚未上架，明日補查 |
| 行政院本院新聞 | 200 | 1 | 〈出席數位韌性論壇 卓揆：三大面向推動AI發展…〉：AI 新十大建設、算力與產業，沒有教育內容，C |
| 國科會、數位部 | 200 | 0／1 | 數位部與勞動部 AI 風險分類框架，對象是企業與勞工，C |

- **教育部〈從素養扎根到與AI共學，教育部陪伴孩子迎向未來〉**（資科司，12-15 10:07） https://www.edu.tw/News_Content.aspx?n=9E7AC85F1954DDA8&s=806FE1072B722C1E
  - 主體是推介 9 月 10 日已發布的三本指引（校長、教師、家長）與三本學生 AI 學習應用手冊。這些文件已入庫為 KB-2026-0239～0244，首發 2026-09-10。
  - 新聞另提到 PISA 2029 將首度施測「媒體與人工智慧素養」，以及「115至118年AI人才方舟計畫」以 AI 素養框架為基礎（計畫已入庫 KB-2026-0095），並引述一位校長、一位教師的說法。
  - 判定：內容屬 A，但這是既有文件的再次推介，不是新首發；比照 11-13 院長致詞只重述既有計畫判不發、12-12 中教審第 138 回轉載不另發的前例，**不發**。若管理者認為應以新聞發布本身收錄，可在 12-22 前補發。
- **E5a：** 12-09～12-16 未漏收。唯一缺口是行政院公報 115-12-16 期，明日補查。

## 需要管理者處理

- **本日新列：**
  - Journal of Computer and Education Research `10.18009/jcer.1913777`：建議收（作者摘要型，成效不寫入），期限 12-22。
  - 教育部〈從素養扎根到與AI共學〉：判為既有文件再推介，不發；若要收錄，期限 12-22。
- **前日未決（12-15 列，期限 12-21，都建議收）：**
  - European Journal of Educational Research `10.12973/eu-jer.16.1.329`（作者摘要型，只寫設計與樣本）。
  - Frontiers in Psychology `10.3389/fpsyg.2026.2012687`（作者摘要型）。
  - Early Childhood Education Journal `10.1007/s10643-026-02392-5`（作者摘要型，成效不寫入）。
  - Journal of Digital Educational Technology `10.29333/jdet/20107`：建議暫不收。
  - KICE《교육광장》第 93 號：建議不發每日短訊，作週報選讀候選。
- **丹麥 UVM 來源網址：** 請轉告編輯 session。
- **GitHub 權限：** 本 session 推送仍回 403，請管理者重新連結 GitHub（https://claude.ai/connect-github ）。

## 請管理者用瀏覽器處理（2026-12-16）

| 序 | 項目 | 要什麼 | 期限 |
|---|---|---|---|
| 1 | 12-10 週四政策列表掃描（11 站）與丹麥 UVM 補讀（見 2026-12-10-daily-check）；12-10 列 | 各站 12-03 以後與中小學 AI 相關的新項目 | 12-17 |
| 2 | https://doi.org/10.1080/10494820.2026.2774926 （J40 EduAIF；12-13 列，已判 A、k12） | T&F 文章頁摘要截圖或全文 PDF，可直接補發為作者摘要型 | 12-19 |
| 3 | https://doi.org/10.1016/j.tate.2026.105955 （J20；12-15 列） | ScienceDirect 的 Available online 日期與摘要截圖，或全文 PDF | 12-21 |
| 4 | https://doi.org/10.1016/j.compedu.2026.105817 （J01；12-10 列） | ScienceDirect 的 Available online 日期與摘要截圖，或全文 PDF | 12-16（今日到期） |
| 5 | https://doi.org/10.1016/j.compedu.2026.105820 （J01；12-11 列） | ScienceDirect 的 Available online 日期與摘要截圖，或全文 PDF，用來判學段與首發日 | 12-17 |
| 6 | https://doi.org/10.3390/educsci16122128 （J47；D20261211-01 書目型；12-11 列） | MDPI 文章頁摘要與 Published 日期截圖，或全文 PDF（開放取用），可升為作者摘要型 | 12-17 |
| 7 | https://doi.org/10.1177/17411432261510866 （D20261213-03 書目型；12-13 列） | SAGE 文章頁摘要截圖或全文 PDF，可升為作者摘要型 | 12-16（今日到期） |
| 8 | https://doi.org/10.1021/acs.jchemed.6c00659 （D20261213-04 書目型；12-13 列） | ACS 文章頁摘要截圖或全文 PDF，可升為作者摘要型 | 12-16（今日到期） |

- 撤下：J26 `17439884.2026.2773371`（對象為勞動力，不收）。
- 已過期移除，轉週報或月報背景：EMAL `17411432261509358`（D20261209-03，期限 12-15）。
