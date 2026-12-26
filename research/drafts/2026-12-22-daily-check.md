# 每日短訊查核紀錄：2026-12-22（3 則，含補登 2 則）

> 每日短訊例行作業，由排程觸發，在每日短訊專用 session 執行。今天週二，候選池沿用 `2026-12-18_2026-12-24.json`。
> - **檢索：** 三個子代理分頭執行（國際研究、國際政策、臺灣中央來源），判讀由本 session 複核。每個來源原則上只查一次，例外見下。
> - **查詢時間：** 2026-12-22T00:23Z–00:45Z（UTC）。
> - **請求紀錄：**
>   - 都沒帶 email 或 mailto，沒換 User-Agent，沒用無頭瀏覽器。
>   - Wiley、MDPI、T&F、EJEM 回 403；Federal Register 2026-26013 raw_text 回機器人驗證頁；都未繞過（FR 改讀官方 public-inspection PDF 一次）。
>   - 例外：UNESCO newsroom 與一篇單篇第 1 次 rc=52（空回應），各重試一次取得 200。KICE 研究板交辦網址錯誤，改用 `resrchBoard/list.do?cate=0&m=030109&s=kice` 重讀一次。GOV.UK 另加 12-21 全日時間篩選與 E5a 全文搜尋。本 session 補讀 Crossref works 2 筆（一筆 429 後間隔重試）。
> - **結果：國際 1 則，臺灣 0 則。**
> - **GitHub：** 本 session 的 git 推送仍回 403；依管理者 12-05 指示，經管理者帳號的 Composio GitHub 連線提交、開 PR 與合併。

## 國際

### 研究查詢

| 組 | 查詢 | HTTP | 筆數 |
|---|---|---|---|
| Crossref journal-article | created 12-21～12-22，六組關鍵詞，每組讀前 60 筆 | 200 | 5649／1151／830／906／1307／4151 |
| Crossref proceedings-article | 同上 | 200 | 253／107／100／105／113／345 |
| Crossref 監測 ISSN J01–J53（6 批） | 不帶／帶 AI 詞 | 200 | 2／5／2／43／4／190；1／1／1／4／1／10 |
| 教學代理人 Crossref／OpenAlex／arXiv | 12-15 起 | 200 | 無新合格項目 |
| arXiv API 四組、cs.CY／cs.HC /new | 12-15～12-22 | 200 | 12-21 批次已篩；12-22 批次查詢時（00:26Z）尚未公告 |

- **發布：** D20261222-01 Education Sciences（J47）`10.3390/educsci16122190`（見下）。
- **J06 JCAL `10.1002/jcal.70402`**（126 名數學教師的 AI 素養，收斂式混合方法；Crossref published-online 2026-12-20；作者在土耳其）：A。Wiley 403，Crossref 摘要未寫教師學段。比照 BJET `70105`（12-18）先例，學段不明不發，列瀏覽器清單。
- **J29 Frontiers in Education `10.3389/feduc.2026.1983568`**（馬來西亞 398 名中小學教師的學校 AI 領導與準備度量表 Rasch 分析；Published 2026-12-21）：可判 A、k12。但正式刊出的正文 4.2 節仍留有「the earlier eight-school description and the precise sampling frame must be reconciled against recruitment records before submission」等投稿前待辦文字，品質有疑，列管理者決定。
- **清單外、列管理者決定（見下）：** International e-Journal of Educational Studies `10.31458/iejes.1854569`、Educação Matemática em Revista – RS `10.37001/emr-rs-v.4-n.27-2026.5049`、arXiv 2612.30589、JNLL `10.54536/jnll.v4i2.9335`、Scripta Neophilologica Posnaniensia `10.14746/snp.2026.26.04`。
- **Hold：** Journal of Educational Research `10.1080/00220671.2026.2779773`（資優小學生 STEAM-AI；T&F 403，Crossref 與 OpenAlex 無摘要，比照 ILE 先例列瀏覽器清單）；ILLT `10.1080/17501229.2026.2780762`（無摘要，學段不明）。
- **不收：** npj Science of Learning `s41539-026-00478-8`（回顧，納入研究近四分之三在高教）；EJEM `eujem.9.4.233`（敘事回顧）；Language Teaching 評論回應文；arXiv 2612.29754（工作坊提案）、2612.31081（師生未與 AI 互動，偏 C）、2612.30135、2612.29485（AI 為方法，C）、2612.30522、2612.29483；RSIS／IJRISS、EWA、BLBS（依先例或品質疑點）；師培、大學或成人對象多筆；書目資料不足者數筆。
- **回查：** Computers & Education `105827`（Crossref 12-21 重新寄存，仍無線上日期與摘要）、ILE `2779343`（OpenAlex 摘要不變，維持等瀏覽器截圖）、SSRN `7829961`、BJET `70105`（摘要未寫學段；作者在日本）、JCAL `70399`：都沒有實質變化。

