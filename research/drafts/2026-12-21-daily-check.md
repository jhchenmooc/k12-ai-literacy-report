# 每日短訊查核紀錄：2026-12-21（4 則，管理者決定後發布）

> 每日短訊例行作業，由排程觸發，在每日短訊專用 session 執行。今天週一，候選池沿用 `2026-12-18_2026-12-24.json`。
> - **檢索：** 三個子代理分頭執行（國際研究、國際政策、臺灣中央來源），判讀由本 session 複核。每個來源原則上只查一次，例外見下。
> - **查詢時間：** 2026-12-21T00:24Z–00:40Z（UTC）。
> - **請求紀錄：**
>   - 都沒帶 email 或 mailto，沒換 User-Agent，沒用無頭瀏覽器。
>   - JBSE、awej.org、Wiley 回 403；journal-gehu.com 回機器人驗證等待頁；都未繞過。Crossref 有數次 429，間隔後重試取得 200。
>   - 例外：韓國教育部站內搜尋第 1 次 rc=35，第 2 次 200。KICE 研究板第一次網址錯誤（回「找不到頁面」），改用既有網址重讀一次。MEXT 新着為找 RSS 連結讀了 HTML、rss.html、index.rdf 三次。行政院公報開放資料回 521，今天只讀一次。
> - **結果（例行檢索）：國際 0 則，臺灣 0 則。** 今日研究候選都是監測清單外的出處，依規則先列管理者決定（見「需要管理者處理」）；管理者決定後另發 4 則，見文末「管理者決定後發布」。
> - **GitHub：** 本 session 的 git 推送仍回 403；依管理者 12-05 指示，經管理者帳號的 Composio GitHub 連線提交、開 PR 與合併。

## 國際

### 研究查詢

| 組 | 查詢 | HTTP | 筆數 |
|---|---|---|---|
| Crossref journal-article | created 12-20～12-21，六組關鍵詞，每組讀前 60 筆 | 200 | 1021／283／216／225／406／1116 |
| Crossref proceedings-article | 同上 | 200（一組先 429，重試後 200） | 23／7／9／6／7／48 |
| Crossref 監測 ISSN J01–J53（6 批） | 不帶／帶 AI 詞 | 200（三批先 429，重試後 200） | 2／1／2／13／1／37；0／0／1／0／0／2 |
| 教學代理人 Crossref／OpenAlex／arXiv | 12-14 起 | 200 | 無合格項目 |
| arXiv API 四組、cs.CY／cs.HC /new | 12-14～12-21 | 200 | 新批次查詢時（00:30Z）尚未公告；12-18 批次無晚到 cross-list；arXiv 2612.27941（以 LLM 生成量表回應教結構方程模型）C |

- 監測 ISSN 命中都與中小學 AI 無關（JLA `10.18608/jla.2026.9823` 人工與 GPT 質性編碼比較，C）。
- **清單外、列管理者決定（見下）：** JEEE `10.1108/jeee-09-2026-1122`、JBSE `10.33225/jbse/26.25.1087`、GEHU `10.58421/gehu.v5i6.1616`、IJESA `10.59992/ijesa.2026.v5n12p8`、JOSSE `10.53047/josse.143`、AWEJ `10.24093/awej/vs.12`、Academos `10.65921/wvdgf815`。
- **清單外、建議不收：** Children & Society `10.1111/chso.70144`（兒童權利與 AI 治理政策評論，不涉教育）；Cognizance `10.47760/cognizance.2026.v06i12.016`（學段不明、上線日為未來日期）；ISE `10.58777/ise.v4i2.737`（大學生撰寫的文獻回顧）；Zenodo `10.5281/zenodo.25382142`（未經審查）；Language Teaching Research `10.1177/13621688261509643`（學段不明，可能為大學）；其他概念文或跨學段回顧。
- **不收：** RREM `10.66388/rrem/18.4/87`（摘要未提 AI，C）；e-GiGi `10.35790/xrjpfs98`（學生未與 AI 互動，C）；JBSE `26.25.1070`（職前教師，teacher_ed）；大學、成人、師培對象與首發日超過 7 天者多筆。
- **回查：**
  - JEEE `jeee-09-2026-1122`：Crossref published-online 2026-12-21 生效，有 Emerald 寄存摘要（伊朗小學生）。
  - CHB Reports `10.1016/j.chbr.2026.101555`：OpenAlex 列出 SSRN 預印本 `10.2139/ssrn.7197187`（Crossref created 2026-07-28），已過 7 天，不收；自瀏覽器清單撤下（比照 101552）。
  - Computers & Education `10.1016/j.compedu.2026.105827`：Crossref 仍無線上日期與摘要，維持瀏覽器清單。
  - ILE `10.1080/10494820.2026.2779343`：Crossref 仍無摘要；OpenAlex 新增摘要（印尼東爪哇與東努沙登加拉兩所公立高中生物課，AI 支援的 eXeLearning 混合式媒材，質性個案）。依此可判 B（S-LRN）、k12；但摘要只見於 OpenAlex，以往書目型都依出版者存入 Crossref 的摘要，無先例，列管理者決定。
  - SSRN `10.2139/ssrn.7829961`：無變化。

