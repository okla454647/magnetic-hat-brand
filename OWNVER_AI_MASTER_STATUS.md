# OWNVER｜AI 接手總表：專案內容、完成狀態與待辦

文件日期：2026-12-02（台灣時間）

> 儲存庫用途更新：依使用者本次指示，將本總表加入現有 `okla454647/magnetic-hat-brand`。目前只新增交接文件，尚未把完整最新 Sites 程式同步到此 repo；其餘既有程式仍可能是舊帽飾版本。本文禁止事項是「用舊程式覆蓋正式站」，不是禁止沿用這個 repo。接手 AI 必須先取得完整交接 ZIP 並核對正式 Sites 最新來源，再安全同步程式；不可因文件已加入就認為整個 repo 已更新或已部署。  
用途：交給另一個 GPT 帳號、Codex、其他 AI 或工程師，單讀此文件即可理解專案方向、版本、已知成果及下一步。實際修改仍須取得完整程式包與服務授權。  
狀態基準：2026-12-02 交接包及當日已記錄的正式服務查核；不是持續即時監控。接手者必須先比較遠端有無更新。

## 1. 三句話先理解現況

1. OWNVER 正從磁吸帽飾站改為輕奢飾品選品站，必須沿用原網站、Supabase、會員、歷史訂單、金物流及售後，不另建一套。
2. 飾品前後台及後端已有大量實作，部分後端已套正式 Supabase；新版前台最新保存為 Sites v83，尚未正式發布。另有本機折扣矩陣續作，未套正式後端。**不可將「已有程式／資料庫函式」稱作「已可營運」。**
3. 23項本機測試及乾淨安裝建置通過，但原34項端到端驗收、真實商品／政策、新帳號控制權與正式改版發布仍未完成。不得讓使用者代做未完成的程式開發。

## 2. 專案識別、來源與版本

|項目|值／狀態|
|---|---|
|品牌|OWNVER — Own Every Version.|
|正式網址|https://ownver.com|
|原 Sites 名稱|ownver-brand|
|Sites project ID|appgprj_6a94f75774688191907e954b94734367|
|正式 Supabase|ylcqqffykeicqqdcrgvk|
|Google Cloud|ownver|
|品牌信箱|ownverlab@outlook.com|
|官方 LINE|@279jtcpc；沿用既有設定，非本次重新建立|
|正式前台最後確認|v81；2026-12-02查到其既有 deployment 記錄。接手重新核對正在執行版本及網址，不憑此文件假定永遠沒變|
|最新 Sites 保存|v83，commit c712b6ab7d1d08c183616687d5fdfa9808af4a88；無部署紀錄。v82亦僅保存|
|v83 version ID|appgprj_6a94f75774688191907e954b94734367~appgver_4709b47980ac8191a33221f55e2ba7f6|
|折扣矩陣本機提交|11d41ca；不在v83內、未套正式DB、未發布|
|完整程式交接包來源提交|3e987793115bca84b71b4c41db55515f7238d934；含後續文件、可攜建置及更新dist，不等於正式部署|
|完整程式包|OWNVER_COMPLETE_CODEX_HANDOVER.zip，約43MB；本文件為另加的總覽，不假稱原ZIP已包含此新文件|
|程式包 SHA-256|d378021f1f931e89c20e22d075f68e6f4afe21e8b96e81720e29e85650769ca3|
|禁止使用的來源|okla454647/magnetic-hat-brand 是舊帽飾程式，曾連不同Supabase，不可覆蓋現行站|
|營業開關最後紀錄|catalog_ready=false、checkout_ready=false、storefront_enabled=false；接手重查，驗收前不開|
|商品／政策最後紀錄|正式上架飾品0、受保護示意草稿1、已保存飾品政策版本0；不可販售示意商品|

來源優先順序：使用者後續明確新決議 ＞ requirements/OWNVER_2026-12-01_續作交接(1).md 的營運決議 ＞ 舊改版交接未變更需求。完成狀態則以最新可核實的程式、正式定義與測試紀錄為準，不用12月1日舊待辦否定12月2日已做成果。遇到新衝突記錄差異，不猜測。

## 3. 不得改錯的產品與營運規則

