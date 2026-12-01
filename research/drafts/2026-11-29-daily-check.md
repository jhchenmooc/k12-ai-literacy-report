# 每日短訊查核紀錄：2026-11-29（3 則）

> 每日短訊例行作業，由排程觸發，在每日短訊專用 session 執行。今天週日。
> - **檢索：** 三個子代理分頭執行（國際研究、國際政策、臺灣中央來源），判讀由本 session 複核。只查一次。
> - **查詢時間：** 2026-11-29T00:23Z–00:30Z（UTC）。
> - **請求紀錄：**
>   - 都沒帶 email 或 mailto，沒換 User-Agent，沒用無頭瀏覽器。
>   - ScienceDirect、MDPI 出版社頁回 403，未繞過。
>   - 韓國教育部列表、原頁與附件多次 connection reset，重試後都讀到。
> - **結果：國際 3 則，臺灣 0 則。**
>   - 國際研究 2 則：
>     - D20261129-01 Education and Information Technologies 14193（作者摘要型，A）
>     - D20261129-02 Technology, Knowledge and Learning 10040（作者摘要型，B）
>   - 國際政策 1 則：D20261129-03 韓國教育部 107886（官方摘要型，A）
>   - 知識庫：KB-2026-0634～0636（候選 W2026-11-27-A06～A08）。
>   - 第二輪：隔離子代理逐句對照原文。
>     - EAIT 需修改：刪除無摘錄依據的「推理型」，補「內容面向的判斷較持平」，譯名改語序，範圍說明改引致謝並改為「摘要未述及成效測量」。已修正。
>     - TKL 通過，用字微調。
>     - 韓國通過，分類理由註明維度為歸類推定。
>     - 同一模型，非獨立審閱。
> - **GitHub 寫入：** 2026-11-24 起 git 推送回 403。本分支接在本機未推送的 11-24～11-28 之後。

## 國際

### 研究查詢

| 來源 | 查詢 | 狀態 | 結果 |
|---|---|---|---|
| Crossref | from／until-created 11-28～11-29，六組關鍵詞，rows=60 | 200 | 397／1248／376／589／926／544 |
| Crossref（proceedings-article） | 同日期 | 200 | 13／26／8／7／22／8，無合格項目 |
| Crossref（監測期刊 ISSN，J01–J53，6 批） | 帶與不帶 AI 詞 | 200 | 不帶 120 筆，帶 AI 詞 19 筆 |
| 教學代理人 | Crossref、OpenAlex（11-21 起）、arXiv | 200 | 無新合格項目 |
| arXiv | API；cs.CY、cs.HC /new | 200 | 週末無新公告批次；API 命中皆已見 |
| alphaXiv | discover_papers，11-21 後 | 成功 | 10 筆皆已見或不符 |

**收錄：**
- **D20261129-01** Education and Information Technologies `10.1007/s10639-026-14193-9`（J05）
  - 篇名：〈Innovative STEM-AI lesson design using reasoning-based AI and low-cost experimental kits in low-resource high schools: Teachers' perception study〉
  - 首發日：Published: 28 November 2026。
  - 研究內容：墨西哥 Guerrero 州 44 名高中 STEM 教師，研究者引導的介入（補充資料載明教師工作坊），以開放式問卷蒐集知覺。
  - 摘錄：摘要第 2、3、4、7 句。
  - 判定：依教師生成式 AI 教學培訓規則判 A（T-TEA、T-BAS）。子代理原判 B。
- **D20261129-02** Technology, Knowledge and Learning `10.1007/s10758-026-10040-5`（J09）
  - 篇名：〈ARCHIE: Comparing Engagement and Proficiency Differences in Chatbot-Supported EFL Reading with Network Analysis〉
  - 首發日：Published: 28 November 2026。
  - 研究內容：235 名日本高中生的 639 次閱讀與聊天機器人使用紀錄，以網絡分析處理。
  - 摘錄：摘要第 1、2 句；群體差異與結論不寫入。
  - 判定：B（S-LRN）。

**待補與觀察：**
- **暫緩：** Computers and Education: AI `10.1016/j.caeai.2026.100700`〈Primary school teachers poorly detect factual errors in AI-generated educational content〉（J02）。
  - Crossref 11-28 建立，沒有 published-online，也沒存摘要；ScienceDirect 403。
  - 依篇名可能屬 A（T-BAS）。明天回查 Crossref；若仍無日期，列瀏覽器清單。
- **回查：**
  - JLS 2750127、ILE 2755543：仍無 Crossref 摘要。
  - Education Sciences 2028：MDPI 403，職前與在職比例仍不明。
- **清單外觀察：**
  - IJLTER 三篇（觀察池，po 11-30）
  - Educational Journal of Technology and Innovation（盧安達中學生）
  - Asia-Pacific Education Researcher 01171（Crossref 無摘要）
  - IJRISS、IJAI 等
- **不收：**
  - 高教：EAIT 14200、14184，Scientific Reports 81859。
  - 非 AI：ejed 70961、TATE 105935、Discover Education 02178。
  - 回顧與後設分析：caeai 100699、ETR&D 10747、TKL 10047。
  - 依不收出處排除：Lecture Notes in Networks and Systems 兩筆。

### 政策查詢

