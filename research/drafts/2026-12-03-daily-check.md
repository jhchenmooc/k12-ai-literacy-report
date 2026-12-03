# 每日短訊查核紀錄：2026-12-03（4 則）

> 每日短訊例行作業，由排程觸發，在每日短訊專用 session 執行。今天週四。
> - **合併順序：** 週四瀏覽器清單已先以 #512 合併，趕上臺灣時間 10:30 的轉交；本 PR 補上查詢紀錄與短訊。
> - **檢索：** 四個子代理分頭執行（國際研究、國際政策、臺灣中央來源、週四試行來源），判讀由本 session 複核。只查一次。
> - **查詢時間：** 2026-12-03T00:23Z–00:31Z（UTC）。
> - **請求紀錄：**
>   - 都沒帶 email 或 mailto，沒換 User-Agent。
>   - 無頭瀏覽器只用在回 200、列表由網頁程式載入的試行來源（挪威 Udir、丹麥 UVM、義大利 MIM、CRPE、UNESCO AI 專頁），未登入。
>   - T&F、ScienceDirect 出版社頁與 UNESDOC 回 403，未繞過。arXiv API 今天回 200。
> - **結果：國際 4 則，臺灣 0 則。** 知識庫 KB-2026-0654～0657（候選 W2026-11-27-A24～A27）。
>   - D20261203-01 Computers and Education: Artificial Intelligence 100700（A）
>   - D20261203-02 Computers and Education Open 100437（A）
>   - D20261203-03 Frontiers in Education 1965704（A）
>   - D20261203-04 Humanities and Social Sciences Communications 09793（B）
> - **第二輪：** 隔離子代理逐句對照原文，同一模型，非獨立審閱。
>   - CAEAI：摘要句序編號改為第 3、6 句；書目補列 The University of Hong Kong；知識庫加教師專業發展標記。已修正。
>   - CAEO：書目與快照的專刊名稱改為全名，已修正；其餘通過。
>   - Frontiers 1965704：通過；兩處措辭改得更貼近原文（「隨屆次增加」「將生成式 AI 用於教育目的」）。
>   - HSSC 09793：學段代碼改為高級中等（原文 upper secondary）；區辨效度限制寫明為「採用與主動投入兩構念」。
>   - HSSC 摘要原寫「不允許因果解讀」，觸發發布閘門的用語規則，改寫為「橫斷設計只能呈現關聯」，意思不變。

## 國際

### 研究查詢

| 來源 | 查詢 | 狀態 | 結果 |
|---|---|---|---|
| Crossref | from／until-created 12-02～12-03，六組關鍵詞 | 200 | 737／4087／1216／1126／2031／1550 |
| Crossref（proceedings-article） | 同日期 | 200 | 170／197／82／95／249／186，無合格項目 |
| Crossref（監測期刊 ISSN，J01–J53，6 批） | 帶與不帶 AI 詞 | 200 | 不帶 264 筆，帶 AI 詞 38 筆 |
| 教學代理人 | Crossref（11-25 起，取 100）、OpenAlex | 200 | 無新合格項目 |
| arXiv API | 四組，11-25～12-03 | **200** | 0／3／0／0，3 筆都已見過；各組最新日期偏舊，可能有索引延遲 |
| arXiv /new | cs.CY、cs.HC（12-02 批次） | 200 | AI × 教育只有 2612.00952（大學數學），不收 |
| alphaXiv | discover_papers，11-25 後 | 成功 | 11 筆，已見或不符 |

**收錄：**
- **D20261203-01** CAEAI `10.1016/j.caeai.2026.100700`（J02）
  - 首發：管理者提供的 ScienceDirect 文章頁截圖，Available online 2026-11-28。
  - 摘錄：出版者 Journal Pre-proof 摘要第 3、6 句（全文存私人 repo）。
  - 判定：A（T-BAS），對象為在職教師。
