# 每日短訊查核紀錄：2026-12-18（6 則）

> 每日短訊例行作業，由排程觸發，在每日短訊專用 session 執行。今天週五，新的一週開始，候選池為 `2026-12-18_2026-12-24.json`（今日以 `scaffold-weekly.js` 建立）。
> - **12-17 未執行：** 12-17 的排程作業因執行環境重建而沒有執行，週四必查來源也沒有讀。依 `research/schedule-recovery.md`「每日短訊可以晚發」，今天一併補做：各來源從 12-16 作業的起點往後讀，週四必查來源以 12-10 讀取為基準補讀。12-17 不另出刊。
> - **檢索：** 四個子代理分頭執行（國際研究、國際政策、臺灣中央來源、週四必查補讀），判讀由本 session 複核。每個來源原則上只查一次，例外見下。
> - **查詢時間：** 2026-12-18T00:23Z–00:50Z（UTC）。
> - **請求紀錄：**
>   - 都沒帶 email 或 mailto，沒換 User-Agent。
>   - T&F、MDPI、Wiley、SAGE 回 403，LearnTechLib 回 202 空白頁，都未繞過。
>   - 無頭瀏覽器只用在週四來源中回 200 但以 JS 載入內容的 Udir、UVM、MIM、CRPE、UNESCO 五站；只點 cookie 同意與 UNESCO「Load more」。
>   - 韓國教育部單篇頁多次 curl 連線錯誤（rc=35）後取得；108102、108115 兩則仍未讀到內文。
>   - 例外：UNESCO newsroom curl 空回應（rc=52），改用擷取工具讀一次，內容只當線索；中國教育部工作動態 http 逾時，改用 https 讀一次。
> - **結果：國際 6 則，臺灣 0 則。** 知識庫 KB-2026-0687～0692（候選 W2026-12-18-A01～A06）。
>   - D20261218-01 International Journal of STEM Education〈Students’ AI literacy and student–GenAI interaction patterns during GenAI-integrated scientific practices〉（A，作者摘要型）
>   - D20261218-02 Behavioral Sciences〈Is AI Literacy Associated with How Teachers Weigh Generative AI? …〉（A，書目型；臺灣高中英語教師樣本）
>   - D20261218-03 德國各邦教育部長會議〈Zehn Jahre „Bildung in der digitalen Welt“ …〉（A）
>   - D20261218-04 丹麥教育部〈Ny AI-strakspakke ændrer prøverne og undervisningen i gymnasiet〉（A）
>   - D20261218-05 UNESCO〈From technology users to digital leaders: Uzbekistan’s teachers embrace AI for better learning〉（A，對象為其他教育關係人）
>   - D20261218-06 韓國教育部〈‘교육분야 인공지능 윤리원칙’ 개정안 시안 발표〉（A）
> - **第二輪：** 兩個隔離子代理逐句對照原文，同一模型，非獨立審閱。
>   - 01、02 通過。
>   - 03 需小修：範圍說明刪去原文未明寫的「非統一規定」。另依發布閘門，摘要機構名改用「德國各邦教育首長會議」（比照既有 KMK 各則），文件類型改記 official_commentary。
>   - 04 需小修：摘要「作業本文」改「作業本身的文字」；書目行與摘要歸屬改正口試段位置與句數。
>   - 05 需小修：摘要刪去不在摘錄內的計畫名稱 ISHONCH（移至範圍說明）；改正段落位置。
>   - 06 需小修：書目行段落寫法與韓文空格；「영유아」改譯「嬰幼兒」；範圍說明照原文語序。另依發布閘門（摘錄每段至少 16 字），刪去三項核心價值名稱的摘錄，摘要也不再列出三項名稱；文件類型改記草案（draft）。
> - **GitHub：** 本 session 的 git 推送仍回 403；依管理者 12-05 指示，經管理者帳號的 Composio GitHub 連線提交、開 PR 與合併。

## 國際

### 研究查詢

