# 每日短訊查核紀錄：2026-12-04（1 則）

> 每日短訊例行作業，由排程觸發，在每日短訊專用 session 執行。今天週五，候選池換新一週（2026-12-04_2026-12-10）。
> - **檢索：** 三個子代理分頭執行（國際研究、國際政策、臺灣中央來源），判讀由本 session 複核。只查一次。
> - **查詢時間：** 2026-12-04T00:24Z–00:37Z（UTC）。
> - **請求紀錄：** 都沒帶 email 或 mailto，沒換 User-Agent，沒用無頭瀏覽器。MDPI 出版社頁回 403，未繞過。韓國教育部第 1 次連線重置，第 2 次 200。arXiv API 200。
> - **管理者決定（2026-12-03 在本 session）：** 「確認，照建議」（KICE〈KICE 현장의 재구성〉第 3 號不發、義大利 MIM 不發、丹麥 UVM 改讀 /aktuelt/nyheder）；「ILE 2764526 收」「JRTE 2761387 收」，已補登 D20261203-05、06（#514、#516）。
> - **結果：國際 1 則，臺灣 0 則。** 知識庫 KB-2026-0660（候選 W2026-12-04-A01）。
>   - D20261204-01 Education and Information Technologies 14189（A）
> - **第二輪：** 隔離子代理逐句對照出版社頁，通過；分類理由改為逐字引用範圍準則，摘要「較少用來」改為「而非用來」以貼近 rather than。同一模型，非獨立審閱。

## 國際

### 研究查詢

| 來源 | 查詢 | 狀態 | 結果 |
|---|---|---|---|
| Crossref | from／until-created 12-03～12-04，六組關鍵詞 | 200 | 644／3666／1018／916／3370／1364 |
| Crossref（proceedings-article） | 同日期 | 200 | 108／151／12／699／220／121，無合格項目 |
| Crossref（監測期刊 ISSN，J01–J53，6 批） | 帶與不帶 AI 詞 | 200 | 不帶 218 筆，帶 AI 詞 22 筆 |
| 教學代理人 | Crossref（11-26 起，取 100）、OpenAlex（32 筆）、arXiv | 200 | 無 K-12 合格項目 |
| arXiv API | 四組，11-26～12-04 | 200 | 0／2／0／0，非 K-12 或已見 |
| arXiv /new | cs.CY、cs.HC（12-03 批次） | 200 | 各 29 筆，新項 4 筆皆非 K-12 |
| alphaXiv | discover_papers，11-26 後 | 成功 | 9 筆，新 1 筆（課程層級，不收） |

- Crossref 去重後 819 筆，未見且同時涉 AI 與 K-12 者 87 筆。Atlantic Academic Press（10.70767）三篇依不收出處排除。

**收錄：**
- **D20261204-01** Education and Information Technologies `10.1007/s10639-026-14189-5`（J05）
  - 首發：Published: 03 December 2026；citation_publication_date 2027/01 為卷期日，不採用。Crossref 無摘要，摘要取自出版社頁。
  - 研究內容：四個物理班 120 名九年級學生在教師引導的直流電路虛擬探究中，向生成式 AI 聊天機器人提出的 255 則提問（90 人）的分析。
  - 摘錄：摘要第 2、3、4、9 句；描述性發現；作者對鷹架設計的建議不寫入。摘要未寫國別（作者單位在中國與泰國），不標國別。
  - 判定：A（S-LRN、S-BAS），依範圍準則「學生使用 AI 時的提問、查證或依賴行為（若重點在這些行為，可判 A）」。

**待管理者決定（清單外出處）：**
- BMC Pediatrics `10.1186/s12887-026-08124-3`〈Adolescents' AI use and the digital divide: rapid survey evidence following the release of ChatGPT〉
  - 首發：Published 03 December 2026。美國 1,510 名 9～17 歲青少年調查（另有 457 名大學年齡次樣本），探討 AI 覺察、使用與知覺影響的社經差異。
  - 判 A（S-BAS、S-ETH），k12（主樣本）。Springer Nature 同儕審查期刊。**建議收**，範圍說明註明次樣本為大學年齡。期限 12-10。
