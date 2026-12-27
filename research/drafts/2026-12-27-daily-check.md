# 每日短訊查核紀錄：2026-12-27（國際 3 則，管理者決定後發布）

> 每日短訊例行作業，由排程觸發，在每日短訊專用 session 執行；今天週日。候選池沿用 `2026-12-25_2026-12-31.json`。
> - **檢索：** 三個子代理分頭執行（國際研究、國際政策、臺灣中央來源），判讀由本 session 複核。
> - **查詢時間：** 2026-12-27T00:24Z–00:35Z（UTC）。
> - **請求紀錄：**
>   - 都沒帶 email 或 mailto，沒換 User-Agent，沒用無頭瀏覽器。
>   - T&F、SAGE、UNNES、ScienceDirect 回 403，行政院公報開放資料回 Cloudflare 驗證頁（403），都未繞過。
>   - Crossref 429 間隔後重試取得 200。
>   - 例外：
>     - 韓國教育部前兩次 rc=35，第 3 次 200。
>     - UNESCO newsroom 第 1 次 rc=52，重試 200。
>     - UNESCO 單篇〈How can we prevent inequalities deepening in the future?〉curl 兩次 rc=52，依管理者 2026-12-26 確認的規則改用 WebFetch 讀一次，只當內容線索（結論不涉 AI 素養，不列候選）。
> - **結果：國際 0 則，臺灣 0 則。** 今日研究候選都在監測清單外，政策只有一則邊界，都列管理者決定（見「需要管理者處理」）。
> - **規則更新：** main 已更新 policy-monitoring-sources.md（chukyo18、UVM、KICE 研究板網址）、research-tools-guide.md（arXiv 公告日）與 ai-literacy-scope-criteria.md（回顧類學段定義）。

## 國際

### 研究查詢

| 組 | 查詢 | HTTP | 筆數 |
|---|---|---|---|
| Crossref journal-article | created 12-26～12-27，六組關鍵詞，每組讀前 60 筆 | 200 | 1927／462／354／374／539／1450 |
| Crossref proceedings-article | 同上 | 200（429 重試後） | 47／8／8／10／9／77 |
| Crossref 監測 ISSN J01–J53（6 批） | 不帶／帶 AI 詞 | 200 | 5／6／3／1／3／4；1／2／0／1／2／3 |
| 教學代理人 Crossref／OpenAlex／arXiv | 12-20 起 | 200 | 無新合格項目 |
| arXiv API 四組、cs.CY／cs.HC pastweek 與 /new | — | 200 | 最新仍為 12-25 批次；12-26、12-27 週末照常無公告；API 結果都是已見 ID |

- **監測清單內（J01–J53）：** 今天沒有可發項目。
  - Computers and Education Open（J41）`10.1016/j.caeo.2026.100444`（教師 AI 能力框架的概念綜整）：只有 published-print 2026-12、無摘要、ScienceDirect 403，學段不明，列瀏覽器清單。
  - ILE（J40）`10.1080/10494820.2026.2784924`：Crossref published-online 12-25、無摘要，作者在大學，偏大學對象，觀察。
- **清單外、列管理者決定（見下）：** SSIDT `10.2478/ssidt-2026-0009`、Dinamika Pendidikan `10.15294/dp.v21i2.63401`、Journal of Special Education Technology `10.1177/01626434261520210`、Buletin Poltanesa `10.51967/tanesa.v27i2.4041`、Thamar 大學文學院心理與教育研究期刊 `10.53285/artsep.v8i4.3547`。
- **待定：** International Journal of Educational Research `10.1016/j.ijer.2026.103186`（教師 AI 素養、回應式教學與學生投入的三波多報告者研究）：只有 published-print 2027、無摘要、ScienceDirect 403，列瀏覽器清單。
- **不收：**
  - **大學、成人、師培對象多筆：** BJET `70109`、TOCE 兩篇、EJED 四篇、JECR、ERR `100888` 等。
  - **學段不明或敘述性回顧：** Revista GEI、SENTRI。
  - **非實證或概念文章：** Science Innovation、Ethics and Education、JMLE。
  - **AI 只是一環：** IJSED。
  - **依先例不收：** IJRISS。
  - **C 類：** ERR `100889`。
  - **首發早於 7 天或有更早版本：** 多筆。