| 組 | 查詢 | HTTP | 筆數 |
|---|---|---|---|
| Crossref journal-article | created 12-16～12-18，六組關鍵詞，每組讀前 60 筆 | 200 | 12253／2330／1612／1650／2275／6529 |
| Crossref proceedings-article | 同上 | 200（兩組先 429，重試後 200） | 1111／683／680／723／786／1400 |
| Crossref 監測 ISSN J01–J53（6 批） | 不帶／帶 AI 詞 | 200（部分先 429，重試後 200） | 5／12／3／85／5／303；1／0／1／19／3／16 |
| 教學代理人 Crossref／OpenAlex／arXiv | 12-10 起 | 200 | 無合格項目 |
| arXiv API 四組、cs.CY／cs.HC 列表 | 12-16、12-17 批次（114 個 ID） | 200 | 12-18 批次查詢時未公布，明日補篩 |

- Crossref 去重後 843 筆，其中 3 筆已處理；含 AI 詞的 422 筆逐筆看題名，約 40 筆讀摘要。
- **J31 `10.1186/s40594-026-00661-8`**：Springer 頁 200，Published 16 December 2026。全文寫明新加坡 8、9 年級、單組前後測無對照組。發作者摘要型，只寫研究缺口、課程設計與樣本，前後測結果不寫入。
- **J52 `10.3390/bs16122419`**：MDPI 403，首發依 Crossref published-online 2026-12-17。發書目型，列入瀏覽器清單待補摘要。
- **回查：** compedu 105820、tate 105955 在 Crossref 與 OpenAlex 仍無摘要與線上日期；J40 EduAIF 在 OpenAlex 有摘要倒排索引（不算原文），T&F 仍 403。

### 政策查詢

| 來源 | HTTP | 命中 |
|---|---|---|
| GOV.UK DfE／Ofqual／Ofsted、全站 AI 搜尋 | 200 | PISA 2025 英格蘭國家報告第 2 冊（列管理者決定）；Hope for Britain（邊界，列管理者決定）；其餘 C |
| DfE 諮詢網站 | 200 | 無變動 |
| Federal Register | 200 | ED 共 6 筆，都是資訊蒐集案或特許學校優先事項撤銷，C；12-18 期查詢時 0 筆 |
| MEXT RSS、報道発表、mext_02412 | 200 | 無 AI；12-15 大臣記者會全文無 AI |
| 中教審 002／004／101／129、總會 | 200 | 無新答申；總會第 146 回 12-24 開會，議題含次期學習指導要領答申案（開會通知，非政策） |
| 中國教育部、中國政府網 | 200 | 列表已恢復更新，C |
| 香港新聞公報 12-16～12-18 | 200 | C |
| 韓國教育部 보도자료 | 200 | **108103 收（D20261218-06）**；108105 C；108104 屬大學；108116 C；108102、108115 未讀到內文 |
| KICE、KERIS | 200 | 5103685 國中教師數位工具調查，無 AI，C |
| UNESCO newsroom | 見上 | 12-16～12-17 五則，C |
| Eurydice | 200 | 無新項目 |

- **108103 首發：** 附件 hwpx 網路公開時間 2026-12-16 12:00 KST（03:00Z），晚於 12-16 作業時間；12-17 作業未執行，今天收入，在 7 天內，不是漏收。
- **PISA 2025 英格蘭第 2 冊：** 12-17T09:30Z 加入既有頁面；第 3 章談學生課業 AI 使用指數。內容多為統計與相關性比較，判 A 或 B、是否收錄，列管理者決定。
- **Hope for Britain（12-17）：** 206 頁跨部會國家計畫，學校 AI 只占一段（成立螢幕、EdTech 與 AI 對學校影響的專家小組；AI 課堂助理試辦已於 2026-01-26 宣布）。依「AI 只占一部分」前例建議 C，列管理者決定。

### 週四必查來源（補 12-17，以 12-10 讀取後為新項目）

| 來源 | 讀取 | 列表最新 | 新項目 | K-12 AI 命中 |
|---|---|---|---|---|
| 德國 KMK | 200 | 12-17 | 7 | **1，收（D20261218-03）** |
| Education International 新聞 | 200 | 12-16 | 3 | 1，列反思池；WIPO 著作權稿 C |
| 西班牙教育部 | 200 | 12-17 | 4 | 0（InmersIA、STEAM 獎 C） |
| 西班牙 INTEF | 200 | 12-14 | 1（教師專業能力框架，176 頁全文無 AI） | 0 |
| 挪威 Udir | 無頭 200 | 12-17 | 8 | 0 |
| 丹麥 UVM | curl 與無頭 200 | 12-17 | 1 | **1，收（D20261218-04）** |
| 墨西哥 SEP | 200 | 12-17 | 10 | 0（Boletín 426、427、431 與 Comunicado conjunto 22 都 C） |
| 義大利 MIM | 無頭 200 | 12-17 | 6 | 0（Bari 稿 C） |
| Brookings 教育科技 | 200 | 11-30 | 0 | — |
| CRPE | 無頭 200 | 11-11 | 0 | — |
| 美國 AFT 新聞稿 | 200 | 12-16 | 7 | 2，列反思池 |
| UNESCO AI 與教育專頁 | 無頭 200 | 12-17 | 1 | **1，收（D20261218-05）** |