- **D20261203-02** CAEO `10.1016/j.caeo.2026.100437`（J41）
  - 首發：管理者提供的文章頁截圖，Available online 2026-12-01。
  - 研究內容：伊朗與迦納中小學教師的 AI-TPACK 準備度。
  - 判定：A（T-TEA、T-ETH）。
- **D20261203-03** Frontiers in Education `10.3389/feduc.2026.1965704`（J29）
  - 首發：Published 02 December 2026；citation_online_date 10-20 為接受日，不採用。
  - 研究內容：挪威高中生四屆（2023～2026，共 2,720 人）重複橫斷問卷，生成式 AI 與寫作的使用和信念。
  - 判定：A（S-LRN）。
- **D20261203-04** Humanities and Social Sciences Communications `10.1057/s41599-026-09793-2`（J33）
  - 首發：Published: 02 December 2026。
  - 研究內容：1,866 名九至十三年級學生學數學時採用 AI 聊天機器人的原因與類型，結構方程模式。
  - 係數值不寫入；保留作者自述的區辨效度與橫斷設計限制。
  - 判定：B（S-LRN），邊界 A。

**待補（無摘要或 403，列入瀏覽器清單）：**
- ILE `10.1080/10494820.2026.2764526`（J40）：中學生知覺支持與 AI 素養自評，Crossref published-online 12-02。
- JRTE `10.1080/15391523.2026.2761387`（J08）：〈Misconceptions of generative AI: Busting the myths in middle school〉，published-online 12-01。
- CHBR `10.1016/j.chbr.2026.101498`、`101496`（J11）：十二國 AI 學習準備度、AI 家教擬人化與信任；對象不明，無上線日。

**清單外觀察：** Middle Grades Review mgr.384、TEM Journal tem154-82、韓語教育期刊 iakle.2026.37.4.613、Research on Education and Psychology 1990061 等，只看了篇名或 Crossref 摘要。

**不收：** JCAL 三篇回顧與後設分析、多篇高教與不涉 AI 者（見子代理紀錄）。

### 政策查詢

| 來源 | 狀態 | 結果 |
|---|---|---|
| GOV.UK DfE、Ofqual、Ofsted | 200 | 7＋1＋1 件新項目；托育 CCTV 新聞稿含 AI 一條（見下），其餘無 AI |
| GOV.UK 全站 AI × education | 200 | 約 30 件，皆 C |
| DfE 諮詢網站 | 200 | 無變化 |
| Federal Register | 200 | 12-02 期 68 筆無教育或 AI；12-03 期查詢時 0 筆；public inspection 的 ED 件為高教資訊蒐集，C |
| MEXT | 200 | 8 件無 AI；指引頁與昨天相同 |
| 中國教育部（要聞、工作動態、發布會、文件） | 200 | 〈關於深入推進基礎教育高質量發展的意見〉，AI 只有一句，C |
| 香港政府新聞公報 | 200 | 12-02 LCQ6（規管學童使用社交媒體及人工智能），重述既有措施，依 11-19 LCQ12 先例判 C；12-03 尚無 |
| 韓國教育部 | 200 | 4 件：預算、區域大學 AI 只涉大學；107951 論壇預告，C |
| KICE 보도자료 | 200 | **〈KICE 현장의 재구성〉第 3 號，待管理者決定（見下）** |
| KICE 研究板、KERIS、UNESCO、Eurydice | 200 | 無 AI 新項目；KICE 研究板仍為 3948 |

- **KICE〈KICE 현장의 재구성〉第 3 號**（12-03 08:00 KST 發布，보도참고자료）
  - 內容：教師姜惠珠執筆，比較 OECD、UNESCO、CSTA & AI4K12、中國的 AI 素養框架，附國小 AI 原理課與家庭活動示例；引 KICE 對 AI 素養的定義。
  - 內容屬 A（S-BAS、S-ETH），但 PDF 第 7 頁聲明為執筆者個人意見，可能與 KICE 官方立場不一致。
  - **建議不發每日短訊，轉月報背景**：屬官方機構發行的教師評論，不是 KICE 政策文件。本系列前兩號無 AI，沒有先例。