|主題|接手必須遵守|
|---|---|
|定位|輕奢飾品成品選品；非自行設計、DIY、客製、開模或孤品尋寶。不能虛構材質、產地、手作或獨家|
|初期商品|耳環、手鍊、項鍊；暫不賣戒指。目標約40–50款，不設數量上限；沒有真實資料先用明確示意且不上架的草稿|
|銷售策略|初期全預購；既有現貨、混合訂單機制保留供未來，不刪除，也不擅自作為目前主要宣傳|
|價格方向|最新文件暫定：日常耳環690–990、手鍊890–1,290、項鍊990–1,490；婚禮耳環1,290–1,990、項鍊1,690–2,990、套組2,490–3,990（TWD）。不是自動改SKU售價授權；舊「全部1500以上」不再適用|
|交期與贈品|舊可調預設：預購付款後5–8週、現貨1–3工作天、混合到齊合寄、每預購件神秘禮1份。這些舊值須公開展示與實際設定一致，退款取消同步調整|
|採購|已付款需求彙整；商家自行去供應平台採購，系統只記錄與分配，不向供應商自動下單|
|搭配組|獨立商品、價格和庫存；共用合照與YouTube，自動推薦同組其他在售品；不足2件在售時隱藏，不建立組合庫存|
|佣金確認|實際收貨滿30天，成熟後次月10日撥款；不可拿出貨日當收貨日，不能把等待期寫成30天無條件退貨|
|佣金基礎|折後有效商品金額，不含運費；每單一位推廣者、明確合作碼優先、否則最後有效推薦；防自薦，退款與爭議暫停／沖銷|
|比例未定案|舊預設KOL20%、聯盟15%、買家折100可調。後來建議KOL25%／聯盟20%起、最高35%、買家95折，未完整定案，不擅自啟用|
|優惠舊預設|首購100、回購150、好友首購100、推薦成功給200券；推薦券90天、門檻1500、每單一張，回購券60天。推薦10人是10張200券，不是一次折2000|
|疊加|舊預設首購+KOL／聯盟可並用，首購+好友不可；其他組合依後台完整矩陣，不只做畫面開關，quote/保留/付款核銷須一致|
|追蹤／撥款|舊可調預設推薦30天、最低結算500、人工匯款。未匯款不得記已支付；收款身份首次結算前驗證|
|養護|全站服務開關，保護液未完成實體安全／效果驗證前保持關閉，不宣稱永久不褪色、防水或不過敏|
|問卷／投票|僅付款成功頁，皆可略過，每有效訂單一次；題目版本化，候選4–6、最多選2為可調預設，不放首頁公開投票|
|通知|交易和行銷分開；Google登入／購買不得自動勾行銷。新品通知需明確同意、可退訂、防重複，沿用既有寄信系統|
|後台|單一原後台九區：總覽、商品、訂單、行銷、投票問卷、顧客、數據、網站內容、系統設定；訂單只四主要頁籤：待訂貨／訂貨中／待出貨／全部|
|商品上架|單頁整合各色照片/配戴照、材質尺寸、場景、搭配組/影片、平台供應商成本價格庫存；採購資訊私有，不留進貨連結|
|取消開發|商品複製、自動草稿、圖片拖曳、多圖批傳、供應商建議、上次平台帶入、個別養護勾選、冷門/缺貨警示；不要重新加入|
|不新增|點數、等級、簽到、錢包、多層分潤、AI推薦、自動銀行匯款、採購平台串接、獨立客服或供應商後台|
|財務口徑|貢獻利潤不是會計淨利；未知成本費用不能當0，歷史成本不能用當前成本回填；退款期間與成交期間分開|
|全球化|目前繁中/TWD/台灣；保留語言、市場定價、幣別、稅費、金物流及聯盟擴充，不直接啟用海外、不自動翻譯整站|

免運門檻最後舊設定299為未重新確認值；CVS已實作按折後商品及飾品全站門檻計算，宅配仍沿用配送方式設定。接手不要無說明改成單一規則。

## 4. 狀態用語

- **正式後端已套、未完整驗收**：正式DB或Edge確有修改，不表示完整前後台已成功。
- **程式已寫／已保存、未發布**：在本機或v83；正式顧客未必看得到。
- **隔離測試通過**：PGlite、mock或browser-memory資料；不是正式交易或真實服務驗收。
- **部分完成／待開發**：AI仍要寫程式或修整合，不應改列使用者本人工作。
- **待本人／外部驗收**：確實需登入、授權、實體商品、實際付款寄件或法律事實。

沒有足夠證據的功能一律未驗證；不編造整體完成百分比。

## 5. 功能完成與待辦總表

