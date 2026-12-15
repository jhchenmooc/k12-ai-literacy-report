# 每日短訊查核紀錄：2026-12-15（1 則）

> 每日短訊例行作業，由排程觸發，在每日短訊專用 session 執行。今天週二，候選池沿用 `2026-12-11_2026-12-17.json`。
> - **檢索：** 三個子代理分頭執行（國際研究、國際政策、臺灣中央來源），判讀由本 session 複核。每個來源只查一次。
> - **查詢時間：** 2026-12-15T00:23Z–01:02Z（UTC）。
> - **請求紀錄：**
>   - 都沒帶 email 或 mailto，沒換 User-Agent，沒用無頭瀏覽器。
>   - T&F 回 403，Elsevier 只回轉址腳本，都未繞過。
>   - 韓國教育部列表頁前兩次 curl 連線錯誤（rc=35），第 3 次取得。
>   - 行政院公報開放資料恢復 200。
> - **結果：國際 1 則，臺灣 0 則。** 知識庫 KB-2026-0684（候選 W2026-12-11-A09）。
>   - D20261215-01 韓國教育部〈인공지능(AI) 기술로 세상을 이롭게, 디지털새싹 문제해결 경진대회 성황리에 마쳐〉（A）
> - **第二輪：** 隔離子代理逐句對照單篇頁與附件 hwpx，同一模型，非獨立審閱。判定需小修：
>   - 書目行拆開列表頁、單篇頁與附件的讀取紀錄。
>   - 摘要改用臺灣用語（組別、本賽、原型、教育部長獎），並照原文寫決賽評分方式。
>   - 範圍說明補國政課題全名；新聞稿對活動成效與學生收穫的敘述屬機構自述，不轉述，並加註機構自述成效。
>   - 分類理由刪去原文未明寫的「全國」。
>   - 發布閘門要求外國機構冠國名：摘要「教育部長獎」改為「韓國教育部長獎」。
> - **GitHub：** 本 session 的 git 推送仍回 403；依管理者 12-05 指示，經管理者帳號的 Composio GitHub 連線提交、開 PR 與合併。

## 國際

### 研究查詢

| 來源 | 查詢 | 狀態 | 結果 |
|---|---|---|---|
| Crossref | from／until-created 12-14～12-15，六組關鍵詞 | 200 | 786／4306／844／978／1975／1356（每組依相關度讀前 60 筆） |
| Crossref（proceedings-article） | 同日期 | 200 | 182／204／11／340／478／115 |
| Crossref（監測期刊 ISSN，J01–J53，6 批） | 帶與不帶 AI 詞 | 200 | 不帶 209 筆，帶 AI 詞 30 筆，全部讀完 |
| 教學代理人 | Crossref（12-07 起，取 100）、OpenAlex（31 筆）、arXiv（0） | 200 | 無合格項目 |
| arXiv API | 四組，12-07～12-15 | 200 | 0／0／0／0；不加日期的補查，最新送件日只到 12-05 |
| arXiv /new 與 pastweek | cs.CY、cs.HC | 200 | 讀到 12-14（週一）批次與過去一週 5 個批次，共 307 個 ID，其中 82 個未見，逐筆篩過；週二批次在 01:01Z 仍未公布 |

- Crossref 去重後 840 筆，其中已見 84 筆；未見且同時涉 AI 與 K-12 的 80 筆，逐筆人工篩過。alphaXiv 未使用。
- **12-14 arXiv 週一批次：** 已由今天的 /new 與 pastweek 頁補篩，沒有可刊項目。2612.17373（小學課堂社交機器人家教）摘要沒有 AI，列觀察。
- **回查：**
  - J01 `compedu.2026.105817`、`105820`：Crossref 仍沒有摘要，也沒有 published-online。
  - J40 `10494820.2026.2774926`（EduAIF）：Crossref 仍沒有摘要；T&F 頁回 403（Cloudflare），未繞過。

**收錄：** 無。

