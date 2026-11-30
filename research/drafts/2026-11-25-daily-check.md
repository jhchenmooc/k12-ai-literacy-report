# 每日短訊查核紀錄：2026-11-25（1 則）

> 每日短訊例行作業，由排程觸發，在每日短訊專用 session 執行。今天週三，候選池沿用 2026-11-20_2026-11-26。
> - **檢索：** 三個子代理分頭執行（國際研究、國際政策、臺灣中央來源）；判讀由本 session 複核。只查一次。
> - **查詢時間：** 2026-11-25T00:23Z–00:40Z（UTC）。
> - **請求紀錄：** 都沒帶 email 或 mailto；沒換 User-Agent；沒用無頭瀏覽器。T&F 出版社頁回 403，未繞過。韓國教育部 보도자료 curl 第 4 次成功（前 3 次 rc=35）；9101 附件 hwpx 5 次皆 rc=35。行政院公報開放資料恢復 200。
> - **結果：1 則，國際研究。** D20261125-01 Discover Education 02451（作者摘要型，A，T-TEA、T-PD）。國際政策 0 則；臺灣 0 則。
>   - 知識庫：KB-2026-0623（候選 W2026-11-20-A13）。
>   - 第二輪：隔離子代理逐句對照出版社頁，判定需修改（書目行補齊 8 位作者與 3 個單位、分類理由刪去帶成效含意的用詞），已修正。同一模型，非獨立審閱。
> - **GitHub 寫入：** 2026-11-24 起 git 推送回 403；本分支接在本機未推送的 claude/daily-2026-11-24 之後建立（KB 編號接續 0621、0622），待權限恢復後依序推送。

## 國際

### 研究查詢

| 來源 | 查詢 | 狀態 | 結果 |
|---|---|---|---|
| Crossref | from／until-created 11-24～11-25，六組關鍵詞，rows=60 | 200 | 651／2610／826／1059／2260／1184 |
| Crossref（proceedings-article） | 同日期 | 200 | 220／275／61／329／371／257，無合格項目 |
| Crossref（監測期刊 ISSN，J01–J53，6 批） | 帶與不帶 AI 詞 | 200 | 不帶 230 筆、帶 AI 詞 26 筆 |
| 教學代理人 | Crossref、OpenAlex（11-17 起）、arXiv | 200 | 無新合格項目 |
| arXiv | API（索引只到 11-19）；cs.CY、cs.HC /new（11-24 批） | 200 | 無 K-12 正式論文 |
| alphaXiv | discover_papers，11-17 後 | 成功 | 8 筆皆預印本，不收 |

**收錄：**
- **D20261125-01** Discover Education `10.1007/s44217-026-02451-4`（J32）〈An AI-supported chatbot model integrating adaptive TPACK and ecopedagogical reflection in green energy science education〉：Springer 頁 200，citation_online_date 2026/11/24；53 名國中自然科教師與 64 名八年級學生的教育設計研究（有限實施）；摘要第 1、3、4 句，成效與評估結果不寫入；A（T-TEA、T-PD）。

**待補與觀察：**
- Journal of the Learning Sciences `10.1080/10508406.2026.2750127`（J16）：OpenAlex 已有摘要（19 名 8–14 歲多語兒童、兩個四天寫作工作坊的探索性比較個案），但 Crossref 無摘要、T&F 403；書目型無 Crossref 摘要句可作快照，今日不發，維持瀏覽器清單。
- Interactive Learning Environments `10.1080/10494820.2026.2755543`（J40）〈Cognitive engagement of early childhood learners with AI avatars as learning companions in the metaverse: an ICAP-Based analysis〉：Crossref published-online 11-24，無摘要、T&F 403、OpenAlex 404；幼兒年齡不明，列瀏覽器清單。
- 清單外觀察（不收，要收需管理者定單篇例外）：Disciplinary and Interdisciplinary Science Education Research `10.1186/s43031-026-00181-z`（高中生 AI 社會性科學議題課程，11-24）；Journal of Learning for Development `10.56059/6h7avv84`（K-12 教師 AI 整合準備度，11-23）；Leadership and Policy in Schools `10.1080/15700763.2026.2764319`（阿聯學校領導與 AI，無摘要）。
- arXiv 2611.28861（10 名家長對生成式 AI 的看法與中介，預印本）：日後正式發表再追蹤。
- 不收：職前或高教（TKL 10064、feduc 2016883、TOCE 3864450、tate 105932、educsci 2014、IJETHE 00643、JDLTE 2715659 與 2761261、ssaho 104075）；C 或非 AI（feduc 2016555 模型基準、1972479、TOCE 3862762、compedu 105806、105805、feduc 1949241、1995134、LMT 2767217 不明）；回顧或理論（feduc 1948156、1988899、1998715、educsci 2013）；LNNS 依不收出處排除。
- 回查：IEEE TLT 3756500 仍無摘要；arXiv 2611.21306 WiPSCE 論文集未上線。