|ID／模組|已完成／已存在的具體成果|實際狀態|待完成與驗收標準|
|---|---|---|---|
|F01 原站保留|定位原Sites、正式Supabase，歷史會員/訂單及金物流程式保留|既有基礎；非全回歸驗收|比較最新遠端；核對歷史訂單與舊付款入口仍正常|
|F02 前台飾品視覺|首頁、商品/場景、輪播、YouTube及飾品詳頁相關程式|已寫／v83未發布|逐區手機桌機驗收，後台真實儲存後前台更新，不用示意資料上架|
|F03 商品上架後台|商品/顏色規格/材質/場景/私有採購資訊及全站設定架構|已實作基礎；整合待驗收|單頁欄位、各色圖價庫存、批次上下架/庫存/標籤、預覽及成功失敗提示|
|F04 編號與歷史|沿用design_code、序列及訂單商品快照|須核對正式機制與UI全鏈路|自動唯一、刪除不回收；列表/購物車/訂單/信件一致，修改商品不改歷史|
|F05 搭配組|共用圖/影片、同組推薦、會員已購搭配推薦|領域測試通過；實際管理回寫未全驗|三品共組、下架同步、低於2在售隱藏；顏色與勾選加購正確|
|F06 會員與Google|沿用Auth/Google，訪客結帳，帶入/保存profile、收藏與會員中心|程式與mock測試通過；Google真登入未完整驗|首次Google只保證其提供姓名Email，電話地址由顧客確認後存站內；下次帶入。跨登入購物車不失、不強制會員|
|F07 可信報價|沿用discount_plan，修優惠碼變數歧義、折抵至少留TWD1、服務端重算|正式後端已套；本機案例通過|報價/建立/付款金額一致，商品變更、零元/上限、訪客Email及自薦、併發驗收|
|F08 原子結帳|報價/庫存保留/優惠券/首購/推薦/訂單快照同交易；完整冪等請求；通知與付款前金額同步|正式後端已整合；前台v83未發布|隔離完整schema重送、取消、逾時、雙裝置、付款attempt開始後釋放規則|
|F09 完整折扣矩陣|ownver_discount_stack_matrix.sql、quote/wrapper及管理畫面續作|僅本機11d41ca；兩PGlite模式與完整23測試通過|先比對正式，矩陣/私有helper/quote/wrapper成套部署；不能只發布UI或單一SQL|
|F10 優惠券與好友推薦|會員券錢包、推薦碼/歸屬、保留/核銷、退款恢復與已用失效優惠核對記錄、回購單次有效使用|正式後端部分整合；前端v83|過期/退款來源/重發/併發，優惠券核銷與正式金流一致；不改已付款總額或自動追款|
|F11 藍新付款|checkout v12→prepare_catalog_payment；notify v9→confirm_catalog_payment；保留簽章、舊單fallback與ENV相容|Edge已部署；無真扣款驗收|真實跳轉/取消/逾期/成功回呼重送/金額商店比對；return不能作唯一成功證據|
|F12 訂單採購|已付款需求、採購批次、到貨分配、庫存/退款處理及四頁籤基礎|已實作；隔離模型/SQL案例通過|部分瑕疵/取消/樣品、FIFO、50需求60合格→10現貨、重複確認/併發；真實後台刷新保存|
|F13 物流|既有map v5、admin v3及/store-return代理，門市回傳安全驗證|既有Edge；模擬測試通過|四家僅已開通者選店回寫、建立寄件單/標籤/追蹤/批次，實際寄出與建單分開；先確認費用|
|F14 顧客訂單查詢|沿用會員／安全查單及付款結果頁，保留token保護|程式存在；完整回歸未驗|跨帳號拒絕、猜號無個資、token不入分析/日誌、付款和製作出貨狀態如實|
|F15 KOL/聯盟|原角色/邀請/申請/合作碼與歸屬；portal相容、私有收款資料、owner管理、付款前結算review|正式後端已套；前端未正式發布|條款版本、申請開關、身份核對、自己的報表隔離、改比例不改歷史|
|F16 佣金/退款|實收貨獨立等待30天、台北時區次月10日；保留退款不明分攤hold、人工支付/調整|正式後端已修；跨月/年/閏年本機測試通過|部分退款、已付後沖銷、負數、併發review/確認、實體收貨與人工匯款紀錄驗收|
|F17 購後問卷投票|沿用已部署RPC；期限/草稿不關舊期/隔離匿名繞過；前端可略過、版本化、多選|後端已修；隔離測試通過；前台未發布|已付本人/token、退款/過期/重送、題目切版、選項/比例，取消選項依最新方向處理|
|F18 候選轉商品|建立唯一未上架受保護草稿並保存關聯|後端已套；隔離測試通過|後台打開同一草稿、真實商品補齊後發布；不自動上架占位圖|
|F19 新品通知|明確另行同意、驗證訂閱、選中候選、上架才有資格；newsletter v3重用queue/退訂/retry/idempotency|已部署程式；模擬通過；未寄真信|寄件網域/額度、重上架去重、下架/退訂/無投票/無同意排除；單封測試獲准後執行|
|F20 收藏與推薦|會員收藏RPC、自己的收藏、已購同組未購推薦、auth切換舊回應防護|RPC基礎與前端已接；未完整真帳號驗收|下架隱藏、取消/再收藏、會員隔離、數量/狀態回讀；不重做複雜會員|
|F21 財務/成本|私有成交成本快照、未知費用明示、費用確認、退款保留成本；財務/退款期間/成本核對RPC存在|正式後端已套並只讀核對；金額/owner本機測試通過|核對一般模式最新definition、UI期間退款/實收含運/商品營收、成本證據與多幣成本，真實持久化回讀|
|F22 來源統計|匿名browser/day、UTM/單場景/來源快照、partner/friend優先、unknown不冒充direct|後端及埋點已實作；隔離去重/權限測試通過|完整漏斗、訪客分母、同意/隱私、來源歸屬手算，無分母不得顯示假轉換率|
|F23 商品表現|有engagement與銷量/成本基礎，商品排行需求已保留|部分完成；仍屬AI開發|補商品管理內瀏覽/收藏/銷量/營收/轉換/退款排行、日期/新舊類型及批次表現，勿重複庫存頁|
|F24 網站內容/九區後台|單一九區導航，研究/財務/費用/合作夥伴工具整合原頁|程式已整合；部分browser-memory驗收|首頁圖文輪播/場景/KOL/FAQ/公告等逐項真DB保存、排序/上下架、前台同步與手機操作|
|F25 客服售後|沿用照片附件、案件編號、主旨、Reply-To及品牌信箱原表單，飾品footer可開啟|程式重用；局部畫面測試|附件可讀、回信到顧客、只一封通知、案件編號顧客可保存；換帳後寄件權限驗收|
|F26 政策養護|版本化政策/後台及飾品terms程式；養護開關保留|程式部分完成；正式政策版本最後0|真實商家資訊、預購取消/延遲/退款/配送/隱私/材質保養；法律核對，無資料不編造|
|F27 SEO/GEO|飾品商品/場景路由、canonical/OG/Product/Offer、gated sitemap、舊頁301/410、私頁noindex；Google驗證檔保留|程式與本機runtime通過；未正式切換|Rich Results線上、Google/Bing權限、Sitemap擷取恢復、公開真商品可索引、不公開查單token|
|F28 安全|公開settings明確allowlist、檢查表RLS、私有schema對匿名/會員無USAGE、owner守衛、輸入/簽章測試|有安全修正；完整審計未完成|逐RPC SECURITY DEFINER/ACL/search_path、Auth洩漏密碼保護設定、濫用/流量、權限/恢復/最新漏洞查核|
|F29 PayPal|規格要求保留既有設定，沒有足夠最新端點驗收證據|未驗證|先查實際來源/商戶/市場，再決定需補哪部分；不得以需求文字宣稱可收款|
|F30 接管與建置|完整ZIP、AGENTS、環境名稱範本、Cloudflare範例、CI檢查、乾淨安裝測試|準備完成；未轉權／未獨立部署|新帳號服務授權、本人private GitHub、新託管/原Sites控制及回滾驗收，不提前切DNS|
|F31 備份/回復|程式與before-definition快照存在|不是完整資料備份|確認DB/Auth/Storage/roles備份與恢復；敏感備份分開加密，不放GPT/程式庫|

