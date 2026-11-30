# 每日短訊查核紀錄：2026-11-30（0 則）

> 每日短訊例行作業，由排程觸發，在每日短訊專用 session 執行。今天週一。
> - **檢索：** 三個子代理分頭執行（國際研究、國際政策、臺灣中央來源），判讀由本 session 複核。只查一次。
> - **查詢時間：** 2026-11-30T00:23Z–00:26Z（UTC）。
> - **請求紀錄：**
>   - 都沒帶 email 或 mailto，沒換 User-Agent，沒用無頭瀏覽器。
>   - ScienceDirect、T&F、MDPI 出版社頁回 403，未繞過。
>   - 韓國教育部列表第 1 次 connection reset，第 2 次成功。
> - **結果：0 則。** 國際與臺灣都沒有合格項目，不建頁、不登記，只提交本查核紀錄。
> - **GitHub 寫入：** 2026-11-24 起 git 推送回 403。本分支接在本機未推送的 11-24～11-29 之後。

## 國際

### 研究查詢

| 來源 | 查詢 | 狀態 | 結果 |
|---|---|---|---|
| Crossref | from／until-created 11-29～11-30，六組關鍵詞，rows=60 | 200 | 224／687／297／312／686／268 |
| Crossref（proceedings-article） | 同日期 | 200 | 2／2／1／31／32／4，無合格項目 |
| Crossref（監測期刊 ISSN，J01–J53，6 批） | 帶與不帶 AI 詞 | 200 | J01–J45 全為 0，J46–J53 不帶 191 筆、帶 AI 詞 15 筆（皆 Scientific Reports 醫學、工程）；以 EAIT 單一 ISSN 抽查，確認篩選式正常 |
| 教學代理人 | Crossref、OpenAlex（11-22 起）、arXiv | 200 | 無新合格項目 |
| arXiv | API；cs.CY、cs.HC /new | 200 | 週一累積批次在查詢時尚未公告；API 命中皆已見 |
| alphaXiv | discover_papers，11-22 後 | 成功 | 10 筆皆已見或不符 |

- **候選：** 無。
- **回查：**
  - Computers and Education: AI `10.1016/j.caeai.2026.100700`（J02）：仍無 published-online 與摘要，ScienceDirect 403，繼續暫緩。
  - JLS 2750127、ILE 2755543：仍無 Crossref 摘要，T&F 403。
  - Education Sciences 2028：職前與在職比例仍不明，MDPI 403。
- **清單外觀察：**
  - 日本理科教育學會 Journal of Research in Science Education `10.11639/sjst.26023`：國中理科探究中與生成式 AI 對話形成課題的過程，只有 published-print 11-30，無摘要。
  - School Science and Mathematics `10.1111/ssm.70088`：以 TEDS-M 信念量表詢問 5 個聊天機器人，無師生樣本，偏 C。
  - JELTAL（阿曼七年級 Nearpod AI 字彙教學）：期刊品質不明。
  - Foreign Language Annals 70096：專家訪談，不收。
- **不收：** Scientific Reports AI 命中皆醫學與工程，C；其餘依職前、高教、回顧、概念、清單外排除。

### 政策查詢

| 來源 | 狀態 | 結果 |
|---|---|---|
| GOV.UK DfE | 200 | 2 則新聞稿，見下；新國定課程頁、國定課程諮詢與課程評量檢討回應在查詢時尚未上線（新聞稿稱「Later today」開放諮詢） |
| GOV.UK Ofqual、Ofsted、全站 AI × education、DfE 諮詢網站 | 200 | 無新項目或非教育 |
| Federal Register | 200 | 11-30 期無 ED；12-01 期 0 筆；public inspection 無 ED 或 AI |
| MEXT | 200 | 新着 1 則（宇宙開發），無 AI；指引頁仍為 Ver.2.0；mext_00755 文字版未上傳 |
| 中國教育部 | 200 | 無新項目 |
| 香港政府新聞公報 | 200 | 11-29 英、中各 15 則，無教育項目；11-30 各 1 則 |
| 韓國教育部 | 200（第 2 次） | 無新項目 |
| KICE | 200 | 無新項目；研究板仍為 3948 |
| KERIS | 200 | 無新項目 |
| UNESCO | 200 | 1 則，無 AI |
| Eurydice | 200 | 無新項目 |

**英國 DfE 新國定課程：**
- **〈Major National Curriculum overhaul to "equip young people for their fast-changing future, not some bygone past"…〉**
  - 首發：`first_published_at` 2026-11-29T08:52:41Z，晚於前一日查詢。
  - 性質：預告稿，主軸是口語表達（oracy）、公民、閱讀與 KS3；全文約 20 段，AI 只占 2 段。
    - 第一段：辨識錯誤資訊、理解偏誤、認識演算法與 AI 生成內容如何形塑資訊，KS1 至 KS4 循序。
    - 第二段：新版 Computing GCSE 納入 data 與 AI 實作。
  - 判定：依「AI 只是大文件一小部分」暫判 C，今天不發。
  - **建議：** 等國定課程諮詢與草案課綱（Computing、Citizenship、English 的學習計畫）全文上線後，依全文重判 A／C，首發日以內容最早公開的頁面為準。這列為待管理者決定的邊界項目。