### 政策查詢

| 來源 | HTTP | 列表最新 | 新項目 |
|---|---|---|---|
| GOV.UK DfE／Ofqual／Ofsted、全站 12-21 全日 | 200 | 12-21 | DfE 5、Ofqual 3（諮詢加參照碼）；全站 AI 標題 1（UKHSA，C）；0 命中 |
| DfE 諮詢網站 | 200 | 無變動 | 0 |
| Federal Register、public inspection 12-21 | 200 | ED 2 份（Education Evidence Hubs、eZ-Audit），全文無 AI | 0；12-22 尚未上架 |
| MEXT RSS、報道発表 | 200 | 12-21 | 7，0 命中（見下） |
| 中教審 002／004／101／129、總會、chukyo3 | 200 | 無變動 | 0；第 146 回（12-24）仍只有開催案內 |
| 中國教育部、中國政府網 | 200 | 12-18／12-15 | 0 |
| 香港新聞公報 | 200 | 12-21 全日 32 則、12-22 讀取時 1 則 | 0 |
| 韓國教育部 보도자료 | 200 | 12-22（108144） | 6，0 命中；〈학교 생성형 AI 활용 가이드〉未見 |
| KICE、KERIS | 200 | 12-18／12-09 | 0 |
| UNESCO newsroom | 200（重試） | 12-21 | 8，0 命中 |
| Eurydice | 200 | 12-18 | 0 |

- **MEXT 教科用図書検定調査審議会総括部会第 5 回配付資料**（12-21）：教科書檢定改善；資料 3 提到高中專門教科「情報」新設「データサイエンス、AI」領域，明寫引述 2026-10-05 中教審〈審議まとめ〉，屬轉載；資料 4-6 為日本私立中學高等學校聯合會意見書，含 AI 一段。不發。
- **韓國 108139** 學校暴力處理制度改善（深偽只是例示，C）；**108141** 大學 AI 基本教育成果分享會（higher_ed，不進每日短訊）。
- **UNESCO〈Salamanca launches MIL City initiative …〉**（12-21）：城市層級媒體與資訊素養，對象為全體市民，C。
- **E5a：** 12-15～12-22 未漏收。GOV.UK 新時間戳都是舊件改版（Ofsted 年報、V Level 諮詢、VTQ 指引、FE ITE）。

## 臺灣

| 來源 | 狀態 | 新筆數（12-21 08:24 後） | AI 命中 |
|---|---|---|---|
| 教育部即時新聞 RSS（含資科司同則） | 200 | 3 | 2，C（見下） |
| 國教署、師培藝教司、學特司 | 200 | 0（國教署 1 則與教育部 RSS 重複） | — |
| 行政院公報開放資料 | 200（恢復） | 115-12-21 期；12-19、12-20 確認未出刊 | 教育部與國教署 2 筆，無 AI |
| 行政院本院新聞 | 200 | 2 | 1，C |
| 國科會、數位部 | 200 | 0 | — |

- **教育部〈新工程教育計畫成果亮眼〉**（12-21）：大學工程教育，higher_ed，C。
- **教育部〈公費學人俱樂部促進官研對話〉**（12-21）：主權 AI 與產業人才，adult，C。
- **行政院〈主持中央廉政委員會 卓揆：廉能治理導入AI科技〉**（12-21）：政府治理，C。
- **公報 115-12-21 期：** 國教署 170271 國中生涯發展與技藝教育經費作業原則修正、國防部與教育部 170275 軍事學校學籍規則修正，都沒有 AI。
- **E5a：** 12-15～12-22 未漏收（公報 115-12-15 期已於 12-16 解析）。教育部〈從素養扎根到與AI共學〉（12-15）判不發，今日屆滿 7 天。