- **DfE〈New CCTV pilot and guidance to keep children safe in nurseries〉**（12-02 22:30Z）
  - 五點中第 5 點：「Identifiable photos of children should never be uploaded to AI tools, and clear AI policies should be in place」。
  - 主軸是托育場所影像安全，AI 只是一小部分，對象 0–5 歲，判 C。新聞稿所說的新指引查詢時還搜尋不到，明日補查；若指引有 AI 專節再重判。
- **E5a：** 11-26～12-03 未見漏收。D20261201-06《中小學生人工智能素養框架》在文件檢索列表的網址日期為 11-26，與 12-01 紀錄的 11-27 不同；兩者都在 7 天內，結論不受影響。

### 週四試行來源

12 個每週來源都讀到，沒有讀取失敗。每月來源下次 12-31；愛沙尼亞 RSS 下次 12-10。

| 組 | 來源 | 命中 |
|---|---|---|
| 原試行 | 德國 KMK | 0（最新 11-18） |
| F2 | Education International 新聞、西班牙教育部、西班牙 INTEF | 0 |
| 第二批國家 | 挪威 Udir、丹麥 UVM、墨西哥 SEP | 0；SEP Boletín 408 高中數位圖書館附帶 AI 搜尋功能，C |
| 第二批國家 | 義大利 MIM | 1，待管理者決定 |
| 丙 | Brookings 教育科技 | 1，建議記入反思池 |
| 丙 | CRPE | 0 |
| 丙 | 美國 AFT | 1，邊界，建議記入反思池 |
| 丙 | UNESCO AI 與教育專頁 | 1，首發日待核，建議記入反思池 |

- **義大利 MIM〈AI, Valditara lancia tavolo con le imprese per le competenze di domani〉**（11-30，Comunicato）
  - 全文只有部長一段談話：與 Assolombarda 及產業公會成立工作小組，找出讓年輕人準備未來職業的培育路徑，並提到新國家課程綱要已把 AI 用於 STEM 學習。
  - 判 A 邊界（S-BAS），對象可能含高職後教育。**建議不發**（依 D20261022-05 先例，以部長自述為主的稿件不另發），記入反思池（次要）。
- **Brookings〈Redesigning California's education systems for an AI world〉**（11-30，Winthrop、Fullan、Escobari 等 13 人）：智庫報告，B（A 邊界），機會與風險並陳；不屬每日類型，記入反思池，可列週報「國外反思選讀」。
- **AFT〈Weingarten Demands Immediate Pause on Frontier AI Development〉**（12-02）：工會聲明，主題是前沿 AI 治理，中小學內容只在背景段，C 邊界；記入反思池（次要），標「風險關切」。
- **UNESCO IITE〈Report on the use of AI and ICT to support the inclusion of children with autism, ADHD and learning disabilities〉**：頁面 datePublished 11-30，但書目寫 2025，首發日待核（UNESDOC 403）；B，記入反思池。
- **來源網址：** 丹麥 UVM /aktuelt 的新聞區塊停在 11-25，/aktuelt/nyheder 有新項目且程式可讀。建議 policy-monitoring-sources.md 改用後者，待管理者決定。

## 臺灣

| 來源 | 狀態 | 新筆數（12-02 08:23 後） | AI 命中 |
|---|---|---|---|
| 教育部即時新聞 RSS | 200 | 4 | 0（創意設計大賽、商業類技藝競賽、境外生輔導、青年生涯領航） |
| 國教署即時新聞 | 200 | 1（重複） | — |
| 資科司、師培藝教司、學特司 RSS | 200 | 0 | — |
| 行政院公報開放資料 | 200 | 115-12-02 期 16 筆 | 教育部 1 筆，全文無 AI |
| 行政院本院新聞 RSS、HTML 列表 | 200 | 3 | 「AI新十大建設」屬產業政策，C；RSS 自 12-02 恢復更新 |
| 國科會、數位部 | 200 | 0 | — |