- 愛沙尼亞為隔週來源，下次 12-24；月查來源與英國 NEU 排在當月最後一個週四（12-31）。
- **丹麥 UVM：** /aktuelt/nyheder 是完整新聞列表，/aktuelt 只是入口頁；12-10 讀取失敗所以 12-01～12-09 的 8 則也補看，都不是 A/B。
- **INTEF：** 列表現在會印日期，與來源清單「列表無日期」的記載不同。
- **反思池：** 記入 5 則（AFT 等 8 團體致 Google 聯名信、AFT 回應 AI Bill of Rights、EI〈From research to action〉、EI 集體協商報告、KMK 年報「Prüfungskultur」段），見 `reflection-pool.md`。

## 臺灣

| 來源 | 狀態 | 新筆數（12-16 08:23 後） | AI 命中 |
|---|---|---|---|
| 教育部即時新聞 RSS | 200 | 8 | 2，都判 C（見下） |
| 國教署即時新聞 | 200 | 4（都與教育部 RSS 重複） | 0 |
| 資科司、師培藝教司、學特司 RSS | 200 | 0／2／1（都重複） | 同上 |
| 行政院公報開放資料 | 200 | 115-12-16 期 13 筆、115-12-17 期 16 筆 | 0（XML 與 PDF 全文檢索） |
| 行政院本院新聞 | 200 | 8 | 2，都判 C |
| 國科會、數位部 | 200 | 1／1 | 數位部智慧政府稿 C |

- **教育部〈從生活空間探索美感－攜手法國波爾多建築中心辦理國際工作坊〉**（12-17）：主體是美感教育，AI 只是背景語境，C。
- **教育部〈邀請菲律賓民答那峨大學伊利根理工學院校長率團訪臺…〉**（12-16）：高教科研合作，C。
- **行政院國土安全政策會報、轉型正義會報**：資安與主權 AI，無 AI 教育內容，C。
- **週四加查（補 12-17）：**
  - 教育部主管法規 4 筆，都已在公報看過，無 AI。
  - 國教院〈2025華語文語料庫與能力基準應用工作坊精選影音上架！〉（12-14）：內容可判 A，但對象為華語文教師、研究人員與學習者，工作坊在 2025 年辦理，本日只是影音上架；判不發（對象非中小學）。
  - 國科會人工智慧基本法專頁無更新；三份教育期刊無 7 天內新刊（教育研究集刊 72(3) 上架時間無法確定，日期為 9 月）。
  - OpenAlex 臺灣機構檢索：Asia Pacific Education Review `10.1007/s12564-026-10169-z` 為國際段可能漏收，見下方管理者事項。
- **公報：** 115-12-18 期查詢時尚未上架，明日補查。
- **E5a：** 12-11～12-18 每日來源未漏收。

## 需要管理者處理