- **回查：**
  - 以下都未能解決，仍無線上日或無摘要：C&E `105838`、`105826`，Acta Psychologica `108320`，JTPE，CAEAI `100705`，L&I `102524`。
  - ACM `3871368.3871413`：published-online 12-23 與 issued 09-11 仍不一致。
  - NBER `w36146`：仍只有 2026-12。
  - Brill APSE：只有 published-print 12-21。
  - JCAL `70402`：學段 unknown。
  - JER `2779773`：Crossref 無摘要。
  - IEEE 四篇：無摘要、無線上日。
- **工作紀錄：** 子代理第一次執行時誤把 12-26 scratchpad 的三個合併檔重新產生（DOI 集合不變），已改正路徑後重跑；repo 與 12-26 的原始檔未受影響。

### 政策查詢

| 來源 | HTTP | 列表最新 | 新項目 | 命中 |
|---|---|---|---|---|
| GOV.UK DfE／Ofqual／Ofsted、全站 12-26 全日 | 200 | 12-24 | 全站 5 則，無教育 | 0 |
| DfE 諮詢網站 | 200 | 無變動 | 0 | 0 |
| Federal Register（ED、ED×AI、"AI literacy"）、public inspection 12-28 | 200 | Ed-Flex（已處理）；12-28 尚未上架 | 0 | 0 |
| MEXT 新着 RSS、報道発表 | 200 | 12-25（無變動） | 0 | 0 |
| 中教審 002／004／101／129、總會、chukyo3、chukyo18 | 200 | 12-24（無變動） | 0 | 0 |
| 中國教育部、中國政府網 | 200 | 12-24（無變動） | 0 | 0 |
| 香港新聞公報 | 200 | 12-26 全日、12-27 | 4，不涉教育 | 0 |
| 韓國教育部 보도자료 | 第 3 次 200 | 108161（12-24） | 0 | 0 |
| KICE、KERIS | 200 | 12-24 | 0 | 0 |
| UNESCO newsroom 第 1 頁與 Load more 第 1～5 頁 | 200 | 12-24 | 補看 12-18～12-23 共 20 則 | 1 邊界（見下） |
| Eurydice | 200 | 12-18 | 0 | 0 |

- **UNESCO〈UNESCO and the European Union strengthen vocational education in Nukus through modern facilities and digital skills development〉**（2026-12-23；頁面 datePublished 2026-12-23）：烏茲別克 Nukus 職業教育機構教師依 UNESCO 教師 AI 能力框架受訓的項目報導；內容判 A（T-BAS、T-ETH、T-TEA、T-PD），但辦學單位為 technicum 與 college，學段可能屬高中後職業教育，原文未寫明；屬活動成果報導。建議學段確認前不發。
- **UNESCO 其他補看項目：** 2027 媒體與資訊素養週預告、Salamanca MIL City、倫敦與盧比安納 AI 倫理（研究生與專業人士）、SPARK-AI（公部門）等，都不發。
- **E5a：** 12-20～12-27 未見漏收；UNESCO 12-19～12-24 今日已完整檢視。

## 臺灣

| 來源 | 狀態 | 新筆數（12-26 08:24 後） | AI 命中 |
|---|---|---|---|
| 教育部即時新聞 RSS | 200 | 4 | 1（見下） |
| 師培藝教司 RSS | 200 | 1（與教育部 RSS 重複） | 0 |
| 資科司、國教署、學特司 | 200 | 0 | — |
| 行政院公報開放資料 | **403**（Cloudflare 驗證頁，連續第四天，未繞過） | 未能讀取 | 未能讀取 |
| 行政院本院新聞、國科會、數位發展部 | 200 | 0 | — |

- **教育部〈樂齡學習再升級！教育部推出創新數位學習教材 AI講師與虛擬學伴陪伴長者探索數位生活〉**（2026-12-27，終身教育司）：教材 10 個單元中有「AI生活應用」，其餘為一般數位素養；對象為樂齡民眾（adult），不進每日短訊與週報，月報可考慮（A 或 C 邊界）。
- **國教署 HTML 列表：** 仍未列出教育部 RSS 12-25「國教署推動特教新手教師領航」與 12-26 食農教育稿，最新仍為 12-23。
- **E5a：** 12-20～12-27 RSS 與 HTML 來源未漏收；公報 115-12-23～12-27 期讀不到。

## 需要管理者處理

- **管理者 2026-12-26 確認（文獻 session 轉知後在本 session 回覆「照建議」）：**
  - UNESCO newsroom 讀不到時可改用 WebFetch 當線索，發布日期仍回原始頁面確認，確認不到就不發；今日起照此執行。
  - GEHU 不列入監測清單，維持逐篇判斷，月底檢視。
  - 兩項都請轉告編輯 session 寫入規則文件（research-tools-guide 3.7、venue-watchlist）。