### 政策查詢

| 來源 | 狀態 | 結果 |
|---|---|---|
| GOV.UK DfE | 200 | 22 件；post-16 L2/L3 資格諮詢其餘三批（construction、engineering and manufacturing、sport and leisure，11-24 首發）：AI 為職業資格科目內容的一小部分，比照 11-18 判 C，轉月報背景；Post-16 pathways implementation plan 更新（AI 1 處，非新首發），C |
| GOV.UK Ofqual、Ofsted | 200 | 獨立學校督導統計，C |
| GOV.UK 全站 AI × education | 200 | Ofcom 兒少保護守則修正草案附件、IPO、MHRA、CMA 等，C |
| Federal Register | 200 | 11-24 期 122 件無 ED × AI；public inspection ED 1 件（IDEA Part C 資料蒐集），C |
| MEXT | 200 | 11-24 大臣記者会見録 mext_00754（關鍵詞無 AI）、會議預告，C；mext_00753 文字版仍未上傳；指引頁仍為 Ver.2.0 |
| 中國教育部 | 200 | 與昨天相同 |
| 香港政府新聞公報 | 200 | 11-24 全日無 AI 教育 |
| 韓國教育部 | 200（第 4 次） | 9094 大入虛偽報名舉報中心原頁讀到，無 AI，C；9101、9102 考場防弊，C；9103 AI 部트캠프 學生交流（大學生），C |
| KICE | 200 | 5102255〈중학교 교과별 디지털 도구 활용 방안 제시（연구리포트 16호）〉：5 科數位工具，AI 只占一小部分，C，列月報背景；研究板仍為 3948 |
| KERIS、Eurydice | 200 | 無新項目 |
| UNESCO newsroom | 200 | 印尼青年內容創作者 AI 工作坊等活動報導，對象非學校，C |

- **E5a：** 11-18～11-25 未見漏收；韓國教育部今日以 curl 讀列表第 1–3 頁（9074–9103）對照，11-23、11-24 記「搜尋未見」的部分已補對照。

## 臺灣

| 來源 | 狀態 | 新筆數（11-24 08:23 後） | AI 命中 |
|---|---|---|---|
| 教育部即時新聞 RSS | 200 | 2 | 〈AI生成影像真假難辨─教育部教案引導學生掌握查證原則〉（11-24）：內容屬 A，但對象為大專校院教師，不收，列月報；女培營 Podcast 無 AI |
| 資科司、國教署、國科會、師培藝教司、學特司 | 200 | 0 | — |
| 行政院公報開放資料 | 200（恢復） | 115-11-23、115-11-24 兩期 | 皆無教育部或國教署項目 |
| 行政院本院新聞 RSS | 200 | 1（八里參拜，AI 新基地為產業開發） | C |
| 數位部 | 200 | 1（總統盃黑客松） | C |

- **E5a：** 11-18～11-25 未漏收；11-24 記「未查」的公報兩期已補查，無教育部或國教署項目。
- **資訊月教育部專場論壇（11-14）：** 仍無新聞稿。

## 需要管理者處理

- **GitHub 寫入權限：** 本 session git 推送回 403；請重新連結 GitHub。
- **單篇例外待定（如要收）：** Disciplinary and Interdisciplinary Science Education Research 00181（高中生 AI 社會性科學議題課程）。
- **觀察：** KICE 11-25 報告會報告上傳；MEXT mext_00753；arXiv 2611.21306、2611.28861。

## 請管理者用瀏覽器處理（2026-11-25）

| 序 | 項目 | 要什麼 | 期限 |
|---|---|---|---|
| 1 | https://doi.org/10.1111/ejed.70956 （J49；D20261124-01 書目型；11-24 列） | Wiley 文章頁摘要截圖或全文 PDF（可升作者摘要型） | 11-30 |
| 2 | https://doi.org/10.1177/07356331261504306 （J36；D20261124-02 書目型；11-24 列） | Sage 文章頁摘要截圖或全文 PDF（可升作者摘要型） | 11-30 |
| 3 | https://doi.org/10.1080/10508406.2026.2750127 （J16；AI 故事建議與兒童寫作；11-24 列） | T&F 文章頁 Published online 日期與摘要截圖（可發作者摘要型） | 11-30 |
| 4 | https://doi.org/10.1080/10494820.2026.2755543 （J40；元宇宙中幼兒與 AI 虛擬角色；本期新列） | T&F 文章頁 Published online 日期與摘要截圖（確認幼兒年齡是否為 3–6 歲） | 12-01 |