- **本日新列：**
  - Asia Pacific Education Review `10.1007/s12564-026-10169-z`（Ho，陽明交大；韓國與臺灣 20 本高中英文教科書中 AI 的呈現；Springer 線上 2026-12-11）：A 邊界、k12；監測清單外（11-22 曾單篇收錄 APER）。建議收（作者摘要型）。**期限今天 12-18**，今日未回覆則不收。
  - BJET `10.1111/bjet.70105`（J04；22 名在職數學教師的 LLM 模擬專業發展前導研究，12-16）：A（T-PD），摘要未寫學段與國別；Wiley 403。若瀏覽器確認是中小學教師即可收，期限 12-23。
  - International Journal of TESOL Studies `10.58304/ijts.261222`（清單外；香港中二 38 名學生，12-16）：建議收（作者摘要型，成效不寫入），期限 12-23。
  - Power and Education `10.1177/17577438261515464`（清單外；印尼 1,042 名中學教師 AI 素養量表，12-16）：建議收（書目型，SAGE 403），期限 12-23。
  - Advances in Mobile Learning Educational Research `10.25082/amler.2026.02.009`（清單外；中國高中 50 名學生，12-16）：出版商品質不明，建議暫不收。
  - SEAQIS Journal of Science Education `10.58249/sjse.v6i02.236`（泰國 37 名初任 STEM 教師）：摘要未寫學段，建議暫不收。
  - arXiv 2612.24037（K-12 教師用 AI 工具的兒童權利與 AI 治理稽核，12-15，未經同儕審查）：A 邊界、other_stakeholders，請決定，期限 12-22。
  - 英國 DfE PISA 2025 英格蘭國家報告第 2 冊（12-17）：A 或 B、是否收錄請決定，期限 12-24。
  - 英國 Hope for Britain（12-17）：建議 C、不發；若要把「AI 對學校影響專家小組」當新政策承諾發，期限 12-24。
- **前日未決：**
  - 12-15 列，期限 12-21，都建議收：European Journal of Educational Research `10.12973/eu-jer.16.1.329`、Frontiers in Psychology `10.3389/fpsyg.2026.2012687`、Early Childhood Education Journal `10.1007/s10643-026-02392-5`。Journal of Digital Educational Technology `10.29333/jdet/20107` 建議暫不收；KICE《교육광장》第 93 號建議作週報選讀候選。
  - 12-16 列，期限 12-22：Journal of Computer and Education Research `10.18009/jcer.1913777` 建議收；教育部〈從素養扎根到與AI共學〉判不發。
- **反思池：** AFT 等 8 團體致 Google 聯名信（12-11）首發在 7 天內，屬聲明，建議作週報「國外反思選讀」候選。
- **丹麥 UVM 來源網址：** 請轉告編輯 session，改以 /aktuelt/nyheder 為讀取網址。
- **GitHub 權限：** 本 session 推送仍回 403，請管理者重新連結 GitHub（https://claude.ai/connect-github ）。

## 請管理者用瀏覽器處理（2026-12-18）

| 序 | 項目 | 要什麼 | 期限 |
|---|---|---|---|
| 1 | 週四政策列表掃描（11 站，補 12-17）：OECD 教育 https://www.oecd.org/en/topics/education.html ；美國教育部 https://www.ed.gov/about/news/press-releases ；歐盟 EEA https://education.ec.europa.eu/whats-new ；紐西蘭 https://www.education.govt.nz/news ；新加坡 https://www.moe.gov.sg/news ；法國 https://www.education.gouv.fr/actualites ；阿聯 https://moe.gov.ae/En/MediaCenter/News/Pages/default.aspx ；澳洲教育部 https://www.education.gov.au/newsroom ；澳洲教育部長 https://ministers.education.gov.au/news ；澳洲 eSafety https://www.esafety.gov.au/newsroom/media-releases ；印度 PIB https://www.pib.gov.in/Allrel.aspx | 各站 12-10 以後與中小學 AI 相關的新項目（12-17 作業未執行，原訂 12-17 的清單延到今天列出） | 12-24 |
| 2 | https://doi.org/10.1080/10494820.2026.2774926 （J40 EduAIF；12-13 列，已判 A、k12） | T&F 文章頁摘要截圖或全文 PDF，可直接補發為作者摘要型 | 12-19 |
| 3 | https://doi.org/10.1016/j.tate.2026.105955 （J20；12-15 列） | ScienceDirect 的 Available online 日期與摘要截圖，或全文 PDF | 12-21 |
| 4 | https://doi.org/10.3390/bs16122419 （J52；D20261218-02 書目型；本期新列） | MDPI 文章頁摘要與 Published 日期截圖，或全文 PDF（開放取用），可升為作者摘要型 | 12-24 |
| 5 | https://doi.org/10.1111/bjet.70105 （J04；本期新列） | Wiley 文章頁摘要截圖或全文 PDF，用來判學段與國別 | 12-23 |

- 已過期移除：compedu `105820`（期限 12-17）、educsci `16122128`（D20261211-01 書目型，期限 12-17），轉週報或月報背景。
- 12-10 列的「丹麥 UVM 瀏覽器補讀」已不需要：本次程式讀到了。
