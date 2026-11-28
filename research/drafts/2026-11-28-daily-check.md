# 每日短訊查核紀錄：2026-11-28（4 則）

> 每日短訊例行作業，由排程觸發，在每日短訊專用 session 執行。今天週六。
> - **檢索：** 三個子代理分頭執行（國際研究、國際政策、臺灣中央來源），判讀由本 session 複核。只查一次。
> - **查詢時間：** 2026-11-28T00:24Z–00:32Z（UTC）。
> - **請求紀錄：** 都沒帶 email 或 mailto，沒換 User-Agent，沒用無頭瀏覽器。Wiley、T&F、MDPI、Emerald 出版社頁回 403，未繞過。韓國教育部 107869 附件 hwpx 第 3 次下載成功；107904 原頁 10 次都 connection reset，未讀到。
> - **結果：國際 4 則，臺灣 0 則。**
>   - 國際研究 3 則：
>     - D20261128-01 Education and Information Technologies 14190（作者摘要型，A）
>     - D20261128-02 Discover Education 02389（作者摘要型，A）
>     - D20261128-03 BJET 70103（書目型，A）
>   - 國際政策 1 則：D20261128-04 韓國教育部 107869（官方摘要型，A）
>   - 知識庫：KB-2026-0630～0633（候選 W2026-11-27-A02～A05）。
>   - 第二輪：隔離子代理逐句對照原文。
>     - 研究 3 則：EAIT 需修改（範圍說明「在職」原文未載，改為「K-12 教師」並註明未核實），其餘通過。
>     - 韓國 1 則：需修改（「小時」改「節」、「中小學」改「初等與中等學校」、目標改「另列」、摘錄補붙임2 目的、主要課題與教師社群兩列），已修正。
>     - 同一模型，非獨立審閱。
> - **GitHub 寫入：** 2026-11-24 起 git 推送回 403。本分支接在本機未推送的 11-24～11-27 之後。

## 國際

### 研究查詢

| 來源 | 查詢 | 狀態 | 結果 |
|---|---|---|---|
| Crossref | from／until-created 11-27～11-28，六組關鍵詞，rows=60 | 200 | 558／2481／674／857／1493／980 |
| Crossref（proceedings-article） | 同日期 | 200 | 124／140／25／456／145／113，無合格項目 |
| Crossref（監測期刊 ISSN，J01–J53，6 批） | 帶與不帶 AI 詞 | 200 | 不帶 230 筆，帶 AI 詞 32 筆 |
| 教學代理人 | Crossref、OpenAlex（11-20 起）、arXiv | 200 | 無新合格項目 |
| arXiv | API；cs.CY、cs.HC /new | 200 | 11-26 後無新公告批次，API 3 筆皆已見 |
| alphaXiv | discover_papers，11-20 後 | 成功 | 9 筆皆已見或預印本 |

**收錄：**
- **D20261128-01** Education and Information Technologies `10.1007/s10639-026-14190-y`（J05）
  - 篇名：〈Beyond technology acceptance: design thinking and teachers' pedagogical use of generative artificial intelligence〉
  - 首發日：Published: 27 November 2026
  - 研究內容：越南 1,053 名 K-12 教師的 SEM 調查
  - 摘錄：摘要第 3～6 句
  - 判定：A（T-TEA、T-BAS）
- **D20261128-02** Discover Education `10.1007/s44217-026-02389-7`（J32）
  - 篇名：〈Perspectives of mathematics and science teachers on artificial intelligence through an extended Technology Acceptance Model〉
  - 首發日：Published: 27 November 2026
  - 研究內容：巴林公立學校 258 名在職數學與自然科教師的問卷
  - 摘錄：摘要第 3、4、5、7 句
  - 判定：A（T-TEA、T-PD）
- **D20261128-03** BJET `10.1111/bjet.70103`（J04）
  - 篇名：〈Cautious or dependent? The relationship between DHH students' GenAI use behaviours and digital literacy development〉
  - 書目型：Wiley 403；首發日依 Crossref published-online 2026-11-26（出版社頁讀取失敗）
  - Crossref 紀錄 11-27 04:58Z 才建立，晚於前一日查詢，不是漏收
  - 研究內容：特殊需求中學 24 名聽障學生的單組準實驗，介入成效不寫入
  - 摘錄：Crossref 摘要第 4 句
  - 判定：A（S-ETH、S-LRN）