**週四加查：** 教育部主管法規查詢（7 筆，PDF 全文無 AI）、國教院最新消息（6 筆，無 AI）、國科會人工智慧基本法專頁（無更新）、三份臺灣期刊（目錄無變化）、OpenAlex 臺灣機構（新刊無候選）。

- **線索：** Asia Pacific Journal of Education `10.1080/02188791.2026.2769043`（11-26），40 位臺灣 EFL 教師對學生使用生成式 AI 的看法；摘要未寫學段，待確認，不列今日候選。
- **E5a：** 11-26～12-03 未漏收。

## 需要管理者處理

- **管理者決定紀錄：** 2026-12-02 在本 session 再確認 REVEAL（Frontiers in Education 10.3389/feduc.2026.2020573）不收，轉月報背景。

### 週四政策列表掃描（瀏覽器清單；11-26 以後的新項目，期限 12-10）

請逐站看 11-26 之後的新聞或新聞稿，列出與中小學 AI（AI 素養、生成式 AI 指引、AI 課程、教師 AI 研習）相關者：標題、日期、網址。

| 站 | 網址 |
|---|---|
| OECD 教育 | https://www.oecd.org/en/topics/education.html （程式讀取 403，請從首頁導覽確認現行新聞網址） |
| 美國教育部新聞稿 | https://www.ed.gov/about/news/press-releases （程式讀取 403） |
| 歐盟 European Education Area | https://education.ec.europa.eu/whats-new |
| 紐西蘭教育部 | https://www.education.govt.nz/news |
| 新加坡教育部 | https://www.moe.gov.sg/news |
| 法國國民教育部 | https://www.education.gouv.fr/actualites （程式讀取 403） |
| 阿聯教育部 | https://www.moe.gov.ae/En/MediaCenter/News/Pages/default.aspx |
| 澳洲教育部新聞室 | https://www.education.gov.au/newsroom |
| 澳洲教育部長新聞 | https://ministers.education.gov.au/news （程式連線無回應） |
| 澳洲 eSafety | https://www.esafety.gov.au/newsroom/media-releases |
| 美國 FTC（只看標題含 AI／children／teens／students／schools） | https://www.ftc.gov/news-events/news/press-releases |
| 印度 PIB（教育部） | https://www.pib.gov.in/Allrel.aspx |

另需瀏覽器補讀（程式讀取失敗或 403 的試行來源；本日試行來源讀取結果於同日 PR 補上，若有增減以該版為準）：
- EI Worlds of Education https://www.ei-ie.org/en/worlds-of-education
- UNICEF Innocenti 報告列表 https://www.unicef.org/innocenti/reports/view-all
- 荷蘭 Kennisnet https://www.kennisnet.nl/nieuws/

### 本日查詢後新增（2026-12-03）

- **待管理者決定：**
  - KICE〈KICE 현장의 재구성〉第 3 號（教師評論，建議不發，轉月報背景）。
  - 義大利 MIM 部長談話（建議不發，記入反思池）。
  - 丹麥 UVM 來源網址改為 /aktuelt/nyheder（建議改，須轉告編輯 session）。
- **反思池候選：** Brookings 加州報告、AFT 聲明、UNESCO IITE 融合教育報告（首發日待核）。反思池由編輯 session 維護，本 PR 不改 reflection-pool.md。

## 請管理者用瀏覽器處理（2026-12-03）