## 6. 接手 AI 優先待辦（按順序完成，不重做上表成果）

|優先|工作|具體完成判定|
|---|---|---|
|P0|確認權限與來源差異|比較Sites版本、Git、本機未部署提交、正式migration與函式定義；完成可恢復備份方案；不以舊repo取代|
|P1|完成折扣矩陣部署前驗收|核對11d41ca成套相依，完整schema隔離測試報價/券保留/付款/取消/退款/重送及併發；再有選擇套正式|
|P2|補商品表現與後台持久化|F23完整開發；F03/F05/F12/F24等實際保存→刷新→前台讀取，非mock假成功|
|P3|完成跨系統端到端|訪客/Google/會員/夥伴/管理員，結帳到付款回呼、查單、訂貨到貨、物流/通知、退款與佣金一條線；保護歷史|
|P4|政策／SEO／內容收尾|可做的程式、規則與標記先完成；真正商家與材質事實由本人確認。公開商品/政策與sitemap一致|
|P5|安全、備份與發布回滾|完整ACL/私有資料/Token/回呼審核，回滾版本和資料庫相容性驗收，確認新帳號能維護|
|P6|本人最後營業驗收後發布|真實資料齊備、經授權測付款/物流/信件，記錄結果；先發布已驗收版本，才明確切換飾品開關|

任何一步缺服務登入，可繼續無權限依賴的本機工作；不能以「需要本人」掩蓋未寫完程式。不得為了測試擅自建立假已付款正式訂單或開付費環境。

## 7. 原34項驗收追蹤表

以下每項「完整端到端」均尚未總驗收簽核；列出的本機結果只是局部證據。