- **本日新列（都是清單外或邊界，請決定）：**
  - SSIDT（EKA University of Applied Sciences，De Gruyter Brill 平台）`10.2478/ssidt-2026-0009`：
    - 內容：拉脫維亞 Riga 學校 51 名 1–12 年級教師，對以 AI 生成圖像學習國家象徵與文化的看法，先導問卷研究。
    - 首發日：頁面 Published online Dec 23, 2026。
    - 判讀：B（T-TEA）、k12，作者摘要型。
    - 建議：收，期限 12-30。
  - Dinamika Pendidikan（Universitas Negeri Semarang）`10.15294/dp.v21i2.63401`：
    - 內容：印尼 Surabaya 173 名高中生在經濟課使用 ChatGPT 的 UTAUT 研究。
    - 首發日：Crossref published-online 12-23，UNNES 頁 403。
    - 判讀：B（S-LRN）、k12，只能書目型。
    - 建議：收書目型，期限 12-30。
  - Journal of Special Education Technology `10.1177/01626434261520210`：
    - 內容：22 項廠商 AI 認證課程能否培養特教人員 AI 素養的系統性檢視。
    - 首發日：Crossref published-online 12-26，SAGE 頁 403。
    - 判讀：A（T-BAS、T-ETH）、other_stakeholders（特教人員，未限定學段），只能書目型。
    - 說明：納入對象是認證課程而非研究，回顧類學段規則不直接適用。
    - 建議：比照 D20261225-04 收書目型，期限 12-31。
  - Buletin Poltanesa（Politeknik Pertanian Negeri Samarinda）`10.51967/tanesa.v27i2.4041`：
    - 內容：印尼東加里曼丹 YPPSB 小學教師 AI 整合準備度問卷（100 筆）。
    - 首發日：頁面 12-26。
    - 判讀：A、k12。
    - 建議：農業專科學校綜合期刊，品質弱，觀察、暫不收，期限 1-2。
  - Thamar 大學文學院心理與教育研究期刊 `10.53285/artsep.v8i4.3547`：
    - 內容：沙烏地阿拉伯 Tabuk 114 名自閉症學生教師使用 AI 的教學挑戰問卷。
    - 首發日：頁面 12-26。
    - 判讀：A，學段未明寫。
    - 建議：品質無法核實，觀察、暫不收，期限 1-2。
  - UNESCO Nukus 職業教育教師 AI 研修報導：建議學段確認前不發，期限 12-30。
- **請轉告編輯 session（前日未轉者仍有效）：**
  - UNESCO WebFetch 規則與 GEHU 決定寫入規則文件。
  - 丹麥 UVM 新聞列表網址已由編輯 session 更新，完成。
- **GitHub 權限：** 本 session 推送仍回 403，經管理者帳號的 Composio GitHub 連線提交。

## 請管理者用瀏覽器處理（2026-12-27）