**待管理者決定：**
- Frontiers in Psychology（清單外）`10.3389/fpsyg.2026.1998250`
  - 篇名：〈Development and validation of a generative AI readiness scale for K-12 teachers: knowledge, beliefs, practice and the regulation of cognitive offloading〉
  - 首發日：Front. Psychol., 27 November 2026（citation_online_date 11-06 為接受日）
  - 研究內容：中國 284 名 K-12 教師的量表發展
  - 判定：A（T-BAS、T-TEA、T-ETH）
  - 依 11-21 fpsyg 1973288 先例，要收需單篇例外。
- Frontiers in Education（J29）`10.3389/feduc.2026.2020573`
  - 篇名：〈Designing REVEAL: a generative AI tool to support viewing and discussing educational videos in K–2 literacy and mathematics instruction〉
  - 首發日：27 November 2026
  - 研究內容：
    - 文章類型為「Curriculum, Instruction, and Pedagogy」，不是 Original Research
    - 形成性設計活動：29 名教師與輔導員焦點團體，11 人原型測試
  - 判定：B（T-TEA）
  - 建議：接近工具設計個案，建議不發，轉月報背景。
- 前期未決：AI, Brain and Child 49（觀察池）、JEA 0137（清單外，書目型）、Frontiers 1993600（二次分析，邊界）。

**待補與觀察：**
- 回查結果：
  - JLS 2750127、ILE 2755543 仍無 Crossref 摘要，T&F 403。
  - Education Sciences 2028 有摘要（319 名職前與在職教師），比例仍不明，MDPI 403。
  - JEA 0137：Emerald 403。
- 清單外觀察：
  - IJER（南非 FEDSAS 調查）
  - Physics Education（LLM 產生物理模擬，師生未互動，偏 C）
  - AI, Brain and Child 00048（幼教人員論壇貼文分析）
  - Telematics and Informatics 102491（無摘要）
  - 會議論文（IEEE GHTC 等，無摘要）
- 不收：
  - 職前：EAIT 14183、Discover Education 02425 等。
  - 高教或成人：Behavioral Sciences 2269、TKL 10066、ILE 2769925 等。
  - 回顧：feduc 1922389、HSSC 09696。
  - C：feduc 1964084（LLM 當評分者）等。
  - CHB 109278：無法判讀（Elsevier 轉址頁、無摘要）。

### 政策查詢

| 來源 | 狀態 | 結果 |
|---|---|---|
| GOV.UK DfE、Ofqual、Ofsted | 200 | 5 件更新（早餐俱樂部、生涯課程目錄、特殊考量統計預告、IDSR），無 AI |
| GOV.UK 全站 AI × education、DfE 諮詢網站 | 200 | 非教育或與昨天相同 |
| Federal Register | 200 | 11-27 期 ED 2 件已記；11-28 無出刊；public inspection 無 ED |
| MEXT | 200 | 記者會見録、CS 檢討會等，無 AI；指引頁仍為 Ver.2.0 |
| 中國教育部 | 200 | 無新項目 |
| 香港政府新聞公報 | 200 | 11-26 重抓仍為英 30、中 33（列表無分頁，看似穩定）；11-27 英 51、中 54：生涯規劃研討會無 AI，創新科技及工業局 AI 科普周致辭屬演講；11-28 各 2 則 |
| 韓國教育部 | 200（第 1 次） | **107869 收錄**；107904〈교원 대상 무고성 아동학대 신고 제도 개선 방안〉原頁讀取失敗（connection reset），依標題判 C |
| KICE | 200 | 無新項目；研究板仍為 3948 |
| KERIS | 200 | 無新項目 |
| UNESCO | 200 | 6 則新連結；〈Open licensing in the age of AI〉為網路研討會報導、對象非 K-12，C；其餘無 AI |
| Eurydice | 200 | 丹麥 PISA 2025 措施（手機、Folkeskole），無 AI |