|#|必須驗收的情境|已有證據／仍缺|
|---|---|---|
|1|三商品共搭配組，自動共用影片並互推|領域模型測試；缺真後台/前台回讀|
|2|搭配商品下架，推薦同步移除|領域模型；缺持久化實測|
|3|切顏色圖片/價格/庫存一致|有規格架構；缺完整操作|
|4|批次上下架、庫存、標籤|有基礎；缺真儲存全流程|
|5|現貨優先且缺量轉預購|保留機制與模型；初期公開全預購，仍驗後端|
|6|混合單快照正確|本機SQL案例；缺全schema端到端|
|7|預購數=神秘禮數|本機規則；缺退款/出貨實際清單|
|8|多單採購需求彙整|本機採購SQL；缺管理員操作回讀|
|9|確認採購不重複需求|本機情境；缺併發與真持久化|
|10|部分到貨/瑕疵|本機情境；缺後台操作驗收|
|11|50預購、60合格→50分配+10現貨|需精確案例及併發驗收，不以通用模型替代|
|12|到齊自動待出貨|有分配流程；缺全鏈路|
|13|純現貨無神秘禮提示|需UI與清單核對|
|14|批次物流、實際出貨及Email|模擬簽章/通知測試；缺授權外部驗收|
|15|訂單號/電話/Email後台查歷史|保留後台；缺完整回歸|
|16|改價/下架/轉現貨不改舊單|快照基礎與成本不變測試；缺全場景|
|17|KOL/聯盟唯一碼與連結|有歸屬程式；缺登入及管理全流程|
|18|首購+合作碼按矩陣計價|最新矩陣本機通過；正式未套|
|19|每單單一歸屬|本機歸屬案例；缺併發/跨入口|
|20|折後商品佣金正確|本機案例通過；缺正式端到端|
|21|修改比例不改歷史佣金|快照機制；仍需實際管理操作|
|22|取消/部分退調整庫存優惠佣金|本機退款/reward測試；缺真回呼及全流程|
|23|好友有效首購發推薦券|本機基礎/整合；缺完整會員操作|
|24|多券選擇與防重用|本機保留/退款/冪等測試；正式矩陣未套|
|25|付後問卷投票可略過且每單一次|RPC/UI與本機案例；缺真付款結果頁|
|26|公開API無供應商成本|私有schema/allowlist測試；缺完整端點審核|
|27|合作夥伴不可見他人/買家資料|owner/partner隔離測試；缺真身份全端點|
|28|原金物流會員Google客服無回歸|保留程式；缺完整外部回歸|
|29|手機/桌機購物流程|局部390px/桌機fixture；缺真登入與完整購物|
|30|帽飾歷史保留、前台正式轉型|未發布飾品；帽飾退出尚待開關/網址驗收|
|31|首頁輪播/場景/KOL由後台管理|有UI/架構；缺所有真儲存回讀|
|32|核心數據不重複歸屬|財務/來源本機測試；商品排行未完成|
|33|付款回調/到貨重送/同時下單冪等|有局部本機案例；缺完整schema併發壓測|
|34|所有啟用功能真實驗收、非展示|尚未達成；未驗收功能保持關閉|

## 8. 程式與資料庫導航（不用舊對話也能找）

|範圍|主要位置|
|---|---|
|前台|index.html、jewelry-view.js、jewelry-commerce.js、jewelry-commerce.css、jewelry.css、jewelry-domain.js|
|會員/結帳|checkout-auth.js、checkout-store.js、jewelry-checkout-rewards.js、jewelry-checkout-retry.js、jewelry-member-library.js、jewelry-member-rewards.js、jewelry-member-partner.js|
|原後台與九區|admin.html、admin.js、jewelry-admin-navigation.js、jewelry-admin.js、catalog-admin.js|
|採購訂單物流|jewelry-procurement-admin.js、jewelry-orders-admin.js、order-admin.js、logistics-admin.js、shipping-admin.js|
|行銷/折扣|jewelry-partners-admin.js、jewelry-discount-rules-admin.js、jewelry-reward-adjustments-admin.js|
|研究/內容/財務|jewelry-research-deployed-admin.js、jewelry-postpurchase.js、jewelry-policy-admin.js、jewelry-financial-admin.js、jewelry-order-costs-admin.js、jewelry-analytics.js|
|售後|jewelry-support.js、jewelry-support.css與既有support-upload Edge|
|Worker|worker/runtime.mjs；建置dist/server/index.js，動態SEO/媒體/選店POST代理，不能只作靜態站部署|
|SQL|supabase/；含舊草稿與已套新版本，禁止整目錄重跑|
|Edge|supabase/functions/；正式版本先查再改|
|主要資料表|既有ownver_products/variants/collections/product_media/orders/order_items/order_events/order_notifications/order_logistics/customers/coupons/shipping_methods/brand_content/polls/poll_options/poll_votes/feedback/product_engagement/marketing_subscribers/subscription_consents/email_jobs/email_verifications|
|私有域|jewelry_internal（採購/成本/券/推薦/問卷/佣金等）、payment_internal；禁止為消除Advisor提示而開放匿名權限|
|報表正式定義|tests/transfer-report-definitions-20261202.json：ownver_jewelry_financial_report、ownver_jewelry_refund_period_report、ownver_reconcile_jewelry_order_cost|
|後端盤點|TRANSFER_BACKEND_INVENTORY.json：Edge版本、hash與migration記錄；部分早期targeted SQL未登記命名migration，須比對pg_get_functiondef|
|矩陣相依|supabase/ownver_discount_stack_matrix.sql、ownver_checkout_quote.sql、ownver_checkout_discounts_integration.sql；不能單獨套wrapper|
|測試與交接|tests/、TRANSFER_TEST_RESULTS.md、OWNVER_JEWELRY_DEVELOPMENT.md、AGENTS.md、CONTROL_TRANSFER.md、requirements/|

2026-12-02查核Edge：checkout v12、notify v9、return v6、logistics-map v5、logistics-admin v3、send-notification v14、dispatch-notifications v1、newsletter v3、support-upload v10、feedback v2、release-assets v3、media-cleanup v2。ACTIVE只代表部署狀態，不能代替實際收款/寄件/郵件驗收。