- Frontiers in Psychology `10.3389/fpsyg.2026.2024512`〈What does a correct answer reveal? AI-assisted practice and performance without AI〉
  - 首發：Published 03 December 2026。二次分析 Bastani et al.（2025）土耳其高中 839 名學生的公開實驗資料，比較不同支援條件下練習正確率與其後獨立表現的關係。
  - 判 B（S-LRN、T-TEA），k12。摘要主體是各條件的成效比較，依規只能寫設計。**建議不收**，轉月報背景（既有資料的再分析，可寫內容有限）。
- Psychology and Education: A Multidisciplinary Journal（PEMJ）4 篇（10.70838/pemj.650704、650705、650803、650702；Crossref published-online 2026-11-27）
  - 菲律賓教師的 AI 研究：650704 基礎教育教師 10 人、650803 基礎教育教師 8 人、650702 小學教師 91 人、650705 公立學校體育教師 10 人（學段未寫）。
  - 管理者 2026-10-18 的例外只及「菲律賓針對高中教師」。**建議維持原範圍，四篇都不收**；若要擴及其他學段教師，請另行指示。

**依規不發：**
- Discover Education `10.1007/s44217-026-02533-3`（J32，Published 12-03）：ChatGPT 評量心智圖的接受度，中學與高教教師各 294 人，K-12 未過半，依混合樣本看多數規則不發。
- TIIKM International Conference on Future of Education `10.17501/26307413.2026.9105`：泰國三年級數學教師 AI 教學設計能力需求；商業會議論文集，性質同已不收的 IAFOR，不收。

**待補與觀察：** MDPI Journal of Intelligence 14120322（403，是否涉 AI 不明）；IEEE R10-HTC 11814097、ACM AID 2026 兩篇（無摘要、首發日不明）；Upubscience ERHD 3069（4 頁概念文，審查品質存疑）、TRANSTOOL 2425（小刊）、MDPI Children 1709（Perspective）、Springer Essentials 德文專書（專書不收）。

**不收：** 師培或職前、高教與成人、首發超過 7 天、AI 只是方法者多篇（見子代理紀錄）。

### 政策查詢

| 來源 | 狀態 | 結果 |
|---|---|---|
| GOV.UK DfE | 200 | 12-03 起 25 件；托育數位裝置、AI 與資料保護指引（見下）；同批 CCTV 指引與專家報告 AI 很少，C |
| GOV.UK Ofqual、Ofsted | 200 | Ofsted 年報 2025/26 有 AI 段落 9 處，皆附帶，C |
| GOV.UK 全站 AI × education | 200 | 英印 AI 合作與青年黑客松等，C |
| DfE 諮詢網站 | 200 | 無變化 |
| Federal Register | 200 | 12-03 期 118 筆、12-04 期查詢時 0 筆；public inspection ED 1 件（撤銷指引，見下） |
| MEXT | 200 | 4 件無 AI；mext_02412 未改版 |
| 中國教育部、中國政府網 | 200 | 要聞 1 件（特殊教育調研），無 AI |
| 香港政府新聞公報 | 200 | 12-03 約 36 則、12-04 1 則，無 AI |
| 韓國教育部 | 200（第 2 次） | 107982 特教 AI 研討會預告（活動預告，不發）；107967 APEC 論壇預告，C |
| KICE、KERIS、UNESCO、Eurydice | 200 | KICE 5103617 論壇預告（AI 只在演講題目，C）；UNESCO Jalisco AI 倫理策略（全社會 AI 治理，C）；KICE 研究板仍為 3948 |