**列管理者決定（都有出版社頁摘要可讀，首發皆為 2026-12-14，期限 12-21）：**
- **European Journal of Educational Research `10.12973/eu-jer.16.1.329`**〈Artificial Intelligence Competencies and Perceptions Toward AI Integration Among Islamic Education Teachers in Jordan: An Explanatory Sequential Mixed-Methods Study〉
  - 期刊在觀察池（2026-10-27 決定），命中時逐篇判斷。
  - 首發：頁面「Online Pub. date: December 14, 2026」，Crossref published-online 同日。
  - 內容：約旦札爾卡 173 名中學伊斯蘭教育教師的 AI 能力與知覺，問卷加 15 人訪談，不是介入研究。
  - 判定：A（T-BAS、T-TEA、T-PD），k12。
  - 疑點：作者自述知覺量表 α 只有 .565、因素結構不明。
  - **建議收**，作者摘要型，只寫設計與樣本，不寫量表數值與推論檢定。
- **Frontiers in Psychology `10.3389/fpsyg.2026.2012687`**〈How do the cognitive and behavioral patterns of primary school students with high and low self-efficacy differ in human-AI collaborative mathematical modeling?〉
  - 期刊列為「觀察」，前例 `fpsyg.2026.2057601` 經管理者決定收錄。
  - 首發：頁面 Published 14 December 2026（citation_online_date 11-30 是接受日），Crossref published-online 同日。
  - 作者：陝西師範大學教育學部與附屬小學。
  - 內容：中國 108 名五年級學生在教育聊天機器人支援下做數學建模，依自我效能高低比較認知與行為模式。全體學生都用聊天機器人，屬比較研究，不是介入研究。
  - 判定：B（S-LRN），k12。
  - **建議收**，作者摘要型。
- **Early Childhood Education Journal `10.1007/s10643-026-02392-5`**〈Enhancing Kindergarten Teachers’ Generative AI Literacy Through Co-Designed Professional Development: An Exploratory Mixed-Methods Study〉
  - 期刊不在清單，Springer 出版。
  - 首發：Springer 頁 Published 14 December 2026，Crossref published-online 同日。
  - 作者：北京師範大學教育學部。
  - 內容：中國 19 名幼兒園教師參加六週共同設計的生成式 AI 素養專業發展。單組前後測加質性資料，屬介入研究。
  - 判定：A（T-BAS、T-ETH、T-TEA、T-PD），k12（幼兒園教師）。
  - **建議收**，作者摘要型，只寫設計與樣本，成效結果不寫入。

**監測清單內待定（列瀏覽器清單）：**
- J26 Learning, Media and Technology `10.1080/17439884.2026.2773371`〈How multicentric public–private governance is embedded in a large-scale AI literacy initiative: Evidence from Chile〉
  - Crossref published-online 2026-12-13；T&F 403，Crossref 與 OpenAlex 都沒有摘要；學段不明。
  - 若是中小學 AI 素養計畫，可判 A、other_stakeholders。
- J20 Teaching and Teacher Education `10.1016/j.tate.2026.105955`〈Exploring Novice Teachers’ Agency in GenAI-Supported Teaching: A Q Methodology Study〉
  - Crossref created 2026-12-14，沒有 published-online 與摘要；Elsevier 頁讀不到。
  - 依篇名可能是 A（T-PD、T-TEA）、k12。

**清單外觀察：**
- Journal of Digital Educational Technology `10.29333/jdet/20107`：Modestum 出版（與 J50 同出版者）；柬埔寨 313 名高中生以 ChatGPT 練英語口說的問卷研究，B。頁面 citation_online_date 12-14，但 Crossref 只有卷期日 2027-01-01。建議暫不收。
- 品質或日期有疑點、不建議收：Journal of Multidisciplinary Knowledge `jmk.v6.i2.219`（日期矛盾）、Interdisciplinary Journal of Lifelong Learning `15607892`、The Mathematical Education `mathedu.26.6545`（沒有摘要）、`jte.2026.10.22.2.1.13`（published-online 是未來日期）等。
- 依不收出處排除：`10.33422/jarss.v9i4.1981`（Diamond Scientific）。

**不收：** J29 `2000701`、`1984890`、`2034124`，J47 `16122145`，J52 `16122396`（大學或職前）；J01 `105818`、`105822`，J46 `2767800`（可能是 C）；J32、J39 理論或觀點文；J35 `ijcci.2026.100864`（回顧）。

### 政策查詢