### 政策查詢

| 來源 | HTTP | 列表最新 | 新項目 |
|---|---|---|---|
| GOV.UK DfE／Ofqual／Ofsted | 200 | 12-18 | 0 |
| GOV.UK 全站 AI 搜尋 | 200 | 12-21 | 2，都是 C（軍事 AI 投資、宗教社群安全） |
| DfE 諮詢網站 | 200 | 無變動 | 0 |
| Federal Register、public inspection | 200 | ED 只有已處理的 Upward Bound；12-21 public inspection 尚未上架 | 0 |
| MEXT RSS、報道発表 | 200 | 12-18 | 0；12-18 大臣會見文字版仍未上網 |
| 中教審 002／004／101／129、總會、chukyo3 | 200 | 無變動 | 0；第 146 回（12-24）只有開催案內 |
| 中國教育部、中國政府網 | 200 | 12-18／12-15 | 0 |
| 香港新聞公報 | 200 | 12-20 全日 8 則、12-21 讀取時 1 則 | 0（無 AI） |
| 韓國教育部 보도자료 | 200 | 12-17（108116） | 0；站內搜尋（第 2 次 200）未見〈학교 생성형 AI 활용 가이드〉 |
| KICE、KERIS | 200 | 12-18／12-09 | 0 |
| UNESCO newsroom | 200 | 12-20 | 1，C（薩摩亞藝文教育） |
| Eurydice | 200 | 12-18 | 0 |

- **E5a：** 12-14～12-21 未漏收。GOV.UK 兩筆 12-17 時間戳記經 change_history 核對都是改版（DfE 國定課程諮詢加手語版連結，原件已於 D20261201-05 發；Ofqual 行動計畫 2024 首發，無 AI）。

## 臺灣

| 來源 | 狀態 | 新筆數（12-20 08:23 後） | AI 命中 |
|---|---|---|---|
| 教育部即時新聞 RSS（含師培藝教司同則） | 200 | 1 | 0 |
| 國教署、資科司、學特司 | 200 | 0 | — |
| 行政院公報開放資料 | **521**（連續第二天） | 無法確認 | 無法確認 |
| 行政院本院新聞、國科會、數位部 | 200 | 0 | — |

- **教育部〈教育家人物典範 桃園國小校長楊雅真〉**（12-20 08:25）：全文無 AI 字樣，C。
- **E5a：** 12-14～12-21 每日來源未漏收；公報 12-19、12-20 是否出刊及 115-12-21 期待確認。

## 已刊項目查核

- **D20261207-03（GEHU `10.58421/gehu.v5i6.2196`）：** 編輯 session 12-21 告知，撰寫週報時發現全文方法節寫「283 名各級教師的問卷調查」，與摘要「42 名小學教師、授業研究」不一致。本 session 重讀：Crossref 寄存摘要仍寫 42 名東爪哇小學教師，已刊摘要與摘要原文一致；出版社頁與 PDF 今天都回機器人驗證等待頁，未繞過，全文無法自行核對。待管理者提供全文 PDF 後判斷是否更正（加 revised_on 與 corrections.json）。
- **Asia Pacific Journal of Education `10.1080/02188791.2026.2769043`**（11-26，臺灣 EFL 教師）：12-03 列為線索，摘要未寫學段未發；已過 7 天，轉週報或月報。

## 需要管理者處理