成本相關另核對 jewelry_internal.capture_cost_estimates、capture_jewelry_item_cost 已存在；不要因舊文件漏寫就重建成本快照/成本核對/退款報表系統。

## 9. 已實際通過的測試與限制

- Node v24.22.3；npm test **23/23通過**，包括兩個in-memory PGlite PostgreSQL模式。最新矩陣已納入此次完整測試，不再沿用「只前一版23項通過」的舊說法。
- 乾淨目錄解壓、npm ci --ignore-scripts下載鎖定依賴、完整23測試、build:portable、release-checks再次通過，非依賴原node_modules假裝乾淨建置。
- 建置63文字路由、16素材映射；語法、source/dist一致、QA排除、Google驗證檔、私頁noindex、JSON-LD解析通過。
- 測試涵蓋付款加解密/簽章與拒絕竄改、物流簽章/商店/期限/承運商驗證、quote/優惠券/退款、採購佣金、成本與來源、候選/退訂/寄送重試等模擬。
- 局部browser-memory：桌機結帳攔截、客服案件號、390px客服無橫向溢出；成本1,880−300−55−80−20=1,425及合作折扣percent/5儲存回讀。**以上不是正式DB實際寫入證據。**
- ZIP完整性通過；321追蹤檔常見憑證模式與service-role JWT解碼檢查0筆。不含.git、node_modules、正式Secrets或客戶資料匯出；不是完整個資/圖片EXIF/歷史審計。
- npm audit --offline回報0，但不是最新線上漏洞庫驗收；CI檔已準備未實際GitHub跑，無自動部署或Secrets。
- 尚未通過：新帳號獨立控制、完整schema端到端與併發、正式商品/政策、Google真登入、真付款退款、實際付費物流、郵件送達、Rich Results及搜尋後台、備份恢復與替代託管。

本機命令（不要把SQL檔貼正式SQL Editor）：

```sh
npm ci --ignore-scripts
npm test
npm run build:portable
node tests/release-checks.mjs
```

在有Git的工作目錄另執行 `node tests/handover-scan.mjs`。新環境第一次需要套件下載網路；Wrangler範例不等於已驗收部署。

## 10. 重大安全與恢復紀錄

1. 曾發生測試SQL誤入正式環境事件；已隔離9筆synthetic訂單，停用相關分配/通知。商品001重建為未上架示意草稿，**不是原商品完整恢復**。不能在交接時隱瞞或宣稱正式資料從未受影響。
2. 此後狀態修改測試只准本機PGlite；不假改正式paid、不自動扣款退款、付費寄件、銀行付款或大量寄信。不能把before-definition當完整DB備份。
3. 匿名/會員不得讀供應商、成本或合作夥伴收款資料；不能僅靠UI隱藏。會員歷史訂單認領必須已驗證Email，Google不得索取Gmail/通訊錄。
4. 正式Secrets保留Supabase/供應商後台；Google Client Secret在Provider設定，Skip nonce checks關閉；callback為 https://ylcqqffykeicqqdcrgvk.supabase.co/auth/v1/callback 。不貼聊天室、不放Git。
5. Google驗證檔 google714a4db2c0742a55.html 永久保留。查單Token不得流入公開分析、索引或無必要日誌。
6. 正式資料/Storage/Auth/roles完整備份與恢復尚未驗收。前端回滾不會自動回滾DB；逐項相容性部署，不倒灌付款或庫存資料。

## 11. 真正需要本人處理（其餘程式工作由AI續做）

|事項|本人動作|原因／限制|
|---|---|---|
|新GPT與服務連線|新帳號登入，設定Apps重新授權原Supabase/GitHub；上傳程式ZIP及本文件|檔案不傳遞登入或所有權；不共用舊權杖|
|GitHub|指定本人控制的private repo owner/name，或本人建立後授權|尚未替未知目標帳號建repo；禁止覆蓋舊帽飾repo|
|Sites或託管|核對目標工作區是否能正式轉owner；如否，確認本人獨立Cloudflare帳號及隔離驗收方案|既有查核官方僅明示同工作區移轉；跨獨立個人帳號不可假定。新環境重新核對當下規則|
|網域與外部服務|確認本人可管理DNS/續約、Google Cloud、藍新商戶物流、PayPal及寄件供應商；缺失時官方登入/邀請|不為換GPT就搬DB/整組織/商戶；未確認不得切DNS或撤舊權|
|商品事實|提供/確認正式商品名稱、材質尺寸、各色價格/成本/供應、真實授權照片及影片|AI可做不上架示意素材與可編輯欄位，不能虛構待售商品|
|法律/營運|確認商家聯絡/法律資訊與最終政策，以及尚未定案費率/優惠；養護完成實體驗證才開|不把草稿當正式承諾，不擅自改價/升級付費|
|最後驗收|同意後本人實際下單付款、需費用的寄件/收貨/退款與人工佣金匯款；受控測試郵件|會產生真實金錢/物流/通知，AI不得擅自執行|