| 來源 | 狀態 | 結果 |
|---|---|---|
| GOV.UK DfE、Ofqual、Ofsted | 200 | DfE 14 則（學校膳食標準、高需求經費、教師留任資料等），都沒有 AI；Ofqual、Ofsted 無新項目 |
| GOV.UK 全站 AI × education | 200 | Skills England 兩則（勞動力技能）、CMA 對 Meta AI agents 案等，都是 C |
| DfE 諮詢網站 | 200 | 無新項目 |
| Federal Register | 200 | 12-15、12-16 期讀取時尚未刊出；public inspection 有 ED 2026-25504（協商立法委員會，屬高教），C；"AI literacy" 0 筆 |
| MEXT | 200 | 新着 5 則、報道発表 4 則，都沒有 AI；12-11 大臣記者會文字版仍未上網 |
| 中教審部會索引頁 | 200 | **002** 最新第 166 回（12-03）、**004** 最新第 138 回（12-11）、**101** 最新第 24 回（12-07）、**129** 最新第 1 回（12-08），四頁都沒有新資料；004 第 138 回議事録未上網；次期學習指導要領尚無正式答申 |
| 中國教育部、中國政府網 | 200 | 工作動態〈2026年全国中小学科学教育工作推进会召开〉（12-14）全文沒有 AI，C |
| 香港政府新聞公報 | 200 | 12-14 全日與 12-15 約 29 則，沒有教育或 AI 項目 |
| 韓國教育部 | 200（第 3 次） | **108091 數位新芽問題解決競賽（收錄，見下）**；108085 數位性暴力防治成果報告會（AI 只出現在得獎作品介紹，C）；108083、108084、108092 都是 C |
| KICE | 200 | 5103670〈「교육광장」2026년 겨울호(Vol.93) 발간〉（邊界，見下）；研究板仍為 3961 |
| KERIS | 200 | 最新 568（12-09），無新稿 |
| UNESCO newsroom、Eurydice | 200 | UNESCO 12-14 共 9 則，對象是創作者、大學或新聞業，都是 C；Eurydice 無新項目 |

**收錄：**
- **D20261215-01** 韓國教育部〈인공지능(AI) 기술로 세상을 이롭게, 디지털새싹 문제해결 경진대회 성황리에 마쳐〉 https://www.moe.go.kr/boardCnts/viewRenew.do?boardID=294&lev=0&m=020402&s=moe&boardSeq=108091
  - 首發：附件「보도시점 (인터넷)2026. 12. 15.(화)06:00」，列表與單篇頁日期 2026-12-15。「배포 12. 14. 15:30」是發給媒體的時間，不算公開。
  - 摘要依據：附件正文第 1、2 段與決賽評審段第 1、2 句。
  - 判定：A（S-BAS），k12；比照 D20261114-02 競賽前例。
  - 加註機構自述成效：新聞稿對活動成效與學生收穫的敘述不轉述。
  - 民間企業擔任各組贊助並參與專題指導，寫入範圍說明。

**邊界，列管理者決定：**
- **KICE〈「교육광장」2026년 겨울호(Vol.93) 발간〉**（配布 12-15 08:00）
  - 整期主題是閱讀教育。AI 的實質內容集中在三處：梨花女子大學教授玉賢真的專欄〈인공지능 시대의 독서교육〉（第 4–5 頁）、EBS 社長專訪、KICE 研究〈AI를 활용한 맞춤형 수업〉。
  - 專欄單獨看可判 A（S-LRN、S-ETH），但這是機關刊物中的具名學者專欄，不是政策；依 108006「AI 只占一部分」前例，整期判 C。
  - **建議不發每日短訊**，可作本週週報「國外反思選讀」候選或記入反思池。

- 韓國〈초‧중등 생성형 인공지능 활용 가이드〉仍未發布。
- **E5a：** 12-08～12-15 未漏收。
- **明日補查：**
  - Federal Register 12-15、12-16 期。
  - MEXT 12-11 大臣記者會文字版。
  - 中教審：004 第 138 回議事録、是否有正式答申、129 WG 第 2 回開催資訊。
  - KICE 公感論壇會後稿。
  - 香港 12-15 全日新聞公報。
  - 中國教育部 12-15 新稿。
  - arXiv 週二批次：由明日 /new 與 pastweek 頁補篩。

## 臺灣

| 來源 | 狀態 | 新筆數（12-14 08:23 後） | AI 命中 |
|---|---|---|---|
| 教育部即時新聞 RSS | 200 | 5 | 2，都判 C（見下） |
| 國教署即時新聞 | 200 | 1（與教育部 RSS 重複） | 同下 |
| 資科司、師培藝教司、學特司 RSS | 200 | 1／1／0（都與教育部 RSS 重複） | 同下 |
| 行政院公報開放資料 | 200（恢復） | 115-12-14 期 11 筆 | 沒有教育部或國教署項目；文化部 170102 補助要點的 AI 具結條款，C |
| 行政院本院新聞 | 200 | 0 | — |
| 國科會、數位部 | 200 | 0／0 | — |