- **〈New curriculum makes school unmissable and builds vital skills〉**
  - 首發：11-30T00:10Z。
  - 內容：AI 只是職業 GCSE 示例領域之一。
  - 判定：C，可列月報背景。

- **E5a：** 11-23～11-30 未見漏收。
  - Ofqual V Levels 諮詢三份（11-26）與 DfE〈Emergency preparedness, response and recovery〉（11-26）在前幾日紀錄中未個別列出。兩者屬職業資格或緊急應變，AI 至多是一小部分，判 C，補記於此。

## 臺灣

| 來源 | 狀態 | 新筆數（11-29 08:23 後） | AI 命中 |
|---|---|---|---|
| 教育部即時新聞 RSS | 200 | 2 | 諾貝爾獎得主坂口志文訪臺（大學與研究機構，無 AI）、金融教育扎根校園（國教署，無 AI，C） |
| 國教署即時新聞 | 200 | 1（重複） | — |
| 資科司、師培藝教司、學特司 RSS | 200 | 0 | — |
| 行政院公報開放資料 | 200 | 無新期（最新仍為 115-11-27 期） | — |
| 行政院本院新聞 RSS、國科會 RSS、數位部 | 200 | 0 | — |

- **E5a：** 11-23～11-30 未漏收。

## 需要管理者處理

- **GitHub 寫入權限：** 本 session git 推送回 403，請重新連結 GitHub。11-24～11-30 七期在本機依序待推。
- **單篇例外與邊界待定：**
  - 英國 DfE 新國定課程預告稿（暫判 C，待全文上線重判）
  - 韓國教育部 107884 APEC 研修（建議不發）
  - Frontiers in Psychology 1998250（清單外，A）
  - Frontiers in Education 2020573 REVEAL（建議不發）
  - AI, Brain and Child 49
  - JEA 0137
  - Frontiers 1993600

## 請管理者用瀏覽器處理（2026-11-30）

| 序 | 項目 | 要什麼 | 期限 |
|---|---|---|---|
| 1 | https://doi.org/10.1111/bjet.70103 （J04；D20261128-03 書目型；11-28 列） | Wiley 文章頁摘要截圖或全文 PDF（可升作者摘要型） | 12-03 |
| 2 | https://doi.org/10.1111/ejed.70956 （J49；D20261124-01 書目型；11-24 列） | Wiley 文章頁摘要截圖或全文 PDF | 今天 11-30 |
| 3 | https://doi.org/10.1177/07356331261504306 （J36；D20261124-02 書目型；11-24 列） | Sage 文章頁摘要截圖或全文 PDF | 今天 11-30 |
| 4 | https://doi.org/10.1080/10508406.2026.2750127 （J16；11-24 列） | T&F 文章頁 Published online 日期與摘要截圖 | 今天 11-30 |
| 5 | https://doi.org/10.1080/10494820.2026.2755543 （J40；11-25 列） | T&F 文章頁日期與摘要截圖（確認幼兒年齡） | 12-01 |
| 6 | https://doi.org/10.3390/educsci16122028 （J47；11-27 列） | MDPI 文章頁方法節截圖（職前與在職教師比例） | 12-03 |
| 7 | https://doi.org/10.1016/j.caeai.2026.100700 （J02；小學教師辨識 AI 生成內容事實錯誤；本期新列） | ScienceDirect 文章頁 Available online 日期與摘要截圖 | 依頁面日期起算 7 天 |
| 8 | 11-26 週四政策列表掃描與臺灣期刊清單（見 2026-11-26-daily-check） | 各站 11-19 後新項目、臺灣期刊相關篇目 | 政策 12-03；期刊 12-02 |

## 管理者決定（2026-11-30 回覆「確認，照建議」）

只適用於本 session 明確提出建議的項目：
- **韓國教育部 107884 APEC 研修：** 不發。
- **Frontiers in Education 2020573 REVEAL：** 不發，轉月報背景。
- **英國 DfE 新國定課程預告稿：** 維持暫判 C，待國定課程諮詢與草案課綱全文上線後重判。全文已於 11-30 15:58Z 上線（諮詢〈Education for all: a national curriculum with ambition for every child〉），12-01 期依全文重判。

以下沒有明確建議，仍待管理者決定：Frontiers in Psychology 1998250（清單外）、AI, Brain and Child 49、JEA 0137、Frontiers 1993600。
