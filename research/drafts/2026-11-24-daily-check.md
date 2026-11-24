# 每日短訊查核紀錄：2026-11-24（2 則）

> 每日短訊例行作業，由排程觸發，在每日短訊專用 session 執行。今天週二，候選池沿用 2026-11-20_2026-11-26。
> - **檢索：** 三個子代理分頭執行（國際研究、國際政策、臺灣中央來源）；判讀由本 session 複核。只查一次。
> - **查詢時間：** 2026-11-24T00:24Z–00:35Z（UTC）。
> - **請求紀錄：** 都沒帶 email 或 mailto；沒換 User-Agent；沒用無頭瀏覽器。Wiley、Sage、T&F 出版社頁回 403，未繞過。韓國教育部 보도자료 curl 連線中斷（rc=35，共 10 次），列表以 WebFetch 讀取（模型轉述，只作線索）。行政院公報開放資料仍回 HTTP 521。
> - **結果：2 則，都是國際研究（書目型）。** D20261124-01 European Journal of Education 70956（A，T-TEA）、D20261124-02 Journal of Educational Computing Research 1504306（B，S-LRN）。國際政策 0 則；臺灣 0 則。
>   - 知識庫：KB-2026-0621、0622（候選 W2026-11-20-A11、A12）。
>   - 第二輪：隔離子代理對照 Crossref 紀錄；EJED 需修改（範圍說明註明國別見篇名、書目行補 ISSN），JECR 通過（書目行補文章號）。同一模型，非獨立審閱。
> - **GitHub 寫入：** 本日 00:24Z 起 git 推送回 403（讀取正常）；本紀錄先在本機提交，待權限恢復後推送。
> - **11-23 管理者提供全文的判讀（補記）：** Computers and Education Open `10.1016/j.caeo.2026.100436`（pre-proof，無上線日）樣本為職前教師 49.16%、在職教師 29.46%、大學教師 21.38%，在職中小學教師未過半，不發；Studies in Educational Evaluation `10.1016/j.stueduc.2026.101705`（Available online 21 November 2026）為評量架構的系統性回顧式合成，未限定學段，不發。管理者「確認，照建議」。PDF 存私人 repo。

## 國際

### 研究查詢

| 來源 | 查詢 | 狀態 | 結果 |
|---|---|---|---|
| Crossref | from／until-created 11-23～11-24，六組關鍵詞，rows=60 | 200 | 669／2624／987／967／2043／1313 |
| Crossref（proceedings-article） | 同日期 | 200 | 204／257／27／230／322／349，無合格項目 |
| Crossref（監測期刊 ISSN，J01–J53，6 批） | 帶與不帶 AI 詞 | 200 | 不帶 208 筆、帶 AI 詞 39 筆 |
| 教學代理人 | Crossref（11-16 起）、OpenAlex（11-16 起）、arXiv | 200 | 無新合格項目 |
| arXiv | API（索引只到 11-19）；cs.CY、cs.HC /new（11-23 批） | 200 | 無 K-12 正式論文 |
| alphaXiv | discover_papers，11-16 後 | 成功 | 8 筆皆預印本，不收 |

**收錄（書目型；首發日依 Crossref published-online，出版社頁讀取失敗）：**
- **D20261124-01** European Journal of Education `10.1111/ejed.70956`（J49）〈K‐12 Teachers' Intelligent‐TPACK in Urban and Rural Contexts: Understanding the AI Divide in AI‐Enhanced Rural Education in China〉：Wiley 403 驗證頁；Crossref published-online 2026-11-23；Crossref 摘要為 81 名鄉村與 102 名城市 K-12 教師的智慧 TPACK 比較與 AI 落差混合方法研究；A（T-TEA）。
- **D20261124-02** Journal of Educational Computing Research `10.1177/07356331261504306`（J36）〈Performance, Perceptions and Productive Behaviors in Generative AI-Supported Personalized Game-Based Cybersecurity Learning: A Sustained Motivation-Enhanced Learning Framework〉：Sage 403；Crossref published-online 2026-11-23；Crossref 摘要為藝術取向中學資安課程的生成式 AI 個人化回饋準實驗；B（S-LRN）；介入成效不寫入。

**待補與觀察：**
- Journal of the Learning Sciences `10.1080/10508406.2026.2750127`（J16）〈Balancing scaffolding and agency: how AI story suggestions shape children's writing processes and narrative development〉：Crossref published-online 2026-11-23，但 Crossref 無摘要、OpenAlex 404、T&F 403；對象學段不明，明日回查。
- IEEE TLT `10.1109/tlt.2026.3756500`（LLM 擔任蘇格拉底式家教）：無摘要，篇名看為模型評測，暫判不明。
- TKL `10.1007/s10758-026-10055-y`（12 歲單一受試者可行性測試，AI 為後端分析）：C 或弱 B，不收。
- 理論、概念或回顧文：feduc 2009337、educsci 2006、RER 1478081、TKL 10049、Discover Education 02446，不發。
- 高教或職前：educsci 1998、1997、2008、2007；bs 2225；feduc 1950935、2015782、2002658、1969237；JECR 1508423。
- 清單外觀察（不收）：ICFRA 2026（10.62792）、EDAI26（10.46793）、ACM ICPS 10.1145/3856886.*、HAYEF 26074、IJESSR 9607、MTI 10120126 等；arXiv 2611.27533（巴基斯坦 13 名跨機構教師，預印本）。
- 回查：arXiv 2611.21306 仍只有 v1，WiPSCE 2026 論文集未上線。