**收錄：**
- **D20261128-04** 韓國教育部 boardSeq 107869〈학교에서 시작된 인공지능(AI) 교육의 변화, 전국으로 확산한다〉
  - 首發日：單篇頁 2026-11-27；hwpx「배포 2026. 11. 27. (금) 08:00」
  - 形式：成果分享會公告。本 session 判斷含政策實質，摘錄只取定義、節數示例與目標，文件類型標 official_commentary。
  - 摘錄內容：
    - 2026 年 1,141 校
    - 國小 68 節以上、國中 102 節以上（附件標「예시안」）
    - 目標 2027 年 1,500 校、2028 年 2,000 校
  - 判定：A（S-BAS、T-PD）
  - 知識庫已有 3 月 KB-2026-0315（AI 重點學校本格運作），本則不寫「首次」。
- **E5a：** 11-21～11-28 未見漏收。

## 臺灣

| 來源 | 狀態 | 新筆數（11-27 08:23 後） | AI 命中 |
|---|---|---|---|
| 教育部即時新聞 RSS | 200 | 6 | 見下 |
| 資科司、師培藝教司、學特司 RSS | 200 | 重複 | — |
| 國教署即時新聞 | 200 | 0 | — |
| 行政院公報開放資料 | 200 | 115-11-27 期 8 筆 | 國教署令修正學習歷程檔案補助要點，無 AI，C |
| 行政院本院新聞 RSS | 200 | 0 | 檔案與前一日相同 |
| 國科會 RSS、數位部 | 200 | 0 | — |

教育部即時新聞 6 則：
- 〈從AI教學到產業實踐 教育部iLink計畫展現人社跨域新能量〉：有 AI 內涵，但對象為 33 所大專校院，不收。
- 臺美（麻州）教育合作備忘錄：數位學習只是議題之一，C。
- 美國教育主管訪團：無 AI。
- 校安人員頒獎、藝教30南區場、教師資格考試簡章：無 AI。

- **E5a：** 11-21～11-28 未漏收。

## 需要管理者處理

- **GitHub 寫入權限：** 本 session git 推送回 403，請重新連結 GitHub。11-24～11-28 五期在本機依序待推。
- **單篇例外與邊界待定：**
  - Frontiers in Psychology 1998250（清單外，A）
  - Frontiers in Education 2020573 REVEAL（建議不發）
  - AI, Brain and Child 49
  - JEA 0137
  - Frontiers 1993600

## 請管理者用瀏覽器處理（2026-11-28）

| 序 | 項目 | 要什麼 | 期限 |
|---|---|---|---|
| 1 | https://doi.org/10.1111/bjet.70103 （J04；D20261128-03 書目型；本期新列） | Wiley 文章頁摘要截圖或全文 PDF（可升作者摘要型） | 12-03 |
| 2 | https://doi.org/10.1111/ejed.70956 （J49；D20261124-01 書目型；11-24 列） | Wiley 文章頁摘要截圖或全文 PDF | 11-30 |
| 3 | https://doi.org/10.1177/07356331261504306 （J36；D20261124-02 書目型；11-24 列） | Sage 文章頁摘要截圖或全文 PDF | 11-30 |
| 4 | https://doi.org/10.1080/10508406.2026.2750127 （J16；11-24 列） | T&F 文章頁 Published online 日期與摘要截圖 | 11-30 |
| 5 | https://doi.org/10.1080/10494820.2026.2755543 （J40；11-25 列） | T&F 文章頁日期與摘要截圖（確認幼兒年齡） | 12-01 |
| 6 | https://doi.org/10.3390/educsci16122028 （J47；11-27 列） | MDPI 文章頁方法節截圖（職前與在職教師比例） | 12-03 |
| 7 | 11-26 週四政策列表掃描與臺灣期刊清單（見 2026-11-26-daily-check） | 各站 11-19 後新項目、臺灣期刊相關篇目 | 政策 12-03；期刊 12-02 |
