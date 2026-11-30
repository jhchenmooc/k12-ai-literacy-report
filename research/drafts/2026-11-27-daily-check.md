# 每日短訊查核紀錄：2026-11-27（1 則）

> 每日短訊例行作業，由排程觸發，在每日短訊專用 session 執行。今天週五，新的一週候選池（2026-11-27_2026-12-03）已以 scaffold-weekly 建檔。
> - **檢索：** 三個子代理分頭執行（國際研究、國際政策、臺灣中央來源）；判讀由本 session 複核。只查一次。
> - **查詢時間：** 2026-11-27T00:24Z–00:35Z（UTC）。
> - **請求紀錄：** 都沒帶 email 或 mailto；沒換 User-Agent；沒用無頭瀏覽器。MDPI、T&F、ScienceDirect、Emerald 出版社頁回 403，未繞過。韓國教育部 보도자료 curl 第 6 次成功。
> - **結果：1 則，國際研究。** D20261127-01 Education and Information Technologies 14188（作者摘要型，B，S-LRN）。國際政策 0 則；臺灣 0 則。
>   - 知識庫：KB-2026-0629（候選 W2026-11-27-A01）。
>   - 第二輪：隔離子代理逐句對照出版社頁，判定需修改（摘錄句改用原文窄空白、「國中生」改為「中學生（middle school students）」並註明原文未載年級、知識庫學段改標中學），已修正。同一模型，非獨立審閱。
> - **GitHub 寫入：** 2026-11-24 起 git 推送回 403；本分支接在本機未推送的 11-24～11-26 之後。

## 國際

### 研究查詢

| 來源 | 查詢 | 狀態 | 結果 |
|---|---|---|---|
| Crossref | from／until-created 11-26～11-27，六組關鍵詞，rows=60 | 200 | 642／3020／810／995／1669／1059 |
| Crossref（proceedings-article） | 同日期 | 200 | 127／145／25／47／156／95，無合格項目 |
| Crossref（監測期刊 ISSN，J01–J53，6 批） | 帶與不帶 AI 詞 | 200 | 不帶 291 筆、帶 AI 詞 44 筆 |
| 教學代理人 | Crossref、OpenAlex（11-19 起）、arXiv | 200 | 無新合格項目 |
| arXiv | API；cs.CY、cs.HC /new（11-26 批） | 200 | 無 K-12 正式論文 |
| alphaXiv | discover_papers，11-19 後 | 成功 | 10 筆皆預印本，不收 |

**收錄：**
- **D20261127-01** Education and Information Technologies `10.1007/s10639-026-14188-6`（J05）〈Investigating the effectiveness and boundary conditions of generative AI scaffolding in science game-based learning〉：Published: 26 November 2026；80 名 middle school 學生（原文未載年級）、兩組各 40 人的準實驗，倫理聲明載經嘉興實驗中學授權；摘要第 2～5 句，組間比較與子群結果不寫入；B（S-LRN）。

**待管理者決定：**
- AI, Brain and Child（觀察池）`10.1007/s44436-026-00049-z`〈Integrating an AI robot into a Chinese language classroom: A mixed-methods study〉：Published 26 November 2026；87 名國小二年級學生 8 週準實驗加訪談；B（S-LRN）。
- Journal of Educational Administration（清單外）`10.1108/jea-03-2026-0137`〈School leaders' artificial intelligence self-efficacy: implications for workload and well-being〉：Crossref published-online 2026-11-27、Emerald 403；土耳其 415 名學校領導者；A（T-BAS、T-PD）；如收只能書目型。
- Frontiers in Education（J29）`10.3389/feduc.2026.1993600`〈How much selection would be enough? bounding the learning claim of El Salvador's artificial intelligence tutoring pilot〉：Published 26 November 2026（citation_online_date 10/29 為接受日）；以已公布分數與 PISA 2025 分布推算所需篩選強度的二次分析，無自有樣本；B，邊界。

**待補與觀察：**
- Education Sciences（J47）`10.3390/educsci16122028`：319 名國小職前與在職教師的生成式 AI 準備度問卷加 18 人訪談；職前與在職比例不明，MDPI 403；列瀏覽器清單。
- ILE `10.1080/10494820.2026.2767865`（汽車職業教育生成式 AI）：無摘要、T&F 403，學段不明。
- 清單外觀察：AI and Ethics `10.1007/s43681-026-01510-8`（美國各州 K-12 AI 政策倫理框架分析，概念性）；JERLRA、IJRISS、UCIC 2026 論文集（審查品質無法核實）；Computers & Education: X Reality 100192（無摘要）。
- 不收：高教（caeai 100696、100698、ejed 70962、ILE 2766316、Discover Education 02454、02424）；職前（feduc 1956463 等）；回顧與理論（Discover Education 02465、02469、02470，feduc 1989173）；C 與無關多篇；International Journal of Applied Linguistics 依不收出處排除。
- 回查：JLS 2750127、ILE 2755543 仍無 Crossref 摘要；arXiv 2611.21306 無變化。