| 序 | 項目 | 要什麼 | 期限 |
|---|---|---|---|
| 1 | 上表週四政策列表掃描（12 站）與 3 個補讀站 | 各站 11-26 以後與中小學 AI 相關的新項目（標題、日期、網址） | 12-10 |
| 2 | ~~ILE 2764526~~ | 已處理：管理者提供 PDF，補登 D20261203-05 | — |
| 3 | ~~JRTE 2761387~~ | 已處理：管理者提供 PDF，補登 D20261203-06 | — |
| 4 | ~~CHBR 101498、101496~~ | 已處理：12 國成人樣本、大學部學生，非 K-12，不收 | — |
| 5 | https://unesdoc.unesco.org/ark:/48223/pf0000400135_eng （UNESCO IITE 融合教育報告） | UNESDOC 頁的出版日期 | 12-07 |

前幾日的瀏覽器清單項目都已處理：BJET 70103、ILE 2765313 已發；Education Sciences 2028 不發；CAEAI 100700、CAEO 100437 已取得頁面日期，本日發布（D20261203-01、02）。

## 補登 r1（2026-12-03，管理者在本 session 確認「ILE 2764526 收」）

- **管理者決定（2026-12-03 回覆「確認，照建議」）：**
  - KICE〈KICE 현장의 재구성〉第 3 號不發，轉月報背景。
  - 義大利 MIM 部長談話不發，記入反思池（次要）。
  - 丹麥 UVM 改讀 https://www.uvm.dk/aktuelt/nyheder ；policy-monitoring-sources.md 由管理者轉告編輯 session 修改。
- **來源：** 管理者 2026-12-03 提供瀏覽器清單的全文，由文獻 session 存入私人 repo 並轉知判讀；本 session 另存一份於 from-editor-session/daily-pdfs/（FULLTEXT-INDEX 已登記）。
- **D20261203-05** Interactive Learning Environments `10.1080/10494820.2026.2764526`（J40）
  - 首發：出版者 PDF 封面頁 Published online: 02 Dec 2026（Received 09-08、Accepted 11-10）。T&F 文章頁對本 session 回 403，未繞過。
  - 研究內容：中國六個省級地區 10 所開設 AI 課程學校、1,629 名七至十一年級學生的橫斷線上問卷，以自我決定論與結構方程模式分析四種知覺支持與自評 AI 素養的關聯。
  - 摘錄：摘要第 2～4 句；需求三面向的係數比較不寫入；關聯不寫成因果。
  - 判定：A（S-BAS），k12，CN。
  - 知識庫 KB-2026-0658（候選 W2026-11-27-A28）。本期加 revised_on，corrections 加一筆。
- **不收：** CHBR `10.1016/j.chbr.2026.101498`（12 國成人樣本 N=13,796）、`101496`（50 名大學部學生），非 K-12。
- **第二輪：** 隔離子代理逐句對照 PDF，通過。同一模型，非獨立審閱。

## 補登 r2（2026-12-03，管理者在本 session 確認「JRTE 2761387 收」）

- **D20261203-06** Journal of Research on Technology in Education `10.1080/15391523.2026.2761387`（J08）
  - 首發：出版者 PDF（開放取用）封面頁 Published online: 01 Dec 2026。T&F 文章頁對本 session 回 403，未繞過。全文由管理者提供，文獻 session 存於私人 repo；本 session 另存一份於 from-editor-session/daily-pdfs/。
  - 研究內容：澳洲一所獨立學校七、八年級（11～13 歲）學生兩個焦點團體共 10 人，以反思式主題編碼與批判論述分析，歸納生成式 AI 迷思概念四類主題。
  - 摘錄：摘要第 2～4 句；作者對教育者的建議不寫入。
  - 判定：A（S-BAS），k12，AU；質性小樣本。
  - 知識庫 KB-2026-0659（候選 W2026-11-27-A29）。corrections 加一筆。
- **第二輪：** 隔離子代理逐句對照 PDF，通過；中文譯名改為「在初中階段破除迷思」以貼近原題。同一模型，非獨立審閱。
- **瀏覽器清單：** 週四政策列表誤列美國 FTC（管理者 11-12 已停查），請略過該列；之後清單不再列。