## 發布

- **D20261222-01** Education Sciences（J47）〈CRAFT: A Proposed Conceptual Framework for Using and Checking AI, with Steps for Putting AI Literacy into Practice〉（KB-2026-0709，候選 W2026-12-18-A23）：A（T-BAS、T-PD），k12，書目型。MDPI 403，首發日依 Crossref published-online 2026-12-21；快照存 Crossref 摘要第 2、5、6 句；工作坊前後自評變化屬介入成效，不寫入。
- **第二輪：** 隔離子代理逐句對照 Crossref 紀錄，通過；依建議把分類理由改為「每一循環都納入證據檢核」以貼近原文。同一模型，非獨立審閱。

## 需要管理者處理

- **12-21 待確認：** 文獻 session 轉知的回顧類學段定義（納入研究須過半以中小學為情境才算 K-12），請在本 session 直接確認後記入查核紀錄。
- **本日新列：**
  - Frontiers in Education（J29）`10.3389/feduc.2026.1983568`：監測清單內，可判 A、k12，但正文留有投稿前待辦文字。建議暫不收，期限 12-28。
  - International e-Journal of Educational Studies `10.31458/iejes.1854569`（清單外；30 名土耳其國中數學教師參加五天生成式 AI 培訓後的訪談，12-21）：A、k12，頁面有摘要，可作者摘要型。建議收，期限 12-28。
  - Educação Matemática em Revista – RS `10.37001/emr-rs-v.4-n.27-2026.5049`（清單外，巴西數學教育學會；四年級學生配對與 AI 代理人互動的比例推理，12 份紀錄，12-21）：B、k12，頁面葡文摘要可作者摘要型。建議收，期限 12-28。
  - arXiv 2612.30589（瑞士 10–14 歲與 16–20 歲參與者的社群推薦演算法素養工作坊，CHI '27；12-21 首次列入）：社群演算法素養是否屬 AI 素養無先例，年齡跨到 20 歲、非學校情境。建議暫不收，期限 12-28。
  - JNLL `10.54536/jnll.v4i2.9335`（菲律賓 35 名公立中學語文教師 AI 素養，12-21）：出版者品質無法核實，建議不收。
  - Scripta Neophilologica Posnaniensia `10.14746/snp.2026.26.04`：中小學生只占 38%，建議不以 k12 收。
- **前日未決：** 英國 PISA 2025 英格蘭第 2 冊、Hope for Britain（期限 12-24）。
- **請轉告編輯 session：** 丹麥 UVM 讀取網址改為 /aktuelt/nyheder；arXiv 以公告日為首發日寫入 research-tools-guide.md 3.4；KICE 研究板讀取網址為 `resrchBoard/list.do?cate=0&m=030109&s=kice`。
- **GitHub 權限：** 本 session 推送仍回 403，請管理者重新連結 GitHub（https://claude.ai/connect-github ）。

## 請管理者用瀏覽器處理（2026-12-22）