- **本日新列（都是清單外，請決定）：**
  - JEEE `10.1108/jeee-09-2026-1122`（Emerald；伊朗一所小學教育綜合體，以基礎 AI 素養課程為鷹架培養創業心態，混合方法準實驗，12-21）：A（S-BAS）、k12。Emerald 頁未讀，只能書目型；建議收，期限 12-28。
  - Journal of Baltic Science Education `10.33225/jbse/26.25.1087`（土耳其三年級 44 名學生，ChatGPT 與 Tinkercad 整合 STEM 幾何課，準實驗，12-19）：B（S-LRN）、k12。出版社頁 403，只能書目型；建議收，期限 12-26。
  - Journal of General Education and Humanities `10.58421/gehu.v5i6.1616`（25 名職業高中教師的生成式 AI 評量編製培訓評鑑，12-20）：A（T-PD、T-TEA）、k12。依 11-02 逐篇判斷；出版社頁為等待頁，只能書目型；建議比照單篇例外收，期限 12-27。
  - Sosyal Bilimler ve Eğitim Dergisi `10.53047/josse.143`（社會科教育 AI 研究系統性回顧 38 篇，K-12 社會科與社會科師培，12-19）：A、k12 為主但含師培。頁面讀到摘要，可作者摘要型；建議收，期限 12-26。
  - International Journal of Educational Sciences and Arts `10.59992/ijesa.2026.v5n12p8`（阿曼南沙爾奇亞省 300 名教師的 AI 應用專業能力問卷，12-20）：A、k12。出版者品質無法核實；建議不收，若收僅書目型，期限 12-27。
  - Arab World English Journal `10.24093/awej/vs.12`（以近側發展區提示 ChatGPT 為越南三年級 EFL 口說產生 120 份鷹架腳本的評析，12-21）：B／C 邊界、無人類受試；建議暫不收，期限 12-28。
  - Academos Journal `10.65921/wvdgf815`（斯里蘭卡 85 名 A/L 學生使用 ChatGPT 與 YouTube 自學，12-15）：新刊、品質無法核實；建議不收，期限 12-22。
  - ILE `10.1080/10494820.2026.2779343`：是否可依 OpenAlex 摘要發書目型（無先例）；建議仍等瀏覽器截圖，期限 12-25。
  - D20261207-03 GEHU 摘要與全文不一致：請提供全文 PDF（存私人 repo），以決定更正、撤回或維持並註明。
- **前日未決：**
  - 英國 PISA 2025 英格蘭第 2 冊、Hope for Britain（期限 12-24）。
  - 12-16 列，期限 12-22：教育部〈從素養扎根到與AI共學〉判不發。
  - Convergências、PsyCraft、IJSIS 建議不收（12-20 列）。
- **請轉告編輯 session：** 丹麥 UVM 讀取網址改為 /aktuelt/nyheder；arXiv 以公告日為首發日（管理者 12-19 決定）寫入 research/research-tools-guide.md 3.4；GEHU D20261207-03 目前處理狀態如上。
- **GitHub 權限：** 本 session 推送仍回 403，請管理者重新連結 GitHub（https://claude.ai/connect-github ）。

## 請管理者用瀏覽器處理（2026-12-21）

| 序 | 項目 | 要什麼 | 期限 |
|---|---|---|---|
| 1 | https://doi.org/10.58421/gehu.v5i6.2196 （D20261207-03；本期新列） | 全文 PDF，核對方法節樣本 | 週報出刊前 |
| 2 | https://doi.org/10.33225/jbse/26.25.1087 （本期新列，若決定收） | 文章頁摘要與發表日期截圖，可升為作者摘要型 | 12-26 |
| 3 | https://doi.org/10.1080/10494820.2026.2779343 （J40；12-20 列） | T&F 文章頁摘要截圖或全文 PDF | 12-25 |
| 4 | https://doi.org/10.1016/j.compedu.2026.105827 （J01；12-20 列） | ScienceDirect 的 Available online 日期與摘要截圖 | 12-26 |
| 5 | https://doi.org/10.1002/jcal.70399 （J06；D20261219-02 書目型；12-19 列） | Wiley 文章頁摘要截圖，可升為作者摘要型 | 12-25 |
| 6 | https://doi.org/10.2139/ssrn.7829961 （12-19 列） | SSRN 頁的 Posted 日期與是否有更早版本 | 12-23 |
| 7 | https://unesdoc.unesco.org/ark:/48223/pf0000400075 與 pf0000399997 （12-19 列） | 文件上網日期與內容 | 12-25 |
| 8 | 週四政策列表 11 站（12-18 列，網址見 2026-12-18-daily-check） | 12-10 以後與中小學 AI 相關的新項目 | 12-24 |
| 9 | https://doi.org/10.3390/bs16122419 （J52；D20261218-02 書目型；12-18 列） | MDPI 文章頁摘要與 Published 日期截圖 | 12-24 |
| 10 | https://doi.org/10.1111/bjet.70105 （J04；12-18 列） | Wiley 文章頁摘要截圖，用來判學段與國別 | 12-23 |
| 11 | https://doi.org/10.1177/17577438261515464 （D20261220-06 書目型；12-20 列） | SAGE 文章頁摘要截圖，可升為作者摘要型 | 12-23 |
| 12 | https://doi.org/10.1016/j.tate.2026.105955 （J20；12-15 列） | ScienceDirect 的 Available online 日期與摘要截圖 | 12-21（今日到期） |