### 政策查詢

| 來源 | 狀態 | 結果 |
|---|---|---|
| GOV.UK DfE | 200 | 6 則（教育大臣訪華、ITT handbook、ITT criteria 等），全文無 AI，C |
| GOV.UK Ofqual、Ofsted | 200 | 應考調整統計預告、Area SEND 架構，C |
| GOV.UK 全站 AI × education | 200 | DSIT Digital Inclusion Innovation Fund 評估（成人，AI 僅一小部分）等，C |
| DfE 諮詢網站 | 200 | 與昨天相同 |
| Federal Register | 200 | ED 無新件；11-24 期 API 尚未建索引，public inspection 126 件無 ED、無 AI 教育 |
| MEXT | 200 | 與昨天相同（11-21～11-23 為週末與勤労感謝の日）；mext_00753 文字版未上傳；指引頁仍為 Ver.2.0 |
| 中國教育部 | 200 | 最新文件新出現美育名師工作室通知、義務教育優質均衡縣認定結果，無 AI，C |
| 香港政府新聞公報 | 200 | 11-23 全日、11-24 上午無 AI 教育 |
| 韓國教育部 | curl 讀取失敗；WebFetch 列表 | 9095 國家獎學金、9096 教育 ODA 學術會議、9097 學生健康促進學校，依標題判 C；9094（大入虛偽報名舉報中心）原頁仍未讀到 |
| KICE | 200 | 5102250〈정부지원사업 최종보고회 개최〉（11-24，11-25 成果報告會預告，8 項中 3 項與 AI 有關）：會議預告，C；研究板仍為 3948 |
| KERIS | 200 | 44043 在野教育科技合作協約、44045 教育行政資料分析競賽得獎，AI 只在談話中，C |
| UNESCO、Eurydice | 200 | 無 AI 教育新項目 |

- **觀察：** KICE 成果報告會（11-25）中〈수업 및 평가를 위한 생성형 AI 활용 가이드라인 교과별 사례 개발〉等 3 份報告若上傳研究板，再判首發日與範圍。
- **E5a：** 11-17～11-24 未見漏收；韓國教育部只能對照 WebFetch 列表標題，記「搜尋未見」。

## 臺灣

| 來源 | 狀態 | 新筆數（11-23 08:23 後） | AI 命中 |
|---|---|---|---|
| 教育部即時新聞 RSS | 200 | 4 | 樂齡數位學習（55 歲以上）、赴美 ACTFL 推廣華語（AI 為展館主題詞）、U-start（大專創業），皆不收；身障甄試無 AI |
| 資科司、國教署、師培藝教司、國科會 | 200 | 0 | — |
| 學特司 RSS | 200 | 1（身障甄試，重複） | 0 |
| 行政院公報開放資料 | **521**（讀取失敗） | 無法確認 | 11-23、11-24 兩期未查 |
| 行政院本院新聞 RSS | 200 | 3（產業金融座談、十大傑出青年、台美醫療） | C |
| 數位部 | 200 | 1（資安國際報導） | C |

- **E5a：** 11-17～11-24 RSS 項目未漏收；公報 11-23、11-24 兩期未查。
- **資訊月教育部專場論壇（11-14）：** 仍無新聞稿。

## 需要管理者處理

- **GitHub 寫入權限：** 本 session git 推送回 403；請重新連結 GitHub（claude.ai/connect-github）並確認 Claude GitHub App 仍安裝在兩個 repo。
- **行政院公報開放資料：** 連續兩天 HTTP 521；明日仍失敗則改列瀏覽器清單。
- **觀察：** MEXT mext_00753；KICE 11-25 報告會的生成式 AI 指引各科案例報告；arXiv 2611.21306。

## 請管理者用瀏覽器處理（2026-11-24）

| 序 | 項目 | 要什麼 | 期限 |
|---|---|---|---|
| 1 | https://doi.org/10.1111/ejed.70956 （J49；D20261124-01 書目型） | Wiley 文章頁摘要截圖或全文 PDF（可升作者摘要型） | 11-30 |
| 2 | https://doi.org/10.1177/07356331261504306 （J36；D20261124-02 書目型） | Sage 文章頁摘要截圖或全文 PDF（可升作者摘要型；看樣本人數與國別） | 11-30 |
| 3 | https://doi.org/10.1080/10508406.2026.2750127 （J16；AI 故事建議與兒童寫作；無摘要） | T&F 文章頁 Published online 日期與摘要截圖（確認對象學段） | 11-30 |