| 序 | 項目 | 要什麼 | 期限 |
|---|---|---|---|
| 1 | https://doi.org/10.1002/jcal.70402 （J06；12-22 列） | Wiley 文章頁或全文方法節，確認數學教師學段 | 12-27（今日到期） |
| 2 | https://doi.org/10.1080/00220671.2026.2779773 （12-22 列） | T&F 文章頁摘要截圖 | 12-27（今日到期） |
| 3 | https://doi.org/10.58421/gehu.v5i6.1616 （D20261221-03 書目型；12-21 列） | 文章頁摘要截圖，可升為作者摘要型 | 12-27（今日到期） |
| 4 | https://doi.org/10.3390/educsci16122190 （D20261222-01 書目型；12-22 列） | MDPI 文章頁摘要與 Published 日期截圖 | 12-28 |
| 5 | https://doi.org/10.1123/jtpe.2025-0401 （12-23 列） | Human Kinetics 文章頁的 Published online 日期 | 12-29 |
| 6 | https://doi.org/10.58421/gehu.v5i6.2524 （D20261223-05 書目型；12-23 列） | 文章頁摘要截圖，可升為作者摘要型 | 12-29 |
| 7 | https://doi.org/10.1177/01626434261520200 （D20261225-04 書目型；12-25 列） | SAGE 文章頁摘要截圖，可升為作者摘要型 | 12-29 |
| 8 | https://doi.org/10.1016/j.caeai.2026.100705 （J02；12-23 列） | ScienceDirect 的 Available online 日期與納入研究的學段分布 | 12-30 |
| 9 | https://doi.org/10.1177/08920206261517215 （D20261224-04 書目型；12-24 列） | SAGE 文章頁摘要截圖，可升為作者摘要型 | 12-30 |
| 10 | https://doi.org/10.1002/rrq.70154 （D20261225-02 書目型；12-25 列） | Wiley 文章頁摘要截圖，可升為作者摘要型 | 12-30 |
| 11 | https://doi.org/10.56278/asten.v10i2.4252 （D20261225-03 書目型；12-25 列） | 文章頁摘要截圖，可升為作者摘要型 | 12-30 |
| 12 | 行政院公報 https://gazette.nat.gov.tw/ 115-12-23～12-27 期（12-25 列） | 教育部與國教署的令與公告標題；重點是 12-23 國教署國際教育經費作業要點修正 | 12-30 |
| 13 | https://doi.org/10.1145/3871368.3871413 （ACM；12-26 列） | ACM 頁的 Published 日期與摘要 | 12-30 |
| 14 | https://doi.org/10.1016/j.compedu.2026.105826 （J01；12-24 列） | ScienceDirect 的 Available online 日期、摘要與納入研究的學段分布 | 12-31 |
| 15 | https://doi.org/10.1016/j.learninstruc.2026.102524 （J15；12-24 列） | ScienceDirect 的 Available online 日期，確認教師學段 | 12-31 |
| 16 | https://doi.org/10.3386/w36146 （NBER；12-25 列） | NBER 頁的發布日期 | 12-31 |
| 17 | https://doi.org/10.1163/23641177-bja10113 （Brill APSE；12-25 列） | Brill 頁的 Published online 日期 | 12-31 |
| 18 | https://doi.org/10.1016/j.ijer.2026.103186 （IJER；本期新列） | ScienceDirect 的 Available online 日期與摘要（確認學段） | 1-2 |
| 19 | https://doi.org/10.1016/j.caeo.2026.100444 （J41；本期新列） | ScienceDirect 的 Available online 日期與摘要（確認學段） | 1-1 |
| 20 | IEEE Xplore 文件 11839405、11839271、11839347、11839194 （12-26 列） | 摘要與 Date Added to IEEE Xplore，確認學段 | 1-1 |
| 21 | https://doi.org/10.58421/gehu.v5i6.2196 （D20261207-03；12-21 列） | 全文 PDF，核對方法節樣本 | 週報出刊前 |

- **已過期移除：** C&E `10.1016/j.compedu.2026.105827`、JBSE `10.33225/jbse/26.25.1087`（D20261221-02 維持書目型），期限 12-26，轉週報或月報背景。

## 管理者決定與發布（2026-12-27）

- **管理者決定：** 2026-12-27 在每日短訊 session 回覆「照建議」：
  - 收：SSIDT `10.2478/ssidt-2026-0009`、Dinamika Pendidikan `10.15294/dp.v21i2.63401`、JSET `10.1177/01626434261520210`。
  - 觀察不收：Buletin Poltanesa `4041`、Thamar artsep `3547`。
  - 不發：UNESCO Nukus 報導。
- **發布：** D20261227-01～03（KB-2026-0728～0730，W2026-12-25-A07～A09），全屬國際段。
  - D20261227-01 SSIDT：B（T-TEA），作者摘要型，讀 reference-global 頁（Published online Dec 23, 2026）。
  - D20261227-02 Dinamika Pendidikan：B（S-LRN），書目型；UNNES 頁 403，首發日依 Crossref published-online 2026-12-23。
  - D20261227-03 JSET：A（T-ETH、T-PD），書目型，other_stakeholders；SAGE 頁 403，首發日依 Crossref published-online 2026-12-26。
- **第二輪：** 由隔離子代理逐句對照原文。Dinamika 通過；SSIDT 與 JSET 小修，已改。同一模型，非獨立審閱。
  - SSIDT：摘要「各科」改為「來自不同學科」，來源機構改依頁面寫法。
  - JSET：T-ETH 內涵改為「辨識AI風險與安全防範」，因為資料隱私只見於結果句。
- **瀏覽器清單新增：**
  - https://doi.org/10.15294/dp.v21i2.63401 （D20261227-02 書目型）：UNNES 文章頁摘要截圖，可升為作者摘要型，期限 12-30。
  - https://doi.org/10.1177/01626434261520210 （D20261227-03 書目型）：SAGE 文章頁摘要截圖，可升為作者摘要型，期限 1-2。