- 撤下：CHB Reports `10.1016/j.chbr.2026.101555`（有 2026-07 SSRN 預印本，已過 7 天）。

## 管理者決定後發布（2026-12-21）

- **管理者決定：** 2026-12-21 在每日短訊 session 回覆「照建議發」（JEEE、JBSE、GEHU 1616、JOSSE 收；IJESA、AWEJ、Academos 不收；ILE 2779343 等瀏覽器截圖）。
- **發布 4 則**（KB-2026-0705～0708，候選 W2026-12-18-A19～A22；本期新建頁面）：
  - D20261221-01 Journal of Entrepreneurship in Emerging Economies〈Teaching artificial intelligence to inspire entrepreneurship …〉（A，書目型；首發日依 Crossref published-online 2026-12-21，Emerald 頁未讀；成效不寫入）
  - D20261221-02 Journal of Baltic Science Education〈GENERATIVE AI AND 3D MODELLING-BASED STEM EDUCATION …〉（B，書目型；出版社頁 403，首發日依 Crossref published-online 2026-12-19；成效不寫入）
  - D20261221-03 Journal of General Education and Humanities〈Evaluating Generative AI Training to Strengthen Vocational High School Teachers’ Competence in Assessment Development〉（A，書目型；出版社頁為機器人驗證等待頁，首發日依 Crossref published-online 2026-12-20；成效不寫入）
  - D20261221-04 Sosyal Bilimler ve Eğitim Dergisi〈Artificial Intelligence in Social Studies Education: A Systematic Review〉（A，作者摘要型；文章頁 200，Published 2026-12-19）
- **首發日：** 皆在本期前 7 天內（12-19～12-21）。
- **第二輪：** 隔離子代理逐句對照原文，同一模型，非獨立審閱。四則都需小修：01 中文譯名改為「教授人工智慧」以免歧義，快照補摘要第 5、6 句，範圍說明刪去「同儕審查」與快照外的國別，分類理由改對應 S-BAS「理解AI運作原理與限制」；02 快照補摘要第 3 句，範圍說明刪去「同儕審查」，分類理由不寫學生本人操作 ChatGPT；03 中文譯名照原題改為「旨在強化」，快照補摘要第 5 句，範圍說明改為「摘要未述對照組與國別」；04 摘要補「輔以引文與人工檢索」並貼近原文語氣，書目行補第二作者單位，範圍說明註明接受日依文章頁（Crossref 為 12-05）。
- **不收：** IJESA `10.59992/ijesa.2026.v5n12p8`、AWEJ `10.24093/awej/vs.12`、Academos `10.65921/wvdgf815`（管理者決定）。
- **瀏覽器清單：** JBSE 1087（序 2）已列；另加 https://doi.org/10.58421/gehu.v5i6.1616 （D20261221-03 書目型）文章頁摘要截圖，可升為作者摘要型，期限 12-27。

## 更正（2026-12-21，管理者決定後）

- **對象：** D20261221-04 Sosyal Bilimler ve Eğitim Dergisi `10.53047/josse.143`（系統性回顧）。
- **起因：** 文獻 session 轉知管理者要求核對：回顧要過半是中小學研究才算 K-12。
- **查核：** 讀期刊 CDN 全文 PDF 一次（200，28 頁）。Results〈Distribution by Target Group and Educational Level〉（PDF 第 308 頁）原文："Research conducted with middle school students constitutes the largest group (f = 9), followed by research focusing on high school students (f = 8) and on pre-service teachers (f = 8)."；附表逐篇學段：以中小學生為樣本 17 篇（44.7%，未過半），加上以中小學為情境的概念文、課綱分析與 AI 生成教案分析（第 3、5、10、14、20、27、35 篇）共 24 篇（63%，過半）；師培約 9–10 篇；作者指出小學階段沒有實證研究。
- **管理者決定：** 2026-12-21 在每日短訊 session 回覆「維持並加註」。
- **舊說法：** 範圍說明只寫「系統性回顧 38 篇英文期刊論文，涵蓋 K-12 社會科教育與社會科師資培育」。
- **新說法：** 補註依全文附表：以中小學生為樣本的實證研究 17 篇（國中 9、高中 8），以職前教師等師培對象為樣本者約 10 篇，其餘為概念文、課綱分析與 AI 生成教案分析等；作者指出小學階段沒有實證研究。
- **紀錄：** claims 與候選池 W2026-12-18-A22 的範圍說明同步更新；issues.json 加 revised_on 2026-12-21；corrections.json 加 daily-2026-12-21-r1。摘要、快照與分類不變。