常用入口：Supabase https://supabase.com/dashboard/project/ylcqqffykeicqqdcrgvk ；GitHub https://github.com/new ；Google Cloud https://console.cloud.google.com/home/dashboard?project=ownver ；Resend https://resend.com/domains ；Cloudflare https://dash.cloudflare.com/ ；Search Console https://search.google.com/search-console 。

原Sites與舊GPT依賴尚未解除；新帳號讀寫、後端管理、發布、回滾全驗收前，不建議取消舊訂閱或撤銷權限。沒有新增付費資源；後續hosting/CI/郵件額度須先核對，不能保證永遠零費用。

## 12. 給接手AI的直接執行指令

請接續既有OWNVER，不重建、不用舊magnetic-hat-brand覆蓋。以本文件掌握全貌，解壓完整程式包後先比對最新正式Sites/Git/Supabase，再按第6節順序完成待辦；舊文件的完成狀態以最新證據更新，不重做已部署報表或基礎。

先保留所有歷史資料、金物流、Google會員及售後；只在隔離環境測試。矩陣尚未套正式，不單獨發布其UI/wrapper。保留所有開關關閉直到真資料、權限與整合驗收通過；未驗收標記清楚，不把SQL存在、mock通過或保存版本說成已營業。

缺少服務權限時持續完成可執行本機工作；真正需要本人登入/授權/真實交易集中列出，不把程式工作交回使用者。不要新增未要求功能或費用。每次工作結束更新本文件的版本表、F表、測試與待辦，記錄來源提交、正式部署版本、DB差異與下一步。

## 權限接手更新（2026-12-02）

### GitHub：目前帳號已取得寫入權
- Repository：`okla454647/magnetic-hat-brand`，owner 為 `okla454647`。
- 開發帳號：`ru8ru85519-hue` 已由 owner 邀請為 repository collaborator；使用者已接受邀請。
- GitHub API 現在回報 collaborator permission 為 `write`，repo 權限 `push: true`。Codex GitHub connector 已可讀寫 repo；本次文件更新成功即作為實際寫入驗證。
- 此 repo 仍是舊帽飾站程式加交接文件，不是完整飾品專案來源；不可把舊程式覆蓋為正式飾品站。文件變更可放在此 repo，但原始碼應先比對正確來源並決定安全的私人 repo 方案。

### 原始交接檔案位置與接續方式
- 在本機 Codex 工作檔案中找到 OWNVER 完整來源樹：`Documents/Codex/2026-12-02/handover-receipt-md-agents-md-control-2/work/handoff`，含前台、後台、Supabase SQL/Edge Functions、測試及交接文件。
- 本次未在 `Documents/Codex` 找到名為 `OWNVER_COMPLETE_CODEX_HANDOVER.zip` 的 ZIP；先前記錄的 ZIP hash/乾淨建置結果是舊交接記錄，尚未由目前工作階段重驗。
- 後續以此完整來源樹作為待核對程式來源；先查看其 HANDOVER_RECEIPT、CONTROL_TRANSFER、需求與版本狀態，確認它與交接文件所稱 3e987793 程式包一致，再在獨立 private repo 建立/同步前做 secrets、客戶資料及歷史掃描。不可將完整來源推入目前舊帽飾 repo，除非已確認目標和分支。
- 本工作目錄的原始附件只有本次對話圖片；沒有收到可直接掛載的 ZIP 附件。上述本機交接樹是目前找到的原始程式來源。

### 其他服務連線狀態
- 本次工具盤點未發現已授權的 Supabase、Sites、Google Cloud、DNS、NewebPay/物流、PayPal 或郵件供應商管理連線；GitHub 權限不可推論為其他服務已接管。
- ChatGPT plugin directory 搜尋到 Supabase 管理 plugin（可管理資料庫、Edge Functions、Auth 等），目前未安裝/未連線；Google Drive connector 在此工作區顯示由管理員停用。Sites 為 Codex/ChatGPT 服務內的項目，須由目前使用的帳號登入後驗證 ownver-brand 的編輯/保存/發布權。
- 目前帳號須逐一以官方 OAuth/Apps 重新連線各服務。Supabase 先限必要專案權限；Google OAuth、DNS、付款商戶、物流與郵件各自核對角色和現行測試/正式環境。未授權時繼續做本機工作，未授權的服務維持待驗證。
- ChatGPT/Codex 訂閱與使用額度屬於登入的 ChatGPT 帳號；若後續以 `ru8ru85519-hue` 開發，需由本人在該帳號完成方案訂閱及付款。