**待管理者決定：**
- **英國 DfE〈Early years safeguarding: digital device, AI and data protection〉**（first_published_at 2026-12-03T09:30Z；非法定指引 37 頁，第 33～36 頁為 AI 專節）
  - 要點：每個場所訂 AI 使用政策與查核 AI 產出的步驟；AI 協助規劃的活動先做風險評估；不得上傳可辨識的兒童照片；「Generally, AI tools and toys are not suitable for early years aged children. Their use in settings is not recommended.」
  - 內容屬 A（T-ETH、T-BAS），但對象為照顧「children aged 0-5 years」的托育與幼兒場所，文件未寫年齡比例，3～6 歲是否過半無法判斷（同 12-02 瑞典幼教先例）。**建議不發每日短訊，轉月報背景。** 期限 12-10。
- **美國教育部〈Notice of the Rescission of Guidance Documents〉**（FR 2026-24677；public inspection 2026-12-03 08:45 ET，12-04 刊登）
  - 撤銷 118 份指引，其中 1 份是民權辦公室 2024 年〈Avoiding the Discriminatory Use of Artificial Intelligence〉，公告稱其「more likely to create baseless fear than provide clarity」（原文該列將 AI 寫成「Super Intelligence (SI)」）。
  - AI 只占 118 份中的 1 份，依「AI 只是一小部分」判 C。**建議不發每日短訊，轉月報背景（風險關切與政策調整）。**

**更正 12-03 紀錄：** 中國〈關於深入推進基礎教育高質量發展的意見〉全文（中國政府網 12-02）中，AI 設有專條第（十）條「穩慎推進人工智能應用」（約 130 字，含「加強學生人工智能素養教育」），不是 12-03 紀錄所寫的「只有一句」。全文主軸仍是基礎教育整體，維持判 C，列月報背景。

- **E5a：** 11-27～12-04 未見漏收。KICE ORM 2026-42-3（2026-08）、ORM 2026-72（2026-10）早已公開，非新項目，列月報背景。

## 臺灣

| 來源 | 狀態 | 新筆數（12-03 08:23 後） | AI 命中 |
|---|---|---|---|
| 教育部即時新聞 RSS | 200 | 5 | 高職優20研討會（邊界，判 C，見下）；原資中心主管聯席會議（大專，C）；其餘無 AI |
| 國教署即時新聞 | 200 | 2（重複） | — |
| 資科司、師培藝教司、學特司 RSS | 200 | 0 | — |
| 行政院公報開放資料 | 200 | 115-12-03 期 16 筆 | 教育部 1 筆（學士後教育學分班，師培），無 AI |
| 行政院本院新聞 RSS、HTML 列表 | 200 | 6 | 「以AI對抗AI」資安、打詐綱領，C |
| 國科會 | 200 | 1 | AI 創新獎（智慧醫療），C |
| 數位部 | 200 | 0 | — |

- **邊界：** 國教署〈高職優質化20週年〉研討會（12-03）主題含「AI賦能」，有「AI融入教學」論文與成果交流，但 AI 是綠色技能、職場 SEL、英語、跨域等並列主題之一，新聞未寫 AI 部分的具體內容。依 11-27 藝教30論壇、12-01 教育基金會年會先例判 C。
- **E5a：** 11-27～12-04 未漏收。

## 需要管理者處理

- **單篇例外與邊界待定：**
  - BMC Pediatrics 08124（建議收，12-10 到期）
  - Frontiers in Psychology 2024512（建議不收）
  - PEMJ 4 篇（建議維持只收高中教師，四篇不收）
  - DfE 托育 AI 指引（建議不發，轉月報背景）
  - 美國教育部撤銷指引（建議不發，轉月報背景）
- **來源清單：** 丹麥 UVM 改網址已由管理者確認，請轉告編輯 session 更新 policy-monitoring-sources.md。

## 請管理者用瀏覽器處理（2026-12-04）

| 序 | 項目 | 要什麼 | 期限 |
|---|---|---|---|
| 1 | 12-03 週四政策列表掃描（見 2026-12-03-daily-check；FTC 列略過） | 各站 11-26 以後與中小學 AI 相關的新項目 | 12-10（12-03 列） |
| 2 | https://unesdoc.unesco.org/ark:/48223/pf0000400135_eng （UNESCO IITE 融合教育報告） | UNESDOC 頁的出版日期（反思池用） | 12-07（12-03 列） |

本日無新增。