| 來源 | 狀態 | 結果 |
|---|---|---|
| GOV.UK DfE | 200 | 〈Curriculum overhaul to put reading at its heart〉（11-28），全文無 AI，C；新聞稿稱新國定課程週一（11-30）公布，明日優先查 |
| GOV.UK Ofqual、Ofsted、全站 AI × education、DfE 諮詢網站 | 200 | 無新項目或非教育 |
| Federal Register | 200 | ED 最新 11-27；11-30 期與 public inspection 無 ED |
| MEXT | 200 | 週末無新項目；指引頁仍為 Ver.2.0；mext_00755 文字版未上傳 |
| 中國教育部 | 200 | 無新項目 |
| 香港政府新聞公報 | 200 | 11-28 英、中各 10 則，無 AI 教育；11-29 尚無稿件 |
| 韓國教育部 | 200（列表第 2 次） | 107883～107886（11-27 發給媒體，11-29 09:00 網路解禁）：**107886 收錄**；107884 邊界，見下；107883、107885 依標題判 C；107904 補讀原頁與 hwpx，無 AI，C |
| KICE | 200 | 無新項目；研究板仍為 3948 |
| KERIS | 200 | 無新項目 |
| UNESCO | 200 | 2 則，無 AI |
| Eurydice | 200 | 無新項目 |

**收錄：**
- **D20261129-03** 韓國教育部 boardSeq 107886〈데이터로 읽는 우리 교육 제19호 발간〉
  - 別冊為〈데이터로 보는 디지털새싹 5년(2022~2026)〉，韓國教育部與韓國教育開發院共同發行。
  - 首發日：單篇頁 2026-11-29；hwpx「보도시점 (인터넷)2026. 11. 29.(일)09:00」；PDF 封面「발행일 2026. 11. 29.」。
  - 摘錄：別冊第 1 頁摘要框第 1 點、第 4 頁教育領域段第 2 句。
  - 寫入內容：計畫性質、累計 113 萬 386 人次、AI 素養課程參與比例 30.3%→46.1%。
  - 課前課後比較等成效數字為機關刊物自述，不寫入。
  - 判定：A（S-BAS）。

**待管理者決定：**
- 韓國教育部 107884〈APEC 11개국 고위정책가들, 함께 교육의 미래를 논의한다〉（11-29）。
  - 內容：APEC 10 國教育部局處長級官員的 11-30 至 12-02 國際研修公告。主題「인공지능 시대의 교육체제 선도」，涵蓋大學到終身教育，含 AI 教育先導學校參訪。
  - 先例：10-20 APEC 學校領導者 AI 研習曾以 training_event 收錄。
  - 建議：本則是 AI 時代教育體制的國際交流，不是 AI 素養本身，**建議不發**。

- **E5a：** 11-22～11-29 未見漏收。

## 臺灣

| 來源 | 狀態 | 新筆數（11-28 08:23 後） | AI 命中 |
|---|---|---|---|
| 教育部即時新聞 RSS、資科司、師培藝教司、學特司 RSS | 200 | 0 | — |
| 國教署即時新聞 | 200 | 0 | — |
| 行政院公報開放資料 | 200 | 無新期（最新仍為 115-11-27 期） | — |
| 行政院本院新聞 RSS、國科會 RSS、數位部 | 200 | 0 | — |

- **E5a：** 11-22～11-29 未漏收。

## 需要管理者處理

- **GitHub 寫入權限：** 本 session git 推送回 403，請重新連結 GitHub。11-24～11-29 六期在本機依序待推。
- **單篇例外與邊界待定：**
  - 韓國教育部 107884 APEC 研修（建議不發）
  - Frontiers in Psychology 1998250（清單外，A）
  - Frontiers in Education 2020573 REVEAL（建議不發）
  - AI, Brain and Child 49
  - JEA 0137
  - Frontiers 1993600

## 請管理者用瀏覽器處理（2026-11-29）

| 序 | 項目 | 要什麼 | 期限 |
|---|---|---|---|
| 1 | https://doi.org/10.1111/bjet.70103 （J04；D20261128-03 書目型；11-28 列） | Wiley 文章頁摘要截圖或全文 PDF（可升作者摘要型） | 12-03 |
| 2 | https://doi.org/10.1111/ejed.70956 （J49；D20261124-01 書目型；11-24 列） | Wiley 文章頁摘要截圖或全文 PDF | 11-30 |
| 3 | https://doi.org/10.1177/07356331261504306 （J36；D20261124-02 書目型；11-24 列） | Sage 文章頁摘要截圖或全文 PDF | 11-30 |
| 4 | https://doi.org/10.1080/10508406.2026.2750127 （J16；11-24 列） | T&F 文章頁 Published online 日期與摘要截圖 | 11-30 |
| 5 | https://doi.org/10.1080/10494820.2026.2755543 （J40；11-25 列） | T&F 文章頁日期與摘要截圖（確認幼兒年齡） | 12-01 |
| 6 | https://doi.org/10.3390/educsci16122028 （J47；11-27 列） | MDPI 文章頁方法節截圖（職前與在職教師比例） | 12-03 |
| 7 | 11-26 週四政策列表掃描與臺灣期刊清單（見 2026-11-26-daily-check） | 各站 11-19 後新項目、臺灣期刊相關篇目 | 政策 12-03；期刊 12-02 |