| 序 | 項目 | 要什麼 | 期限 |
|---|---|---|---|
| 1 | https://doi.org/10.1111/bjet.70105 （J04；12-18 列） | Wiley 文章頁摘要截圖，用來判學段與國別 | 12-23 |
| 2 | https://doi.org/10.1002/jcal.70402 （J06；本期新列） | Wiley 文章頁或全文方法節，確認數學教師學段，可發書目型 | 12-27 |
| 3 | https://doi.org/10.1177/17577438261515464 （D20261220-06 書目型；12-20 列） | SAGE 文章頁摘要截圖，可升為作者摘要型 | 12-23 |
| 4 | https://doi.org/10.2139/ssrn.7829961 （12-19 列） | SSRN 頁的 Posted 日期與是否有更早版本 | 12-23 |
| 5 | https://doi.org/10.1080/00220671.2026.2779773 （本期新列） | T&F 文章頁摘要截圖，用來判讀 | 12-27 |
| 6 | https://doi.org/10.3390/educsci16122190 （D20261222-01 書目型；本期新列） | MDPI 文章頁摘要與 Published 日期截圖，可升為作者摘要型 | 12-28 |
| 7 | https://doi.org/10.1080/10494820.2026.2779343 （J40；12-20 列） | T&F 文章頁摘要截圖或全文 PDF | 12-25 |
| 8 | https://doi.org/10.1016/j.compedu.2026.105827 （J01；12-20 列） | ScienceDirect 的 Available online 日期與摘要截圖 | 12-26 |
| 9 | https://doi.org/10.1002/jcal.70399 （D20261219-02 書目型；12-19 列） | Wiley 文章頁摘要截圖，可升為作者摘要型 | 12-25 |
| 10 | https://doi.org/10.33225/jbse/26.25.1087 （D20261221-02 書目型；12-21 列） | 文章頁摘要截圖，可升為作者摘要型 | 12-26 |
| 11 | https://doi.org/10.58421/gehu.v5i6.1616 （D20261221-03 書目型；12-21 列） | 文章頁摘要截圖，可升為作者摘要型 | 12-27 |
| 12 | https://doi.org/10.58421/gehu.v5i6.2196 （D20261207-03；12-21 列） | 全文 PDF，核對方法節樣本 | 週報出刊前 |
| 13 | https://unesdoc.unesco.org/ark:/48223/pf0000400075 與 pf0000399997 （12-19 列） | 文件上網日期與內容 | 12-25 |
| 14 | 週四政策列表 11 站（12-18 列，網址見 2026-12-18-daily-check） | 12-10 以後與中小學 AI 相關的新項目 | 12-24 |
| 15 | https://doi.org/10.3390/bs16122419 （D20261218-02 書目型；12-18 列） | MDPI 文章頁摘要與 Published 日期截圖 | 12-24 |

- 已過期移除：TATE `10.1016/j.tate.2026.105955`（期限 12-21），轉週報或月報背景。

## 補登與管理者決定（2026-12-22）

- **管理者決定：** 2026-12-22 在每日短訊 session 回覆「Ok」，同意照建議處理：IEJES、EMR-RS 收；Frontiers in Education `feduc.2026.1983568`、arXiv 2612.30589、JNLL `jnll.v4i2.9335`、Scripta Neophilologica Posnaniensia `snp.2026.26.04` 不收；並確認下列回顧類學段定義。
- **補登 2 則**（KB-2026-0710、0711，候選 W2026-12-18-A24、A25；issues.json 加 revised_on，corrections.json 加 daily-2026-12-22-r1）：
  - D20261222-02 International e-Journal of Educational Studies〈Mathematics Education in Digital Transformation: The Use of Generative Artificial Intelligence Tools by Mathematics Teachers〉（A，作者摘要型；DergiPark 頁 200，Publication Date 2026-12-21；土耳其 30 名國中數學教師完成五天生成式 AI 培訓後的質性個案研究）
  - D20261222-03 Educação Matemática em Revista – RS〈Raciocínio proporcional mediado por Inteligência Artificial: estudo com estudantes dos anos iniciais〉（B，作者摘要型；SBEM-RS 文章頁 200，Publicado 2026-12-21；摘要依葡文原文，英文 Crossref 版輔助理解）
- **第二輪：** 隔離子代理逐句對照原文，兩則都需小修：02 範圍說明刪去原文沒有的「未做前後測」並註明土耳其 middle school 為 5–8 年級，分類理由改為「看法、挑戰與建議」；03 中文譯名改為「國小學生」（四年級不屬前段），摘要刪去無據的「書面」「解題」並補上代理人維持探究姿態的前半句，出版者改寫為頁面所載 SBEM-RS。同一模型，非獨立審閱。
- **回顧類學段定義（管理者 2026-12-22 在本 session 確認；文獻 session 12-21 轉知）：** 回顧類論文要記為中小學（k12），納入研究須過半以中小學為情境，即以中小學生、中小學課綱或中小學教材為對象，不限於學生樣本；以師培、職前或在職教師為對象的研究不算。D20261221-04（Sosyal Bilimler ve Eğitim Dergisi `10.53047/josse.143`）的核對結果：以中小學生為樣本 17/38（44.7%），依中小學情境計 24/38（63%），依此定義過半，維持 k12（12-21 已加註學段組成，見 2026-12-21-daily-check「更正」節）。這條定義寫入 research/ai-literacy-scope-criteria.md 屬規則文件變更，不在每日短訊 PR 範圍，請管理者轉告編輯 session。