### 政策查詢

| 來源 | 狀態 | 結果 |
|---|---|---|
| GOV.UK DfE | 200 | 約 25 件；〈Working lives of teachers and leaders: wave 5〉（11-26）：40 頁報告中 AI 僅一小節（79% 教師與領導者曾於職務中使用 AI），依「AI 只是大文件一小部分」判 C，列月報背景；其餘無 AI |
| GOV.UK Ofqual | 200 | 10 件；董事會 3 月 18 日紀錄提到將研究 AI 用於命題與品保，會議紀錄，C |
| GOV.UK Ofsted、全站 AI × education | 200 | 一般或公部門 AI，C |
| DfE 諮詢網站 | 200 | 與昨天相同 |
| Federal Register | 200 | 11-27 期 ED 2 件（11-25 已判 C）；public inspection 無新 ED 文件 |
| MEXT | 200 | 全国学力調査專家會議配付資料與開會通知，不屬每日類型；指引頁仍為 Ver.2.0 |
| 中國教育部 | 200 | 無新項目 |
| 香港政府新聞公報 | 200 | 11-26 全日列表筆數偏少（英 30、中 33），可能不完整，明日重抓；11-27 尚無公報 |
| 韓國教育部 | 200（第 6 次） | 107855 올해의 수업 혁신 교사상（hwpx 無 AI）；107856～107858、107868 依標題判 C |
| KICE | 200 | 5102262 轉載高校學分制，C；研究板仍為 3948 |
| KERIS | 200 | 559 三星夢想獎學財團協約、558 阿聯教育部訪問，C |
| UNESCO、Eurydice | 200 | 無 AI 教育新項目 |

- **E5a：** 11-20～11-27 未見漏收。

## 臺灣

| 來源 | 狀態 | 新筆數（11-26 08:23 後） | AI 命中 |
|---|---|---|---|
| 教育部即時新聞 RSS | 200 | 5 | 藝教30論壇（AI 為多項議題之一，C）、資安教育訓練（對象為資安人員，C）、臺美教育合作備忘錄（大學，C）；其餘無 AI |
| 資科司、國教署、師培藝教司 | 200 | 重複 | — |
| 學特司 RSS、數位部 | 200 | 0 | — |
| 行政院公報開放資料 | 200 | 115-11-26 期 7 筆 | 國教署令修正國中小活化教學補助要點附表，無 AI，C |
| 行政院本院新聞 RSS | 200 | 7 | 防詐提醒提到 AI 深偽，對象一般民眾，C |
| 國科會 RSS | 200 | 1（臺法科技獎） | 0 |

- **E5a：** 11-20～11-27 未漏收。
- **資訊月教育部專場論壇（11-14）：** 仍無新聞稿。

## 需要管理者處理

- **GitHub 寫入權限：** 本 session git 推送回 403；請重新連結 GitHub。11-24～11-27 四期在本機依序待推。
- **單篇例外與邊界待定：** AI, Brain and Child 49；JEA 0137；Frontiers 1993600。

## 請管理者用瀏覽器處理（2026-11-27）

| 序 | 項目 | 要什麼 | 期限 |
|---|---|---|---|
| 1 | https://doi.org/10.1111/ejed.70956 （J49；D20261124-01 書目型；11-24 列） | Wiley 文章頁摘要截圖或全文 PDF（可升作者摘要型） | 11-30 |
| 2 | https://doi.org/10.1177/07356331261504306 （J36；D20261124-02 書目型；11-24 列） | Sage 文章頁摘要截圖或全文 PDF（可升作者摘要型） | 11-30 |
| 3 | https://doi.org/10.1080/10508406.2026.2750127 （J16；AI 故事建議與兒童寫作；11-24 列） | T&F 文章頁 Published online 日期與摘要截圖 | 11-30 |
| 4 | https://doi.org/10.1080/10494820.2026.2755543 （J40；元宇宙中幼兒與 AI 虛擬角色；11-25 列） | T&F 文章頁 Published online 日期與摘要截圖（確認幼兒年齡） | 12-01 |
| 5 | https://doi.org/10.3390/educsci16122028 （J47；國小教師生成式 AI 準備度；本期新列） | MDPI 文章頁方法節截圖（職前與在職教師比例） | 12-03 |
| 6 | 11-26 週四政策列表掃描與臺灣期刊清單（見 2026-11-26-daily-check） | 各站 11-19 後新項目；臺灣期刊相關篇目 | 政策 12-03；期刊 12-02 |