### Supabase 工作階段查核（2026-12-02）
- 透過目前已登入的 Supabase Dashboard 開啟並查看既有正式專案 `ylcqqffykeicqqdcrgvk`；當時儀表板顯示專案狀態 **Healthy**、Nano compute、Mumbai（ap-south-1）。
- 儀表板顯示 GitHub repository **未連接**、沒有 branch、Last backup 顯示 **No backups**。尚未核對備份內容、保留政策或復原能力。
- 2026-12-02 已在目前 ChatGPT 工作階段完成 Supabase OAuth，並以 Supabase Connector 唯讀驗收：可列出授權組織內 2 個專案，能讀取 OWNVER 專案 `ylcqqffykeicqqdcrgvk`，狀態 `ACTIVE_HEALTHY`，Postgres 17.11.0.003；可列出完整 39 筆 migrations，最新為 `20261201235525 ownver_repeat_reward_effective_redemption_guard`。這證明 Connector 已取得此專案的工具存取，不等於已測試任何寫入或正式變更。
- 組織及帳戶識別資訊不記錄於此公開文件。需要本人進一步處理：確認可用備份策略與復原方式，並在確認適用的 repo 後再連接 GitHub；目前未啟用，以免誤把正式部署綁到錯誤程式庫。

- OAuth 選取的是含 OWNVER 的 Supabase 組織；Connector 回傳該組織下 2 個專案，因此同一授權範圍也可見另一個專案。授權畫面列示資料庫、Edge Functions、環境、專案為讀寫，秘密、組織、分析、儲存為讀取；本次未讀取秘密、未查顧客資料、未執行 SQL、未寫入/部署/改設定。帳戶/組織名稱及另一專案識別資訊不放入此公開文件。若只希望隔離 OWNVER，需由本人在 Supabase 組織或 OAuth 授權範圍處理最小權限；目前先保留現有組織授權以完成交接核驗。

### 新接手 ZIP 與服務連線核對（2026-12-02）
- 使用者提供的 `OWNVER_COMPLETE_CODEX_HANDOVER.zip` 已完整解壓並閱讀指定交接文件。ZIP 收據記錄來源 commit `3e987793115bca84b71b4c41db55515f7238d934)；Sites v83 `c712b6ab7d1d08c183616687d5fdfa9808af4a88` 僅保存未部署，折扣矩陣仍未套用正式後端。
- GitHub Connector 已驗證為使用者指定的 GitHub 身分，對舊 `magnetic-hat-brand` 有 write；它仍是舊帽飾 repo，沒有把 OWNVER 程式推入。新帳號下的 private OWNVER repo 尚空，沒有上傳或 CI 結果。
- Supabase Connector 可讀取 OWNVER 正式專案；正式資料庫 39 筆 migration history 與附件盤點完全一致，12 個 Edge Functions 的 ACTIVE 狀態與版本號也與盤點一致。**源碼未完全對齊**：附件缺少一個已部署函式來源，部分 Edge 源碼有差異；附件沒有 `supabase/migrations/` 版控目錄，不能將散落 SQL 當成可重播遷移。未做正式寫入或部署。
- Supabase OAuth 授權範圍是整個組織，Connector 可見 2 個專案；另一個專案名稱不記錄。若只需 OWNVER，仍應確認最小權限方案。
- Sites 尚無可用連接器或原始碼工作階段。OpenAI 官方說明只列同一 ChatGPT workspace 的 active member 可編輯/移轉 Site；獨立個人帳號跨 workspace 接管尚未驗證，不能宣稱已接手。Cloudflare、網域/DNS、Google Cloud、藍新/物流、PayPal 與 Resend 也沒有已授權管理連接器。
- 初步文字憑證掃描未找到實際 Secret 值，但 ZIP 不含 Git 歷史，本次尚未完成二進位 EXIF/全部個資審查。執行環境沒有 `node`/`npm`，故未重跑 23 項測試及建置；附件測試報告是歷史結果。尚未修改來源程式、資料庫、正式網站或 DNS。

### 此次移轉尚未完成
- 尚未完成最新 Sites/Git/Supabase migration 來源差異比對、服務所有權與管理權核驗、完整 DB/Auth/Storage/roles 備份回復演練、端到端付款/物流/通知驗收、正式替代託管部署及 DNS 切換驗收。
- 不撤銷舊帳號、不取消舊訂閱、不切正式 DNS、不開營業開關，直到目前帳號完成必要服務授權和回滾驗收。
- 使用者要求之後每個開發階段/任何文件變更均同步更新本狀態文件；在確認部署或正式驗收前只能標記準備、已寫、已保存或待本人操作。

## 13. 後續更新紀錄格式

|日期|來源commit／Sites版本／DB變更|完成ID|實際測試及環境|仍缺項目／下一步|
|---|---|---|---|---|
|2026-12-02|程式包3e987793；Sites保存v83未部署；本文件為新總覽，不改正式程式|僅整理交接；沒有新增營運功能|引用同日23項/乾淨建置紀錄；本次文件核對|P0接管核對起，依第6節續作|

維護原則：只在實際完成後修改狀態；部署和驗收分欄；保留重要事件，不抹掉失敗、未驗證或人工依賴。此文件是獨立接手入口，詳細SQL定義與原始需求仍隨程式包保留作稽核依據。