- **教育部〈從100G躍升400G！ 新世代教育學術網路啟航．打造AI學研高速新紀元〉**（12-14）：主體是 TANet 骨幹網路升級，AI 只是背景語境，C。
- **國教署〈從動手做探索未來！國教署攜手地方打造多元職探場域〉**（12-14）：主體是職業試探示範中心，AI 只出現在一個地方中心的課程名稱，C（比照 12-12 食農教育前例）。
- **公報補查：** 115-12-12、12-13 確認沒有出刊；115-12-14 期已解析；115-12-15 期查詢時尚未上架，明日補查。
- **E5a：** 12-08～12-15 未漏收。

## 需要管理者處理

- **本日新列（期限 12-21）：**
  - European Journal of Educational Research `10.12973/eu-jer.16.1.329`：建議收（作者摘要型，只寫設計與樣本）。
  - Frontiers in Psychology `10.3389/fpsyg.2026.2012687`：建議收（作者摘要型）。
  - Early Childhood Education Journal `10.1007/s10643-026-02392-5`：建議收（作者摘要型，成效結果不寫入）。
  - Journal of Digital Educational Technology `10.29333/jdet/20107`：建議暫不收。
  - KICE《교육광장》第 93 號：建議不發每日短訊，作週報選讀候選。
- **前日未決：**
  - 12-14 列：Media Education `10.13187/me.2026.4.634` 期限 12-15 已到，管理者未回覆，依建議不收。
  - 12-14 列：Kashmir Journal `kjard.2.12.2026.1262`，建議不收。
- **丹麥 UVM 來源網址：** 請轉告編輯 session。
- **GitHub 權限：** 本 session 推送仍回 403，請管理者重新連結 GitHub（https://claude.ai/connect-github ）。

## 請管理者用瀏覽器處理（2026-12-15）

| 序 | 項目 | 要什麼 | 期限 |
|---|---|---|---|
| 1 | 12-10 週四政策列表掃描（11 站）與丹麥 UVM 補讀（見 2026-12-10-daily-check）；12-10 列 | 各站 12-03 以後與中小學 AI 相關的新項目 | 12-17 |
| 2 | https://doi.org/10.1080/10494820.2026.2774926 （J40 EduAIF；12-13 列，已判 A、k12） | T&F 文章頁摘要截圖或全文 PDF，可直接補發為作者摘要型 | 12-19 |
| 3 | https://doi.org/10.1080/17439884.2026.2773371 （J26 智利 AI 素養計畫治理；本期新列） | T&F 文章頁摘要截圖或全文 PDF，用來判學段與 A／B | 12-20 |
| 4 | https://doi.org/10.1016/j.tate.2026.105955 （J20 新手教師 GenAI 教學能動性；本期新列） | ScienceDirect 的 Available online 日期與摘要截圖，或全文 PDF | 12-21 |
| 5 | https://doi.org/10.1016/j.compedu.2026.105817 （J01；12-10 列） | ScienceDirect 的 Available online 日期與摘要截圖，或全文 PDF | 12-16 |
| 6 | https://doi.org/10.1016/j.compedu.2026.105820 （J01；12-11 列） | ScienceDirect 的 Available online 日期與摘要截圖，或全文 PDF，用來判學段與首發日 | 12-17 |
| 7 | https://doi.org/10.3390/educsci16122128 （J47；D20261211-01 書目型；12-11 列） | MDPI 文章頁摘要與 Published 日期截圖，或全文 PDF（開放取用），可升為作者摘要型 | 12-17 |
| 8 | https://doi.org/10.1177/17411432261510866 （D20261213-03 書目型；12-13 列） | SAGE 文章頁摘要截圖或全文 PDF，可升為作者摘要型 | 12-16 |
| 9 | https://doi.org/10.1021/acs.jchemed.6c00659 （D20261213-04 書目型；12-13 列） | ACS 文章頁摘要截圖或全文 PDF，可升為作者摘要型 | 12-16 |
| 10 | https://doi.org/10.1177/17411432261509358 （D20261209-03 書目型；12-09 列） | SAGE 文章頁摘要截圖或全文 PDF | 12-15（今日到期） |
