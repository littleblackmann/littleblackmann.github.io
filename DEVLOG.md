# 工作日誌 — 小黑的小角落

> **重要：接手工作前，請務必從頭讀完這份日誌，了解過去做了什麼、為什麼這樣做。**

---

## 2026-10-17（Personal AI 下載入口精簡）

- 依使用者提供的手機截圖，移除頁首「所有版本與更新紀錄」與「已安裝？查看更新步驟」，只保留「下載 Windows 安裝包」。
- 保留直接 EXE 下載、最新版本自動讀取、API 失敗／無 JavaScript 備援、版本與大小資訊；首次使用及更新文字說明、12張圖片與其他內容保留。
- 同步移除多按鈕樣式及失效的腳本備註；僅精簡網站入口，軟體版本與發行包不變。

## 2026-10-17（Personal AI 公開下載與圖解）

- 依使用者授權整理公開下載入口：Windows 0.3.2／C145 安裝包可直接下載，另保留所有版本與舊版更新指引。匿名 latest API 與安裝包 HEAD 200，大小290,046,387 bytes；頁面標示約290 MB、Windows 10／11 x64 與公開測試版。
- 加入最新版本讀取腳本，僅接受指定公開發行庫、正式tag與對應x64 EXE；排除草稿、預發行、其他來源或附加query／fragment。5秒逾時、API受限或沒有JavaScript時，保留已驗證的0.3.2安裝包及永久Release頁面備援，不使用GitHub Token。
- 使用者希望增加圖片：封面加圖集共12張C145畫面，包含啟動器、歡迎、命名、空白Key設定、個人化、模型、音樂帳號、鬧鐘、桌面／手機更新與原廠重設。啟動器為程式共用繪圖預覽，其餘擷取實際前端、使用隔離示範資料及測試API；無真實帳號、Key、生活紀錄或付費AI呼叫。12張JPEG共1,184,924 bytes，圖集lazy loading；舊圖保留但移除過時的未公開通道展示。
- 補上首次安裝／自己的OpenRouter Key／開始對話、選用功能與首次模型下載說明。更新與解除安裝步驟一併說明；一般移除保留個人設定與音樂登入，需要清除先完成原廠重設。未更改軟體版本或啟動正式助理。
- 首頁卡片、封面、分享圖與相關sitemap日期同步。保留原暖金風格、匿名定位、gtag／GoatCounter、lightbox與低調支持；其他六作品資料及順序未動。projects.json與生成index一致。
- 本機320／375／768／1280／1440px：12圖載入與標示尺寸、無水平溢出、主下載44px、手機／桌面放大與方向鍵／Escape通過。新版動態連結、403／無JavaScript備援、首頁七作品與無pageerror通過；下載腳本18個來源／異常／未來版本案例通過。
- 網站沿用main根目錄的GitHub Pages部署，推送後獨立核對公開內容；驗收資料保留於私人驗證目錄，不把測試工具或執行資料提交網站。

## 2026-10-16（Personal AI C140 私人預覽進度）

- 使用者授權恢復更新介紹；軟體與原始碼仍PRIVATE、預覽包只供私人驗證，沒有公開下載。作品頁與首頁卡片同步Awaken AI啟動器、有限次鬧鐘、平板本機HTTPS／音訊操作、語音查天氣與GitHub更新準備。
- 移除已過時的Email投遞待修與CWA API說明；預設每分鐘提醒一次共三次，並說明服務／頁面需運作。天氣改沿用OpenRouter Sonar／Sonar Pro搜尋，並非專用即時觀測API；首頁不顯示天氣卡。
- 新增三張C140實際前端的隔離fixture圖片（首頁、更新設定、手機更新設定）；C131首次設定與重設圖片保留並標示舊版。圖片沒有真實Key／音樂帳號／生活紀錄。沒有把私人repo／Release／下載ZIP加入頁面。
- 更新器支援簽章／雜湊／續傳、相同依賴程式更新、下次啟動套用、個人資料保留與失敗復原，維持私人通道。預覽仍需Python及首次依賴準備，不能宣稱免安裝EXE。公開前還需處理歷史隱私、授權與乾淨電腦驗收。
- 保留匿名暖金設計、gtag.js／GoatCounter、共享lightbox／返回／低調支持。projects.json與生成index同步，僅更新首頁與本作品的sitemap日期。五尺寸作品頁、首頁兩尺寸、圖片載入／lightbox下一張／Escape與0pageerrors通過，build-home --check一致。
- Pages上線與公開資源SHA核對結果保存於助理ignored release-readiness-c140/website；軟體私人GitHub上傳和網站介紹發布分別驗證。未代啟動正式助理，沒有發布軟體。

## 2026-10-15（Personal AI C131 個人化與完整重設）

- 使用者恢復授權更新網站。原小白介紹轉為專屬個人AI：自訂助理名字、自己的OpenRouter Key、漸進式全螢幕首次設定；不再以選家人／頭像為主要入口。
- 同步C131首頁只留設定、個人化收進第一類、第七類系統與重設。完整重設包含音樂登入、API Key、個人資料與主機設定，需主機確認並由下次啟動清除；程式與下載模型保留。舊資料移資源回收筒，無法回收時在專案外隔離，不宣稱安全抹除。
- 清楚區分重新個人化會保留資料，與完整重設會清除資料。Email到點未寄達列為已知待修，沒有宣稱寄信已修復；沒有公開程式庫、軟體Release或下載包。
- 新增5張C131實際瀏覽器fixture截圖（首頁、歡迎、個人化、完整重設、手機重設），不含真實名字／Email／Key／音樂帳號。原有舊圖片檔保留供歷史引用。
- projects.json及生成首頁index.html、相關sitemap日期同步，其他作品語意不變。保留匿名暖金樣式、gtag.js／GoatCounter、返回首頁、共享lightbox及低調支持入口。
- 320／390／768／1280／1440無橫向溢出、圖片載入及原比例、lightbox下一張／Escape、首頁390／1280入口、無pageerror通過；build-home --check一致。程式側完整重設、7類設定、既有語音／音樂及SW測試通過，未重設正式資料或代啟動助理。
- GitHub Pages上線與檔案比對結果收於本機ignored factory-reset-c131/source-upload.json及agent bridge；不把帳號憑證或執行資料提交到公開網站。

## 2026-10-14（小白 C126 搜尋短答）

- 依使用者回饋移除小白中央搜尋來源按鈕，引用與安全檢查仍保留於搜尋流程；預設先講結論、目標約60～120字／兩到三句、最多兩個重點，不硬切句子。
- 小白介紹更新C126日期／開發狀態及搜尋用法；原C124首頁、C125搜尋模型設定與C123其餘設定示範圖片保留並沿用原版本標示。首頁卡片、其他作品、SEO／Analytics、lightbox、低調支持入口及所有連結保留。
- C126實際Sonar單次查詢83字、3.276秒、8筆引用；僅為此機單次樣本，不宣稱固定速度或準確率。完整隔離語音／設定／來源按鈕移除、三尺寸及SW離線重連通過。
- 首次開機精靈／AI改名仍為設計討論，未列為已完成功能，也未公開家庭資料或API key。

## 2026-10-13（AI 廚房 v0.9.2）

- APP 原始碼 c016040 已推 master，正式 GitHub Release v0.9.2 附 APK 與 SHA256SUMS；匿名下載 12,186,114 bytes，SHA-256 與本機已驗證版本相同。沿用原簽章，舊版直接覆蓋安裝保留資料。
- 作品介紹移除舊 API Key／儲值教學、Google Drive 下載與未經證實的營養誤差百分比。改為自己的 ChatGPT Plus／Pro 與方案用量授權，明列 Free 目前不支援及訂閱另計。
- 介紹新版深藍漸層 UI、三步料理、照片估算、料理本與 Release 更新通知；說明 Android 背景排程及手動下載，git push 不等於發布通知。保留真人照片推論與完整保存仍待實機驗收的限制。
- 新增五張 v0.9.1 實際介面截圖，明確標示 v0.9.2 沿用同設計；只有示範食材操作，無真實會員資料或假 AI 結果。原圖片保留。
- 首頁 AI 廚房項目、快取版本及相關 sitemap 同步；維持暖金網站、Analytics／GoatCounter、返回、圖片放大及贊助入口。
- Edge 本機 320／375／520／768／1280／1440px 無橫向溢出、圖片比例正確，lightbox 左右切換／Escape、首頁 375／1280px 可見性與無 JavaScript 下載通過。下載腳本 21 情境（正式／未來版、異常 URL、草稿、無 APK、API 失敗及逾時）通過；無 pageerror／console error。
- 同時偵測到另一任務的紫微網站修改；只提交 chef 專用檔案與共享檔案的 chef 部分，保留對方未提交變更。驗證證據存於 AI 廚房忽略目錄 build/verification/github-publication-092。正式 Pages 上線結果另核對。

---

## 2026-10-11（台股預測 v1.7.4 Perplexity 搜尋）

- 股票預測作品頁加入 OpenRouter Perplexity 網路搜尋、共用原 Key 與所選模型、可點開新聞來源、搜尋時間及 RSS 備援說明；不宣稱提高勝率，也不改寫量化機率。
- 更新新手設定步驟與搜尋費用：預設每次分析最多一次、每次最多五筆來源，可選最多三次／資料量；US$0.005／次搜尋參考費加模型 token 費，含免費模型與成功結果 30 分鐘快取說明。Brave／RSS 仍可選。
- 更新 v1.7.4 直接下載備援、日期、約 351 MB 與相關 sitemap 日期，保留現有 GitHub latest 動態讀取與失敗備援。
- 新增真實 v1.7.4 設定介面截圖，以空白 Key 擷取，無私人資料及付費搜尋。行情圖仍是原 v1.7.0 實際畫面，分別標示版本／日期；原圖片保留。
- 本機 Edge 檢查 320／375／520／768／1280／1440px：圖片載入、版本與下載連結、無橫向溢出／page error，圖片放大與 Escape 通過。GitHub latest script 15 情境及內嵌 JS 語法通過。本機以 file URL 檢查並攔截 latest 回傳已建置 v1.7.4 fixture；公開部署另行驗證。
- 股票程式完整 ZIP、AppData 保存、舊更新器及 source／EXE 驗證記於股票專案 `DEVLOG/2026-10-11-perplexity-search.md`。保留網站暖金風格、其他作品、IG、Analytics／返回與贊助入口。

---

## 2026-10-09（小白 C125 Perplexity 搜尋與會員登入視窗）

- 依使用者授權移除 Brave，改成 OpenRouter Perplexity Sonar／Sonar Pro、獨立搜尋選單。搜尋整理問題並顯示參考來源，無完整回答或來源時明講未確認。首頁介紹、卡片、快取與sitemap同步。
- AI／搜尋設定截圖使用隔離示範資料更新至C125；首頁光球圖仍C124，其餘三張設定仍C123並標示版本，不公開實機家人、帳號、Cookie或API key。
- Pear會員登入入口改用Electron自身顯示與重畫，主機3次背景→顯示都有正常畫面。保留帳號但未代操作完整認證或測試會員權益；搜尋實測仍以媒體／美食整理來源為主，不能保證每個建議、當日價格或營業狀態。
- 上傳與正式Pages部署分別驗證；不公開私人程式，也不改其他六個作品。

---

## 2026-10-08（小白 C124 青紫全息能量球）

- 依使用者新參考圖重新設計中央光球：明亮青藍球面線框、四組七股青紫流光、透明幾何核心與發光節點、多層儀表環及稀疏星點。沿用原三欄和設定介面；所有光球材質由本機Canvas程式繪製，不使用參考照片當底圖。
- 首頁封面重新擷取C124實際前端，使用隔離示範Profile／資料；分享圖、首頁卡片與projects.json快取同步。四張設定圖片仍是C123，頁面明確標示版本；原照片保留，不公開真實家庭資料或PRIVATE程式。
- 聆聽／說話沿用音量律動，思考金色掃描；保持30fps、DPR2、減少動態和隱藏暫停。完整隔離語音／合成音訊、首頁與網站響應式／lightbox、SW和正式Pages驗證，結果存於小白忽略目錄 `xiaobai/data/verification/signal-core-c124/` 及 `website-xiaobai-c124/`；上傳和正式部署另核對，不代表已完成家庭收音或付費模型測試。
- 暖金網站風格、其他六作品、Analytics／返回／贊助與公開下載定位沿用；sitemap首頁／小白日期已為2026-10-08，其餘日期未動。

---

## 2026-10-08（小白 C123 全息光球與最新功能）

- 對照小白C120–C123日期日誌、手冊與程式，作品介紹從C112更新為C123。中央仍是一顆球，改為全息線框與粒子，外圍增加刻度、分段弧線、反向流動訊號點及金色思考掃描。
- 補上Pear Desktop本機API、自動背景準備／關閉後點歌再啟動、操作送出與實際播放確認、登入或切換音樂帳號入口；說明主機共用帳號，切家人不會自動換音樂帳號。更新ElevenLabs中文模型／Scribe v2、原Jarvis與自訂保留、免PIN和裝置管理。
- 重新擷取5張實際C123前端的示範資料畫面：全息首頁、ElevenLabs模型選單、收音、手機設定、音樂帳號入口。更新封面／分享圖片、首頁卡片與快取、相關sitemap日期。真實家人紀錄、API Key和私人程式碼沒有公開；舊圖片保留。
- 保留暖金風格、其他6作品資料及順序、Analytics、返回首頁、圖片放大與贊助。模型／連線狀態明確標示示範資料，仍為家庭內部開發、不提供公開下載；實機Pear已驗證的結果與仍待試聽的中文音色／家庭收音分開說明。
- 本機Chromium：介紹頁320／375／768／880／1280／1440px、首頁375／1280px通過；5張圖載入及比例、lightbox按鈕／鍵盤／Escape、無橫向溢出、pageerror／console error／本站HTTP錯誤。10筆引用、7作品JSON及其他作品未變、sitemap與JavaScript語法核對；測試攔截分析上報，正式追蹤碼保留。
- GitHub Pages沿用main分支根目錄，一般push發布；正式Pages狀態與HTML／JSON／sitemap／5圖的HTTP及SHA核對、瀏覽器截圖保存在小白忽略目錄 `xiaobai/data/verification/website-xiaobai-c123/`，完成結果記在小白2026-10-08收尾日誌。網站發布與PRIVATE小白程式上傳分開驗證。

---

## 2026-10-07（小白 C112 介紹頁更新）

- 對照小白專案 `工作日誌/2026-10-06.md`、`xiaobai/logs/dev/2026-10-06.md`、最新工作計畫與使用手冊，將舊介紹更新為 C112 開發進度。
- 補上 OpenRouter 的辨識 → 對話／工具 → 發聲流程、可切換的 OpenAI Realtime、模型選單、自訂模型 ID、麥克風選擇與六秒本機底噪校正。
- 介紹新版藍色核心首頁、六分類設定、家人記憶／家庭事項／生活回顧，以及主機上的 YouTube Music 點歌與控制；修正舊文案對聲紋自動切換家人的誤導。
- 使用實際 C112 前端搭配隔離的示範 Profile／API，重新擷取首頁、模型、收音及手機設定四張 JPEG。頁面明確標示示範資料與模型選項，未公開真實家人紀錄、API Key，也未呼叫付費 AI。
- 同步首頁小白作品卡片、分享封面、projects.json 快取版本與 sitemap 日期。保留深色暖金風格、原有分析、返回首頁、圖片放大與贊助入口；其他六個作品的資料與順序維持原樣。
- 保留家庭內部使用、不提供公開下載的定位，說明雲端服務與 API 費用，以及真實收音、音色、延遲、歌曲播放仍待實機驗收。本次發布的是作品介紹，不代表小白程式已正式發行。

### 發布前驗證

- 實際 Chromium 檢查介紹頁 320／375／768／880／1280／1440px，以及首頁 375／1280px：無水平溢出，四張圖片載入且封面比例正確；圖片放大、按鈕／鍵盤切換及 Escape 關閉通過。
- 首頁新版卡片文案、圖片、實際可見狀態及返回／贊助連結通過；沒有 pageerror、console error 或本機 HTTP 錯誤。測試瀏覽器阻擋分析上報，正式追蹤碼保留。
- 9 筆本機引用路徑、7 項作品資料、JSON、sitemap XML、3 段內嵌 JavaScript 與共用 lightbox 語法、`git diff --check` 通過（僅有 Git 的 LF／CRLF 提醒）。
- 截圖來源、瀏覽器截圖與結果保存在小白的忽略目錄 `xiaobai/data/verification/website-xiaobai-c112/`；發布後的正式站比對報告也保存在此處。

---

## 2026-10-05（台股 v1.7.2 更新下載）

- 完整包由約 679 MB 縮小至 351 MB；解壓大小約 0.9 GB，兩個直接下载備援、預設版號／大小／日期同步更新。
- 補充 v1.7.2 下載中斷重試及續傳，明確說明舊版要成功升級後才取得續傳功能；舊版失敗可改用瀏覽器下載、關閉舊程式並解壓到新資料夾。
- 保留既有真實 v1.7.0 截圖、版型及最新 Release 自動同步。

---

## 2026-10-04（台股 v1.7.1 下載備援）

- 台股程式修正關閉提示／跳過版本後手動檢查誤報最新版，發布版號為 v1.7.1。
- 介紹頁兩個無 JavaScript／API 失敗時的直接下載備援與預設版號同步改為 v1.7.1，補上修正說明；原有 v1.7.0 真實截圖保留並明確標示版本。
- 下載仍為完整包約 679 MB，保留最新 Release 自動同步機制及 GitHub 備用入口。
- 發布網站前已確認 v1.7.1 為公開 latest Release，下載 HEAD 200、大小 678,980,155 bytes，GitHub ZIP digest 與本機 SHA-256 相同；舊 v1.6.2 更新器可從公開 API 取得新版。

---

## 2026-10-04（Instagram 帳號更新）

- 依使用者提供的新帳號，將首頁「找到我」與 SIGNAL FIELD 頁尾的 Instagram 連結及顯示名稱同步改為 `@free__yi`。
- 使用乾淨的個人頁網址 `https://www.instagram.com/free__yi/`，移除 QR 分享參數；保留原有社群卡片樣式。
- 發布前確認正式 HTML 沒有舊帳號 `tomeikitchen`，兩處 Instagram 皆指向新網址；`git diff --check` 通過。

---

## 2026-10-04（台股預測介紹頁與 GitHub 下載更新）

- 更新 `projects/stock-predictor.html` 為 v1.7.0 的實際功能：1／3／5 個交易日獨立分析、完整收盤日期、歷史驗證與基準比較、方向不明、大字模式、自選總覽及預測追蹤。
- 移除舊版 Transformer 投票、SHAP 前五因素、新聞改動量化機率與「越用越準」等不符合正式版本的說明。AI 新聞分析獨立呈現；OpenRouter Key 選填，基本量化分析不用 Key，AI 模型費用另由 OpenRouter 計收。
- 頁首與頁尾下載改為 GitHub Release 的完整 ZIP，免 GitHub 帳號。新增 `projects/stock-release.js`，自動同步最新正式版的連結、版號、大小與台北發行日期；只接受指定 repository 的 HTTPS 完整包，排除 patch、草稿、預發行及不相符的網址。
- API 失敗或受限時保留已驗證的 v1.7.0 直接 ZIP 連結，另提供永久 latest Release 頁面入口；未啟用 JavaScript 也可以下載。
- 加入首次使用與舊版更新步驟、個人資料備份位置。下載大小更正為約 679 MB；實際 ZIP 展開為 2,058,520,804 bytes（約 2.1 GB），建議預留 5 GB。
- 用 v1.7.0 原始程式的實際 0050 行情重新擷取主畫面、分析面板及空白 Key 的模型設定，共三張圖片；資料截至 2026/10/02，擷取於 2026/10/04。未使用合成預測或付費 AI 推論，舊圖片資產保留。
- 同步首頁作品卡片、標籤、分享封面、projects.json 快取版本與 sitemap 日期。保留既有深色暖金風格、Analytics、返回首頁、圖片放大與贊助入口。

### 驗證

- 實際瀏覽器於 375／768／1280px 檢查介紹頁：沒有水平溢出；三張圖片均載入、比例與原始尺寸一致。手機可放大與切換圖片，Escape 可關閉；首頁手機／電腦版卡片使用新版圖片及文案，沒有 console error。
- GitHub latest 確認為 v1.7.0；匿名完整 ZIP HEAD 回應 200，Content-Length 678,980,217 bytes。沒有重複下載大型發行包。
- 15 項下載腳本案例通過，包含正式完整包與版號／大小／日期更新、API 離線／403 備援、patch／預發行／異常來源拒絕。
- 9 筆本機引用路徑、3 張圖片尺寸、JSON、sitemap XML、內嵌／外部 JavaScript 語法與 `git diff --check` 通過。
- 驗證腳本及實際結果資料保存在股票專案的 `build/verification/`，未公開個人設定或 API Key。

### 上線核對

- 網站內容提交 `4b06e6c` 已 push 到 `main`；GitHub Pages build／deployment（run `37171609388`）成功。
- 正式網址 `https://littleblackmann.github.io/projects/stock-predictor.html` 已顯示新版。介紹頁、下載腳本、首頁、projects.json、sitemap 與三張圖片共 8 項均回應 HTTP 200，內容與本機一致（文字比較先統一 CRLF／LF，圖片比對 SHA-256）。
- 正式頁面兩個下載按鈕均指向 `StockPredictor-v1.7.0.zip`，版本顯示 v1.7.0，封面比例正確，沒有 console error。上線畫面與核對報告保存在 `build/verification/website-stock-v170-published.png`、`published-stock-site-audit.json`。

---

## 2026-10-02（小黑工具箱介紹頁更新）

- 使用原本的 `E:\小黑的網頁\littleblackmann.github.io-main`，GitHub remote 與正式網站一致。
- 工具介紹由舊版 5 項更新為 v1.2.0 的 9 項，補齊圖片批次處理、圖片標註、PDF、批次檔案改名、搜尋／收藏與圖片流程。
- 兩處 Google Drive 下載按鈕改用 GitHub Releases。`projects/toolbox-release.js` 取得最新正式 Release 的完整 ZIP，同步版本、檔案大小與發行日期；僅接受指定 repository 的 HTTPS 資產連結，排除差量包。API 不可用時保留永久 latest Release 頁面入口。
- 更正下載大小為約 1.48 GB、解壓後約 2.2 GB，說明完整版已包含 AI 模型與五種 OCR 語言所需模型。九項工具可離線使用，檢查／下載更新需要網路。
- 補上內建線上更新操作及 v1.1.0 → v1.2.0 約 57 MB 差量包說明；較舊版本必要時會使用完整包。更新流程已由工具箱專案先前實際舊版 EXE 升級驗證。
- 加入實際 v1.2.0 首頁、圖片標註及改名預覽截圖，保留原始圖片資產。首頁作品卡片、分享封面與 sitemap 同步更新；提高 projects.json 快取版本。
- 保留深色暖金風格、原有分析與贊助入口。圖片預留原始比例並使用自動高度，避免延遲載入造成版面跳動；改善窄視窗文字換行、鍵盤焦點與更新區塊錨點位置。

### 本機驗證

- 375px／768px 與預設電腦視窗：介紹頁沒有水平溢出；圖片顯示比例與原始尺寸一致。
- 手機上實際開啟改名截圖放大檢視，Escape 可關閉；首頁卡片顯示九項工具及新版封面。
- 瀏覽器實際取得最新 v1.2.0 完整 ZIP 連結、1.48 GB 與 2026/10/01，兩個下載按鈕均更新；沒有 JavaScript console error。
- GitHub latest 頁面及完整 ZIP HEAD 均為 200，ZIP Content-Length 為 1,483,899,709 bytes，未重複下載大型發行包。
- 9 項工具卡片、7 張圖片尺寸、23 筆引用路徑檢查通過；JSON、sitemap XML、內嵌及外部 JavaScript 語法與 git diff whitespace 檢查通過。

---

## 2026-07-30（第十三次工作）

### 新增作品：SIGNAL FIELD · 全息工作台

- 新增專案詳情頁 `projects/signal-field.html`，包含功能介紹、系統需求、隱私說明與安裝步驟。
- 首頁 `projects.json` 新增作品卡片，並更新快取版本，讓 GitHub Pages 不會沿用舊專案清單。
- 新增公開預覽圖 `images/projects/signal-field-cover.jpg` 與可直接下載的 `downloads/SIGNAL-FIELD-v1.0.0.zip`。
- 將使用者提供的新封面轉為 348 KB JPEG，更新網站封面與下載包；原始 PNG 保留在來源資料夾但不放入公開下載包。
- Steam Workshop 已發布：新增 Workshop 訂閱按鈕，讓訪客可選擇 Steam 訂閱或直接下載完整安裝包。
- 補齊 SIGNAL FIELD 作品頁底部的社群聯絡、贊助區塊與完整 footer，維持網站原有的支持入口。
- 新增 Steam 使用者專用的本機遙測 agent 安裝包；安裝一次後，Steam 訂閱版與完整下載版共用同一個本機 agent 並可自動連線。
- 將 Steam 使用者的本機遙測 Agent 下載按鈕移到 SIGNAL FIELD 頁首，避免使用者未往下捲動而錯過。
- 發布前檢查分享版設定檔，確認只含範例 ICS 位址，沒有私人行事曆連結或使用者設定。
- 更新 `sitemap.xml`，讓新作品頁可被搜尋引擎收錄。

---

## 2026-04-08（第一次工作）

### 背景
- 小黑原本有一個用 Hugo + Liva Hugo 主題做的部落格網站，託管在 GitHub Pages（`littleblackmann.github.io`）
- 覺得 Hugo 太複雜不好維護，決定全部砍掉重做
- 新需求：做一個個人介紹網站，能展示專案、放社群連結，風格要像魔獸世界

### 做了什麼

#### 1. 清除所有舊檔案
- 刪除了 Hugo 產生的所有資料夾：`about/`、`blog/`、`categories/`、`contact/`、`js/`、`page/`、`plugins/`、`scss/`、`search/`、`tags/`
- 刪除舊檔案：`index.html`、`index.json`、`index.xml`、`sitemap.xml`
- 保留了 `images/` 資料夾，但清掉了裡面不需要的舊圖片
- 新建了 `images/projects/` 資料夾（放專案截圖用）

#### 2. 全新建站（純 HTML/CSS/JS，不用任何框架）
建立了以下檔案：

| 檔案 | 用途 |
|---|---|
| `index.html` | 唯一的 HTML 頁面（單頁式） |
| `style.css` | 所有樣式（魔獸世界深色主題） |
| `script.js` | 粒子背景特效、導航列滾動效果、漢堡選單、滾動顯示動畫、從 projects.json 動態載入專案 |
| `projects.json` | 專案資料（JSON 格式，改這個就能新增/修改專案） |

#### 3. 網站結構（單頁式，由上到下）
1. **導航列** — 固定頂部，有手機版漢堡選單，錨點連結到各區塊
2. **Hero** — 「小黑」標題 + Slogan：「還在路上，慢慢往前走，樂在其中。」
3. **關於我** — 大頭照 + 自我介紹文字面板
4. **專案作品** — 從 `projects.json` 動態讀取，每個專案一張卡片
5. **社群連結** — YouTube + Instagram
6. **頁尾** — 版權資訊（2025）

#### 4. 設計決策
- **風格**：魔獸世界風格 — 深色背景（`#0d0d1a`）+ 金色文字（`#c9aa71`）+ 粒子光效
- **邊框**：原本用金色邊框，小黑覺得太搶眼，改成低調暗色細邊（`#2a2a3e`），hover 時微微亮起
- **大小**：原本各區塊間距很大，小黑希望「小一點一頁式的感覺」，所以大幅縮減了 padding、字體大小、元素尺寸
- **Hero**：從 `min-height: 100vh` 改成 `60vh`，讓一個畫面就能看到 Hero + 關於我
- **容器最大寬度**：從 `1100px` 縮到 `700px`
- **標題字體**：使用 Google Fonts 的 Cinzel（中世紀風格）
- **內文字體**：Noto Sans TC（繁體中文）

#### 5. 其他調整
- 網頁標題（瀏覽器分頁）：從「小黑 — 個人作品集」改成「小黑的小角落」
- 大頭照：從舊照片換成動漫風格的程式開發者圖片（`images/avatar.png`）
- 向下捲動箭頭提示：因為頁面縮小後不需要了，已隱藏

### 社群連結（目前使用中）
- YouTube: `https://www.youtube.com/channel/UCFIwk5K008MMtRAofnNVOLw`
- Instagram: `https://www.instagram.com/free__yi/`

### 新增專案的方式
編輯 `projects.json`，格式：
```json
[
  {
    "name": "專案名稱",
    "description": "專案說明",
    "image": "images/projects/xxx.jpg",
    "link": "https://連結",
    "tags": ["Vue.js", "Python"]
  }
]
```
把截圖丟進 `images/projects/`，然後 `git push` 即可。

### 目前檔案結構
```
littleblackmann.github.io-main/
├── index.html
├── style.css
├── script.js
├── projects.json
├── DEVLOG.md          ← 你正在看的這個
└── images/
    ├── avatar.png     ← 大頭照
    ├── favicon.png    ← 網站圖示
    └── projects/      ← 專案截圖放這裡
```

### 待辦 / 下次可以做的事
- [x] 把網站 push 到 GitHub，確認 `littleblackmann.github.io` 正常顯示 ✔ 已在第二次工作完成
- [x] 替換範例假資料，放入真正的專案內容 ✔ 已在第二次工作完成
- [ ] 如果需要可以更換 `favicon.png`（目前沿用舊的）
- [ ] 考慮是否要加更多社群連結（例如 GitHub）

---

## 2026-04-08（第二次工作）

### 做了什麼

#### 1. 版面精簡化 — Hero 合併關於我
- 討論了 4 種流行版面方案（A: 合併 Hero / B: 專案優先 / C: Bento Grid / D: 加技能區塊）
- 小黑選了方案 A：把大頭照 + 自我介紹融進 Hero 區塊，移除獨立的「關於我」section
- 大頭照改為圓形（`border-radius: 50%`），放在標題上方
- 自我介紹文字直接放在 slogan 下方

#### 2. 移除導航列
- 小黑覺得頁面很短、滾一下就到底，不需要 navbar
- 完整移除：HTML nav 元素、CSS 導航列樣式、JS 滾動效果和漢堡選單邏輯
- Hero 上方 padding 從 `6rem` 調為 `4rem`，移除 `scroll-padding-top`

#### 3. 新增專案 — 台股預測分析系統
- 替換 `projects.json` 中的假資料為真實專案
- 建立獨立詳細頁 `projects/stock-predictor.html`
- 內容涵蓋：功能介紹（6 卡片）、預測原理（3 步驟）、系統截圖（3 張）、系統需求表格、風險聲明
- 頂部和底部各放一個下載按鈕（Google Drive 連結）
- 下載連結：`https://drive.google.com/file/d/1ELeGMH7CEh_4z9ZsP2CzmZ8GvHe0Cx3a/view?usp=sharing`
- 截圖檔案：`stock-cover.png`（封面/結果畫面）、`stock-main.png`（空白主畫面）、`stock-progress.png`（預測進度）

#### 4. 新增專案 — 小黑工具箱
- 加入 `projects.json` 第二個專案
- 建立獨立詳細頁 `projects/toolbox.html`
- 內容涵蓋：使用流程（4 步驟）、重點數據卡片（5 工具/0 安裝/100% 離線/0 上傳）、5 個工具介紹卡片、系統截圖（3 張）、技術原理、系統需求表格、隱私聲明
- 下載連結：`https://drive.google.com/file/d/1kKQVuEBL2riLv84Y0hBY02glUGrAhdNL/view?usp=sharing`
- 截圖檔案：`toolbox-cover.png`（工具首頁）、`toolbox-rembg.png`（AI 去背）、`toolbox-ocr.png`（OCR 辨識）

#### 5. 專案卡片改為整張可點擊
- `script.js` 中把卡片從 `<div>` 改為 `<a>` 標籤，整張卡片可點擊
- 內部連結（詳細頁）在同一視窗開啟，外部連結則新分頁開啟

#### 6. 部署上線
- 在資料夾初始化 git，commit 所有檔案
- Force push 到 `littleblackmann/littleblackmann.github.io` repo（覆蓋舊的 Hugo 內容）
- 開啟 GitHub Pages（source: main branch, root）
- 網站已上線：`https://littleblackmann.github.io`

### 目前網站結構（更新後）
```
Hero（大頭照 + 名字 + slogan + 自介）
    ↓
專案作品（台股預測分析系統 / 小黑工具箱）
    ↓
社群連結（YouTube / Instagram）
    ↓
頁尾
```

### 目前檔案結構（更新後）
```
littleblackmann.github.io-main/
├── index.html
├── style.css
├── script.js
├── projects.json
├── DEVLOG.md
├── images/
│   ├── avatar.png
│   ├── favicon.png
│   └── projects/
│       ├── stock-cover.png
│       ├── stock-main.png
│       ├── stock-progress.png
│       ├── toolbox-cover.png
│       ├── toolbox-ocr.png
│       └── toolbox-rembg.png
└── projects/
    ├── stock-predictor.html
    └── toolbox.html
```

### 新增專案的方式（更新版）
1. 編輯 `projects.json` 加入新專案
2. 在 `projects/` 建立對應的詳細頁 HTML（可參考 `stock-predictor.html` 或 `toolbox.html` 的格式）
3. 把截圖丟進 `images/projects/`
4. **新詳情頁的 `</body>` 前加上 GoatCounter 追蹤碼**（不加這頁就不會被追蹤到）：
   ```html
   <script data-goatcounter="https://littleblack.goatcounter.com/count" async src="//gc.zgo.at/count.js"></script>
   ```
5. `git add . && git commit && git push`

### 新增專案時需要準備的東西
1. **簡報版報告**（`PROJECT_REPORT_簡報版.md`）— 我會根據這個整理詳細頁的內容
2. **封面截圖 1 張** — 放首頁卡片用，選最能代表整個系統的畫面（檔名：`xxx-cover.png`）
3. **功能截圖 2~4 張** — 放詳細頁，挑最有亮點的功能畫面
4. **雲端下載連結** — Google Drive 分享連結
5. 所有圖片丟進 `images/projects/`

### 待辦 / 下次可以做的事
- [ ] 如果需要可以更換 `favicon.png`（目前沿用舊的）
- [ ] 考慮是否要加更多社群連結（例如 GitHub）
- [ ] 詳細頁的樣式目前是各自獨立寫在 `<style>` 裡，如果專案變多可以考慮抽成共用 CSS

---

## 2026-04-19（第三次工作）

### 做了什麼

#### 1. 新增專案 — 人生步數（Android 計步養成遊戲）
- 建立 `projects/life-steps.html`，沿用 `toolbox.html` 的版型改寫
- 更新 `projects.json`，人生步數放第一個（最新作品在前）
- 6 張截圖丟進 `images/projects/`（中文檔名）：
  - `人生步數-首頁.jpg`（封面圖）
  - `人生步數-開始畫面.jpg`
  - `人生步數-取名子生日.jpg`
  - `人生步數-足跡.jpg`
  - `人生步數-人生圖鑑.jpg`
  - `人生步數-設定.jpg`
- 下載連結：`https://drive.google.com/drive/folders/18GWxaUCECFufkgTsGzmPRLm4s_nUpBby?usp=sharing`（資料夾形式，含 APK + zip + 安裝說明）
- 版本 v1.0.0，APK 約 30 MB，僅支援 Android 8.0+（iOS 無法裝）
- 詳情頁標籤：Kotlin / Jetpack Compose / Room / Android

#### 2. 頁面結構（成為未來作品頁的範本）
標題 → 封面 → 這是什麼 → 怎麼玩流程 → 重點數據 → 七個生命階段 → 核心特色 → 遊戲畫面 gallery → 怎麼做到的（技術）→ 系統需求 → 安裝提醒 → 隱私 → 底部下載按鈕。

#### 3. 文案決策（日後新專案都套用）
- **移除** 原本寫的「Flutter 砍掉重練」那句 — 開發過程內部八卦對使用者沒意義
- **不放** GitHub 原始碼連結 — 小黑想讓訪客透過 IG / YT 自己私訊聯絡，不走技術管道
- **不放** Email — 同上
- 調性：溫暖、療癒、文青感，不要商業化或誇大字眼

#### 4. 版面設計決策 — 專案卡片 grid
- 小黑問電腦版 2 張一排會不會太擠 → 討論後保留 2 張一排
- **觸發改 3 張一排的判斷條件**：作品累積到 **6 個以上**、卡片之間開始顯得過度疏鬆時再改
- 目前 3 個作品（人生步數 / 台股 / 工具箱）還太早，2 張一排反而大氣

### 待辦 / 下次可以做的事
- [ ] 作品累積到 6+ 個時回頭評估 grid 是否改 3 張一排
- [ ] 之後有新作品時照 SOP 收集（封面圖、截圖、下載連結、大小、版號、平台、標籤）

---

## 2026-04-22（第四次工作）

### 做了什麼

#### 1. 新增「請小黑吃雞腿便當」贊助區塊
- 歐付寶個人會員審核通過，拿到**實況主收款**網址（不是一址付，一址付是賣商品用的，會問收件地址不對路）
- 贊助網址：`https://payment.opay.tw/Broadcaster/Donate/7341A28F6CDE05A1A6646A7B26DF4CD8`
- 在**首頁 + 三個作品頁底部**加入贊助卡片（banner 橫幅 + 標題 + 文案 + 按鈕）
- 使用生圖 AI 做了深夜便當橫幅圖，**同一張圖網站和歐付寶共用**，視覺連續

#### 2. 文案與擺放位置決策
- **文案走梗路線**：「請小黑吃雞腿便當 🍱」而非「贊助支持」，保持文青調性
- **位置刻意放低調**：首頁放社群連結下方、作品頁最底部 → 看完內容才看到，不打擾瀏覽
- **明確區分「作品免費、贊助給人」**：文案寫「作品都是免費的。如果你喜歡、想回饋…」避免使用者誤會網站在收費
- **卡片樣式**：max-width 720px 置中、金黑色系邊框、hover 才亮起金邊、banner 微放大

#### 3. 歐付寶申請過程的坑（給未來的自己）
- 個人會員申請流程要填**商店資料/販售資訊**送審，不是填完就能用
- 商品類別選「電玩遊戲與主機 - 其他電玩遊戲/主機」（人生步數是遊戲，最接近）
- 販售網址填 `https://littleblackmann.github.io`
- 商品說明強調「個人作品完全免費、此為自由贊助非商品販售」
- **沒申請 3D 驗證、沒申請信用卡分期**（小額贊助用不到）
- 費率：行動支付 2.45% / 網路購物 2.75%

#### 4. 測試結果（2026-04-22）
- ✅ iPass Money（一卡通 MONEY）測試付款成功
- ⚠️ **玉山信用卡測試失敗** — 刷不過。可能跟沒申請 3D 驗證有關，待之後確認
- 其他付款方式（LINE Pay、街口、其他信用卡）尚未測試
- 結論：**金流通道是通的**，使用者有多種付款選項可用，不影響上線

### 待辦 / 下次可以做的事
- [ ] 測試其他信用卡（中信、國泰、台新）是否也刷不過，判斷是不是 3D 驗證問題
- [ ] 如果多數信用卡都刷不過，考慮去歐付寶後台加開 3D 驗證
- [ ] 測試 LINE Pay、街口支付流程
- [ ] 作品累積到 6+ 個時回頭評估 grid 是否改 3 張一排
- [ ] 之後有新作品時照 SOP 收集（封面圖、截圖、下載連結、大小、版號、平台、標籤）

---

## 2026-04-27（第五次工作）

### 做了什麼

#### 1. 新增 GoatCounter 流量追蹤
- GA4 介面太複雜放棄使用，改用 GoatCounter（簡單、免費、無 Cookie）
- 在 [goatcounter.com](https://www.goatcounter.com) 註冊帳號，帳號名稱 `littleblack`，儀表板網址：`https://littleblack.goatcounter.com`
- 將 GoatCounter script 加入全站所有頁面的 `</body>` 前，GA4 代碼全部移除

#### 3. GoatCounter 使用方式
- 登入：`https://littleblack.goatcounter.com`
- 可以看到：哪天幾人來、訪問最多的頁面、從哪個國家來、用什麼瀏覽器 / 作業系統
- 不需要複雜設定，有資料就會自動顯示

### 待辦 / 下次可以做的事
- [ ] 確認 GoatCounter 有正確收到資料（登入後看有無訪問數字）
- [ ] 測試其他信用卡（中信、國泰、台新）是否也刷不過，判斷是不是歐付寶 3D 驗證問題
- [ ] 如果多數信用卡都刷不過，考慮去歐付寶後台加開 3D 驗證
- [ ] 測試 LINE Pay、街口支付流程
- [ ] 作品累積到 6+ 個時回頭評估 grid 是否改 3 張一排
- [ ] 之後有新作品時照 SOP 收集（封面圖、截圖、下載連結、大小、版號、平台、標籤）

---

## 2026-05-02（第六次工作）

### 做了什麼

#### 1. 全站改版 — 從奇幻 RPG 風改為 editorial dark 風格
- 舊版：Cinzel 字體、紫暗背景（`#0d0d1a`）、金光粒子特效 — 跟 AI / Python 專案調性不搭
- 新版：editorial dark / quiet luxury 雜誌風，安靜可讀，把焦點留給作品本身
- 設計稿來源：`E:\小黑網頁新設計\design-report\`（含 10 章設計交接報告、首頁成品、tokens.css）
- 舊版備份為 `index-old.html`、`style-old.css`、`script-old.js`（保留在 repo 根目錄）

#### 2. 新的 CSS Design Token（全站統一）
```
--bg:#0f0e0c   暖炭黑主背景
--bg-soft:#15130f
--bg-card:#181613
--line:#2a2620
--ink:#f3ede2   米白主文字
--accent:#b8956a  赭金
--serif:'Cormorant Garamond','Noto Serif TC',serif
--mono:'JetBrains Mono',monospace
```

#### 3. 設計守則（明確規定，日後要遵守）
- 不加第二個 accent 色
- 標題字重不超過 400（Noto Serif TC 300 是關鍵氣質來源）
- 不加 emoji 圖示（整站只用文字、線條、義式斜體）
- 不在卡片加陰影（1px 邊框就夠）
- Accent 佔比僅 1%（標題斜體、按鈕邊框、hover、項目符號）

#### 4. 改版範圍
- 首頁 `index.html` — 全新版面（Hero 左文右圖、編號式專案列表、社群+贊助合併區塊）
- 所有專案詳情頁（共 5 個）全部換新 CSS
- GA4 追蹤碼**保留**（GoatCounter 已在第五次加入，兩個並存）

#### 5. 本次工作同時新增兩個專案
- **今日紫微**（`projects/ziwei-today.html`）— Android 紫微斗數 + OpenAI AI 解讀 App，9 張截圖
- **廚師 AI 工具箱**（`projects/chef-ai-toolbox.html`）— Android AI 料理助理，5 張截圖

### 待辦 / 下次可以做的事
- [ ] 測試其他信用卡（中信、國泰、台新）是否也刷不過歐付寶
- [ ] 作品累積到 6 個，回頭評估 grid 是否改 3 張一排

---

## 2026-05-05（第七次工作）

### 做了什麼

#### 1. 首頁 Hero 補強 — 加入作品預覽帶
- 在首頁 Hero 底部新增 `hero-works` 作品預覽帶，桌機版一次顯示 5 個作品縮圖，訪客一進站不用往下滑就能先看到目前有哪些作品
- 原本 Hero 只有人物與文字，這次把入口感做得更明確，讓首頁上半部就同時兼顧「認識小黑」與「快速掃過作品」
- 手機版做了簡化：平板只顯示前 3 個、手機只顯示前 2 個，避免縮圖太擠

#### 2. 首頁比例調整
- 肖像欄位比例從 `1.1fr` 縮為 `0.85fr`，讓人物圖不會壓過作品資訊
- Hero 區塊改為更完整的滿版首屏結構，人物主視覺在上、作品預覽帶貼齊底部，整體更像作品集首頁

#### 3. 社群連結更新為 TomeiKitchen 帳號
- 首頁社群區塊的 YouTube 連結改為 `@TomeiKitchen`
- Instagram 連結改為 `@tomeikitchen`
- 之後如果品牌主軸繼續往料理 / 生活內容靠攏，網站上的社群入口就以這組帳號為主

#### 4. 補充備註
- 目前 repo 根目錄另外有一份 `concept-mockup.html`，內容是首頁概念稿 / 視覺草稿，屬於設計參考檔，**不是正式上線頁面**

### 待辦 / 下次可以做的事
- [ ] 測試其他信用卡（中信、國泰、台新）是否也刷不過歐付寶
- [ ] 觀察 Hero 作品預覽帶是否真的有幫助使用者更快點進作品，如果之後作品更多再評估是否保留 5 欄形式

---

## 2026-05-06（第八次工作）

### 做了什麼

#### 1. 新增專案 — 小白（家用語音 AI 助手）
- 建立 `projects/xiaobai-agent.html`，沿用 editorial dark 版型改寫
- 更新 `projects.json`，小白放第一個（最新作品在前），總數來到 6 個
- 9 張截圖上傳至 `images/projects/`（中文檔名，`小黑的AI-agent-` 開頭）：
  - `小黑的AI-agent-初始畫面.PNG`（封面圖）
  - `小黑的AI-agent-設定基本資料1–4.PNG`
  - `小黑的AI-agent-設定選項1–2.PNG`
  - `小黑的AI-agent-切換使用者畫面.PNG`
  - `小黑的AI-agent-設定完畫面.PNG`
- 標籤：Python / FastAPI / OpenAI API / 語音 AI

#### 2. 特殊處理 — 此作品不對外下載
- 小白是家庭內部使用的語音助手，不開放下載
- 詳情頁移除下載按鈕，改為單行說明文字：「家庭內部使用 · 不對外開放」
- 系統需求表格改為「使用環境」，最後一欄列明開放對象

#### 3. 作品累積到 6 個 — grid 評估
- 作品數已達第三次工作設定的觸發條件（6 個），但首頁改版後已改為「編號式列表」不是 grid，此議題已無需處理，關閉待辦

### 待辦 / 下次可以做的事
- [ ] 測試其他信用卡（中信、國泰、台新）是否也刷不過歐付寶
- [ ] 測試 LINE Pay、街口支付流程

---

## 2026-05-18（第九次工作）

### 做了什麼

#### 1. 更新小白作品頁文案
- 依照 `E:\小黑的AI-Agent\小白AI介紹.md` 的新版說明，把 `projects/xiaobai-agent.html` 從早期「查天氣、問新聞、設提醒」文案，更新為「會記得家人的家庭語音 AI」主線
- 重新整理 Hero、作品介紹、使用流程、重點卡片、核心特色、技術原理、使用環境與隱私說明
- 內容補上目前小白已完成的重點：家人 Profile、Wake Word、聲紋、Reminder Hub、Task Hub、Life Log、Daily Summary、Follow-up Radar、主動事件中心與 A·REACTOR 主畫面

#### 2. 更新首頁專案卡片資料
- 更新 `projects.json` 的小白描述，讓首頁與作品頁一致
- 標籤從 `OpenAI API / 語音 AI` 調整為 `OpenAI Realtime / 家庭 AI`

#### 3. 更新小白截圖引用
- 保留並使用本次更新過的小白截圖檔案
- 將聲紋設定截圖 `小黑的AI-agent-設定聲紋1.PNG`、`小黑的AI-agent-設定聲紋2.png` 接進作品頁 gallery
- 調整截圖 caption，讓畫面說明更貼近新版 onboarding、Profile 與 A·REACTOR 主畫面

#### 4. 調整小白主圖
- 將首頁 `projects.json` 的小白作品縮圖從 `小黑的AI-agent-初始畫面.PNG` 改成 `小黑的AI-agent-設定完畫面.PNG`
- 將 `projects/xiaobai-agent.html` 最上方 cover 圖同步改成 A·REACTOR 主畫面，讓第一眼更接近目前完成後的小白狀態

#### 5. 全作品頁新增圖片放大檢視
- 新增共用 `image-lightbox.css` 與 `image-lightbox.js`
- 6 個作品詳情頁都已接入 lightbox，點擊 cover 或 gallery 截圖可放大檢視
- 支援點背景 / 點圖片 / X 關閉、左右切換、鍵盤 `Esc` 關閉與方向鍵切換
- 首頁作品卡片維持原本點擊進入詳情頁，不做放大，避免破壞首頁導覽

### 待辦 / 下次可以做的事
- [ ] 等 GitHub Pages 部署完成後，線上確認小白作品頁與首頁預覽圖是否都載入新版截圖
- [ ] 之後如果補 30 秒 demo 影片，可以再加到小白作品頁

---

## 2026-06-26（第十次工作）

### 做了什麼

#### 1. 低調 SEO 基礎整理
- 目標是讓 Google 可以正常收錄網站，但不把網站改成履歷或高曝光行銷頁
- 首頁 `index.html` 更新：
  - title：`小黑 Little Black｜個人作品集與開發筆記`
  - description：整理程式作品、AI 工具實驗、生活工具與開發筆記
  - canonical：`https://littleblackmann.github.io/`
  - robots meta：`index, follow`
- 保留 Google Analytics `gtag.js`，沒有移除既有追蹤碼
- JSON-LD 只使用 `WebSite` schema，刻意不使用 `Person` schema

#### 2. 新增搜尋引擎檔案
- 新增 `robots.txt`
  - `User-agent: *`
  - `Allow: /`
  - `Sitemap: https://littleblackmann.github.io/sitemap.xml`
- 新增 `sitemap.xml`
  - 只放正式首頁：`https://littleblackmann.github.io/`
  - 不使用 `#` 路由

#### 3. Open Graph / Twitter Card 補強
- 加入低調版 Open Graph 欄位：
  - `og:title`
  - `og:description`
  - `og:url`
  - `og:type`
  - `og:image`
- 新增 `images/og-image.png`
  - 尺寸 1200x630
  - 深色簡潔文字圖，不放照片、不放真名、不放所在地、不放生日、不放公司或工作經歷
  - 部署後公開路徑：`https://littleblackmann.github.io/images/og-image.png`

#### 4. 首頁內容保持匿名低調
- 首頁介紹文字補上一段：
  - 「這裡整理一些我做過的小工具、AI 實驗、程式作品與日常開發筆記。慢慢做，慢慢放。」
- 頁首原本帶有地點感的文字改成中性字樣：
  - 顯示為 `Quiet · Corner`
  - 時鐘前綴顯示為 `NOW`
- 圖片 alt 改成中性描述：
  - `個人網站視覺圖片`
  - `專案展示圖片`

#### 5. Projects 載入修正與降調
- 首頁 Projects 使用 `projects.json?v=20260626`，避免瀏覽器吃到舊快取
- 如果 `projects.json` 載入失敗或沒有資料，會顯示低調 fallback：
  - AI 語音助手實驗
  - 生活工具開發
  - 資料分析小工具
- `projects.json` 的首頁專案描述改成概念型文字，拿掉過度像履歷或個人背景的語氣

#### 6. 檢查結果
- 本機與公開站都已驗證：
  - `https://littleblackmann.github.io/robots.txt`：200
  - `https://littleblackmann.github.io/sitemap.xml`：200
  - `https://littleblackmann.github.io/images/og-image.png`：200
  - 首頁 canonical、OG image、GA `gtag.js` 都存在
  - Projects 顯示 `06 · Works`，沒有卡在 Loading
  - 首頁 H1 只有 1 個，其他主要區塊使用 H2/H3
- 關鍵字檢查沒有在正式首頁與專案資料中發現真名、所在地、生日、公司、工作經歷、`Person` schema 或 keywords meta

#### 7. 部署狀態
- Commit：`56d2550 Add low-key SEO metadata`
- 已 push 到 GitHub：`littleblackmann/littleblackmann.github.io`
- GitHub Pages source：`main` branch / root
- GitHub Pages 狀態已確認為 `built`

### Google Search Console 下一步
1. 打開或新增資源：`https://littleblackmann.github.io/`
2. 到「Sitemaps」提交：`https://littleblackmann.github.io/sitemap.xml`
3. 到「網址檢查」輸入：`https://littleblackmann.github.io/`
4. 如果顯示尚未收錄，按「要求建立索引」
5. 提交後不用一直重複操作，等 Google 慢慢爬即可

### 待辦 / 下次可以做的事
- [ ] 到 Google Search Console 提交 sitemap，並要求首頁建立索引
- [ ] 幾天後搜尋 `site:littleblackmann.github.io` 看是否已被收錄
- [ ] 之後若新增作品，記得確認 `projects.json` 描述仍保持低調、不要寫成履歷

---

> 下次工作前，請先讀完以上內容再開始。

---

## 2026-10-13（今日紫微 v1.4.2 會員登入與星軌介面）

- 作品頁由 v1.0.0 更新為 v1.4.2；移除 Google Drive 下載與手動 API Key 教學，改接 GitHub Release。保留網站暖金風格、返回、Analytics、贊助與圖片放大。
- 更新會員授權、八大主題、本機家人與歷史、三級字體、淺深色漸層、串流修正及安全錯誤資訊。明列帳號資格與共用額度、Free 尚未確認；介面範例不代表真人線上生成驗收。
- 加入 9 張隔離模擬器截圖：首頁 v1.4.2，其他沿用相同外觀的 v1.4.1，解讀／歷史標記示範。舊圖片保留；首頁卡片、快取與紫微 sitemap 日期同步。
- 下載讀取公開 latest metadata，核對正式主 APK 名稱、來源、版本與大小；API 不可用保留 GitHub 發行頁備援。17 個腳本情境通過，包含離線、開發簽名排除及錯誤來源拒絕。
- 本機 320／375／520／768／1280／1440px 無橫向溢出；9 張圖載入、放大／下一張／Escape／關閉及手機安裝說明通過，未見產品 JS error。公開部署另行核對。
- Source a769835 與 v1.4.2 Release 已上傳；兩種簽名 APK 在 draft 回下載及匿名正式下載 SHA256 均一致。正式 ReleaseInfo 對公開 JSON 驗證 1.4.1 可偵測新版、1.4.2 不提示；實機背景通知及會員額度仍需使用者實測。
- 同機 AI 廚房任務亦在更新網站，保留其所有內容，分離提交紫微作品項目與 sitemap，不混入 chef 頁面／圖片。

---

## 2026-10-13（今日紫微展示區比例修正）

- 使用者提供正式網頁截圖，指出 App 展示區嚴重變形。根因為前輪加入 width=900／height=1950 屬性後，縮圖 CSS 只設 width:100%，未設 height:auto；畫面寬度縮小，高度仍固定 1950px。前輪只有無溢出與 natural dimensions 檢查，漏掉渲染後比例，本次明確更正。
- 紫微頁 img 與 gallery 縮圖補 height:auto；縮圖完整等比例呈現，最大寬176px、桌面高度約379px，加入留白、細框、圓角與簡潔標題。桌面3欄、640px以下2欄；不裁掉 App 畫面，也不套灰階或 hover 縮放。
- 調整展示順序，前三張為首頁／主題／解讀。重複版本標籤與工程測試長文改成日常功能名稱、短說明；版本範圍與「解讀／歷史非實際AI生成」保留在區塊下方的小註記，維持誠實展示。
- 本機320／375／520／640／641／768／1280／1440px共72張縮圖比例檢查，渲染內容比例與900:1950相符，誤差低於0.01%，無橫向溢出；手機實際圖片放大、下一張與Escape通過，兩處APK下載仍為正式v1.4.2。只有既有GoatCounter localhost提示，無產品JS錯誤。
- 僅修改紫微介紹HTML與本日誌；不改APK、會員、下載腳本、其他作品或共用lightbox。正式Pages部署與正式展示截圖於上傳後另行核對，證據存於今日紫微 ignored dist/publish-audit/gallery-fix。

---

## 2026-10-13（搜尋入口與作品用途整理）

- 使用者授權直接改善 Google 搜尋入口。保留暖炭黑／暖金版型、個人語氣、作品順序、現有截圖與所有下載／社群／贊助入口，不增加真名、所在地、履歷資訊或 Person schema。
- 首頁及七個作品頁更新搜尋標題、meta description、Open Graph／Twitter 分享文案。以實際用途描述 Windows 圖片批次處理／OCR、Android 食譜／紫微排盤／計步遊戲、台股分析、家庭語音 AI 與動態桌布；移除摘要中的內部版本細節。AI 廚房與紫微頁首短介紹同步，保留會員需求與既有限制，不宣稱預測獲利或未驗證效果。
- 首頁作品預覽、七筆清單、文字、圖片 alt、數量與真實連結改為直接存在 HTML，移除瀏覽器 fetch projects.json 及籠統 fallback。滾動動畫改為漸進增強，沒有 JavaScript 或停用動畫時也能看到完整內容。
- projects.json 仍是首頁作品資料的唯一來源。新增零依賴 scripts/build-home.mjs 與維護說明；後續修改 JSON 必須執行 node scripts/build-home.mjs，並一併提交 index.html。--check 可檢查兩者一致；腳本檢查本機作品頁／封面是否存在並跳脫 HTML 文字。此流程取代舊日誌「只改 JSON 即可」的動態載入方式。
- 八頁 canonical、唯一標題／摘要、單一 H1、索引允許、Analytics／GoatCounter、sitemap XML 與 111 筆站內引用通過；9 段 inline JavaScript 與 JSON-LD 語法正常。原下載連結、全部 Release 讀取腳本與共用 lightbox 相較修改前未變。
- 實際瀏覽器驗證首頁 320／375／768／1280px，以及 AI 廚房與紫微頁 375／1280px，無橫向溢出；首頁七個作品連結完整。以本機 CSP script-src 'none' 阻擋全部腳本，確認七個作品可見、工具箱入口可點及兩處下載備援存在。正常首頁瀏覽器無 console error。證據在網站 repo 外的 E:\小黑的網頁\seo-verification-20261013。
- sitemap 各頁日期反映本次實際修改。沿用 main 根目錄 GitHub Pages 發布方式；正式 build 與公開內容於推送後核對，不把 source push 當作上線證明。
- 未登入或設定 Google Search Console，未提交 sitemap／要求建立索引。網站修正不等於 Google 已收錄或流量已提升；後續需檢查搜尋曝光、點擊、入口頁與下載資料，單憑總使用者／瀏覽量無法評估作品是否吸引人。

---

## 2026-10-14（全站頁尾支持入口改為低調邀請）

- 使用者確認希望把所有「請小黑吃雞腿便當」區塊調得低調。首頁與七個作品頁全數更新；保留原名稱、便當圖片與同一個歐付寶支持網址。
- 將原大圖／整框卡片／大面積按鈕改為小圖、細分隔線、短文案與「請一份便當 →」文字連結；只有連結可點，首頁與 SIGNAL FIELD 不再把整塊卡片當成付款入口。移除「讓我更有動力繼續做下去」、「我要請客」及英文強調行動文案，依首頁／桌布／家庭實驗調整語氣，不暗示支持義務。
- 新增 bento-support.css 作為八頁共用樣式，移除三套重複贊助 CSS 與舊手機覆寫；沿用各頁現有色彩。手機圖為 64×64、電腦 96×64，object-fit:cover 保持內容比例；文字連結有 44px 高點擊範圍與鍵盤焦點外框，保留原下載主行動。
- 本機八頁各測 320／375／768／1280px，共32組：無橫向溢出、文字無截斷、支持連結皆44px、圖片載入且使用cover。支持區塊實測約156–179px；紫微375px由約306px縮到171px，首頁375px由約543px縮到171px。鍵盤可聚焦支持連結並顯示2px外框。
- 八頁共119筆本機引用通過。逐頁比對修改前後，支持區塊以外的body內容、全部原href、作品圖片、SEO metadata、內嵌腳本與追蹤碼均保留；Release讀取腳本、lightbox、projects.json與首頁產生器未變。node scripts/build-home.mjs --check 通過；本次更新sitemap實際修改日期，不需要變更作品清單。
- 驗證程式、量測與畫面存於repo外 E:\小黑的網頁\bento-verification-20261014；不公開付款或私人帳號測試資料，未實際送出付款。沿用main根目錄Pages發布，正式部署與公開內容於推送後另行核對。

---

## 2026-11-03（台股預測 v1.7.6 每月維護）

- 台股預測正式 Release v1.7.6 已發布，下載備援更新為完整 ZIP；保留既有動態 latest 驗證、GitHub 發行頁備援、SEO、其他作品及共用頁尾。
- 專案頁新增 359 個文字模型／14 精選的公開目錄更新、Terra／Haiku 5.5／MiniMax M3.1 Flash 選項、分時／長上下文分級費用提示。說明舊快取遮蔽新清單的修復、原模型選擇及 Key 保留，以及新版搜尋次數回報的相容處理。
- 分析與設定圖更新為 v1.7.6：0050 行情至 11/02，1／3／5 交易日目標 11/03、11/05、11/09；設定為空白 Key，沒有付費 AI 呼叫。頁首 v1.7.0 主畫面範例保留並標示日期，未宣稱勝率或新模型品質提升。
- 本機 Chrome 六種寬度 320／375／520／768／1280／1440 通過，無溢出、壞圖或 JS 錯誤，縮圖比例、兩處下載與 lightbox／Escape 正常。既有 lazy 頁尾圖也完成載入核對，未安裝新的瀏覽器。
- 修改在 E:\小黑的網頁\littleblackmann.github.io-main 既有 checkout 進行，原始 HEAD 與 origin/main 均 4c051fba084f4a999dca7098f4ac2b2d824bf88f，原工作樹乾淨。正式 Pages 與 E 槽最終 commit 驗收紀錄見軟體專案 DEVLOG/2026-11-03-monthly-maintenance.md。


---

## 2026-11-12（小黑的永恆插件管理器休閒專案）

- 本人要求將《魔獸世界：永恆》插件管理器放上個人網頁，並補充格式要與其他作品類似。新增獨立作品頁，沿用深色暖金、置中標題／下載、圓角標籤、分隔線、直向介紹卡與共用低調支持頁尾；標示休閒個人專案。封面為自製SVG概念插畫，明示非實際畫面，不公開本機路徑截圖。
- 介紹Windows工具、選遊戲位置、補裝缺少插件、繁中與可合併修改，明確區分「一鍵更新遊戲插件」和「更新管理器介面（UI）」。從公開GitHub latest metadata驗證固定專案、版本與ZIP名稱後連到最新ZIP，API不可用或資料來源不符時保留GitHub發行頁；不承諾未驗證的遊戲內效果。
- projects.json新增第八個作品並由build-home.mjs產生首頁，原有七個作品與順序保留。產生器增加SVG封面與可指定alt文字支援；sitemap加入新頁並更新首頁日期。
- 本機Chrome headless在320／375／520／768／1280px檢查首頁與新頁，無橫向溢出、封面與卡片正確載入、兩個下載鍵皆可用。實測正常latest、離線、錯誤來源備援及停用JS可見；人工檢視375／1280截圖時修復步驟中code被grid拆成直排的問題，修正後重測通過。九頁本機連結、單一H1、SVG及sitemap檢查和首頁產生器--check通過。
- 本機驗證與截圖在 E:\小黑的網頁\forever-verification-20261112；正式GitHub Pages部署結果以發佈後的交接及魔獸WORKLOG為準。


---

## 2026-11-12（補齊實際管理器截圖、介紹與插件原作者說明）

- 本人指出這頁應延續其他作品流程：由助手自己啟動程式截實際畫面，不應只用插畫；介紹要完整。另明確要求說明整合是為方便整理，第三方插件並非本人開發。已在網站父目錄AGENTS固定此後續工作偏好。
- 實際開啟本機v1.1.0管理器，使用computer-use讀取視窗並保存原始PNG：主畫面與「只檢查」結果，均1042×772。只執行版本查詢，沒有按安裝／更新；本人正在玩遊戲，後續以背景讀取取得結果，未操作或關閉遊戲。截圖沒有造假版本或填入模擬結果。
- 作品頁主圖、首頁封面及分享圖片換成實際畫面，加入檢查結果圖與說明，沿用共用lightbox可放大、下一張、Escape；保留圖片原比例與清晰度。原SVG資產保留但已不作本專案封面。
- 內容擴充為功能、實際畫面、按鈕用途、整合清單、六步安裝、保留修改／舊檔流程、FAQ及系統需求。說明只檢查／遊戲插件更新／管理器UI更新差異、同版仍可同步整合、QuestieDB無獨立設定、管理器ZIP與另下載插件、保留更新基準及快取。
- 頁首醒目說明本人整理的是便利安裝更新流程、清單與部分繁中；Questie／AtlasLoot／DBM等插件皆由原作者開發，不是本人製作。整合清單名稱加入原始專案連結，首頁摘要及OG／Twitter說明同步，不把原插件功能歸為本人開發。
- 本機Chrome 320／375／520／768／1280px首頁／新頁測試通過；另320／375／768／1280px檢查兩張PNG比例、lightbox／下一張／Escape及表格；九頁本機引用／H1、首頁產生器--check、下載／離線／錯誤來源／無JS備援通過。證據在repo外forever-verification-20261112。正式部署及公開頁面的確認另記於共用交接與魔獸WORKLOG。


---

## 2026-11-12（v1.1.1 更新檢查與下載同步）

- 本人要求確認自己更新後朋友能正常取得，並明確要求修正後發布到個人網站、所有下載入口同步。管理器已發布v1.1.1；公開latest、舊版偵測、exe與朋友ZIP實際匿名下載、GitHub digest及SHA256SUMS逐一核對一致。
- 作品頁補上v1.1.1修正、自動重開的舊版第一次升級限制、實際測試範圍，以及新增插件須先發布catalog才會傳給朋友的說明。兩種更新按鈕與原作者歸屬保留；首頁摘要由projects.json同步產生。
- 頁面兩個下載按鈕共用同一最新正式版查詢，加入no-store避免沿用瀏覽器快取，腳本URL增加版本參數。當API不可用、回傳錯誤來源或停用JS時，回到同一GitHub latest發行頁，不指向過時ZIP；實際本次對應XiaoHeiForeverUpdater-v1.1.1.zip。
- 五種寬度320／375／520／768／1280首頁與作品頁、兩個下載入口、離線／錯誤來源／停用JS備援、四種寬度的圖片比例／lightbox／下一張／Escape通過；首頁產生器--check及diff空白檢查通過。驗證在E:\魔獸世界-永恆\_codex-backups\updater-audit-20261112-232021\website-checks。
- 嘗試以不要求前景焦點的方式開新版並用computer-use背景擷取，但全螢幕遊戲遮住擷取內容，未保存或公開該畫面，也未搶焦點或操作遊戲。保留原本兩張真實v1.1.0截圖及版本標示，頁面明示截圖版本與新版按鈕用途相同，不把舊畫面冒充新版。
- 管理器驗證：30項單元測試、5項打包版朋友更新情境、真正PyInstaller換檔後重新開啟，以及公開catalog／作者正式ZIP對既有安裝副本的整套升級（16成功／0錯誤，再查0待更新）。正式插件與WTF未改；不是朋友電腦或遊戲內驗收。對應管理器source commit bd87696，release v1.1.1；網站正式部署commit與公開驗證另記於魔獸WORKLOG和共用HANDOFF。


---

## 2026-11-13（v1.1.2 舊版原版比對檔自動補取與標題精簡）

- 本人用全新解壓的v1.1.1按遊戲插件更新，5項跨版本升級因管理器沒有舊版原版ZIP而被保留。修正管理器首次接手既有插件時的流程：查作者正式歷史版、核對同版本／TOC／完整性後補基準，再保留繁中與個人修改升級；找不到可信原版或衝突仍保留現況。只檢查不寫入基準。
- 本人要求刪除標題下方「缺少自動安裝」「保留本機修改」，v1.1.2只顯示遊戲名稱與版本。原有功能與不同更新按鈕保留。管理器source commit47ac5ed；正式v1.1.2已發布，公開exe／ZIP及SHA、1.1.1偵測新版本均通過。
- 新增6項回歸／來源測試，連同既有共36項通過；全新無基準的既有插件副本、公開catalog與作者正式ZIP完整16成功0錯誤、再查0待更新。本人本機原本被擋的BBF／Leatrix／ZoneInfo／DBM核心／五人模組也5項更新成功，WTF、其他插件及未升版套件hash一致。不是朋友機或遊戲內實測。
- 實際開啟正式v1.1.2，以computer-use擷取1042×772主畫面及只檢查結果：標題已精簡，0待更新／0需查看。換上首頁封面、作品頁主圖、結果圖及OG／Twitter，保留原圖比例與lightbox；舊圖保留作歷史資產，不冒充新版本。截圖只操作查版；沒有操作遊戲。
- 作品頁新增新版修正、原版比對檔用途、無法補取時保留現況FAQ與實際驗證範圍；首次v1.1.0自動重開限制及原作者歸屬仍保留。兩下載鍵維持同一已驗證latest資產與備援，不寫死舊版URL。
- 本機5寬度首頁／頁面／下載、離線／不可信來源／無JS備援，4寬度兩圖比例／放大／下一張／Escape通過，首頁產生器--check與diff檢查通過。截圖與測試證據在E:\魔獸世界-永恆\_codex-backups\baseline-recovery-20261113-002347；正式Pages與公開驗證另記於魔獸WORKLOG／共用HANDOFF。
- 本人要自行測試1.1.1→1.1.2自動重開，故桌面exe保留1.1.1供本人按內建更新；沒有偷換桌面二進位而聲稱本人升級測試成功。E槽正式exe及根目錄分享ZIP已換1.1.2。


---

## 2026-11-13（v1.1.3 限流處理、下載不依賴訪客API額度與冒險封面）

- 本人一鍵更新後三組DBM顯示HTTP403；實際GitHub回應remaining=0／limit=60，確認查詢額度耗盡。此前連續驗證也共用此網路額度，不能把每次當成插件損壞。管理器v1.1.3加入5分鐘公開metadata快取、尊重重試時間的共享cooldown，以及同一作者官方release／expanded_assets頁備援，仍核對URL／tag／精確大小／SHA256，無憑證或第三方代理。45項測試通過，API額度0的三DBM及manager/catalog實際查詢成功；正式桌面v1.1.3查版0待更新／0需查看，settings保留。無基準隔離遷移15項處理＋保留1項較新QuestieDB、0錯誤，未降版。不是朋友機／遊戲內實測。
- 網站新增forever-addon-latest.json，只含已正式上傳並逐bytes／SHA核對的v1.1.3 ZIP公開下載資料；JS先讀同站描述檔，不用每位訪客都打GitHub API，該檔失敗才查API，最後退回latest發行頁。release_tools產出website-release.json、發布說明固定後續每版驗證後同步描述檔。資料不含個人路徑／token。Runtime source/tag2877148，發布工具後續commita3e5596。
- 本人指出首頁管理器截圖當封面缺乏吸引力，明確要求換圖。使用內建image_gen產生暗金羅盤、地圖、任務標記、戰利品與遠景城堡的冒險封面，原始PNG1672×941，儲存images/projects/forever-adventure-cover.png；不把生成封面冒充真實程式。提示詞與模式存於魔獸本次audit/image-prompt.txt，原圖留在Codex generated_images。
- 首頁八項順序／版型不變，只有本作品封面與其縮圖亮度覆寫以保留暖金色；封面同步作品hero及OG/Twitter，明示封面示意。作品「實際操作畫面」保留真正v1.1.3主畫面與查版結果兩張：1042×772及1046×1046，工具原始格式是JPEG，使用.jpg副檔名，沒有把修改過的畫面充作實測。本人調高視窗後的結果圖可看到三組DBM正常版本與0需查看。
- 作品頁補限流處理及不同於缺原版比對檔的FAQ，保留1.1.0首次重開限制、原作者歸屬與插件安裝流程。只檢查沒有更新遊戲插件，QuestieDB1.0.16較新時保留，網站如實說明。
- 本機HTTP preview五寬度320／375／520／768／1280首頁與頁面無溢出；下載在完全封鎖GitHub API時仍兩鍵v1.1.3、API呼叫數0；同站失敗→API備援、雙失敗／錯誤來源→latest頁及無JS通過。三張圖比例與lightbox下一張／Escape通過，首頁產生器--check及9頁本機引用／單H1通過；人工檢視375／1280首頁新封面。
- 後續發布結果與公開驗證記於魔獸WORKLOG／共用HANDOFF；證據E:\魔獸世界-永恆\_codex-backups\github-rate-limit-20261113-005527。桌面exe已直接修正1.1.3並保留設定，不將手動部署冒稱使用者完成自動更新測試。


---

## 2026-11-13（v1.1.4 作者說明與使用介紹整理）

- 管理器右上角新增簡短免責聲明，說明整合插件由各原作者製作，本人僅整理方便下載與更新的非官方懶人包；下方放上可點擊的個人作品頁網址。
- 依本人新要求，專案頁移除維護紀錄、測試數字與實作細節，完整改讀安裝步驟、按鈕用途、整合插件、更新提醒和常見問題；隨附使用說明與README同步整理。製作者紀錄留在工作日誌與維護文件，不放進介紹區。
- 保留冒險封面與真實操作示例、原作者連結、不同更新按鈕及舊管理器無法重開時的簡單處理方式。新版右上角資訊以文字說明；本人遊戲開啟，未搶焦點補截新版畫面，也未把舊圖假稱新截圖。
- 正式v1.1.4已發布，下載檔與分享包核對一致後同步同站版本描述；下載描述跟隨腳本版本參數，避免沿用舊版本資料。維持同站下載優先與發行頁備援。
- 本機手機／桌面排版、圖片放大、下載與備援已檢查；公開部署核對結果另記在專案工作日誌。沒有修改遊戲插件或角色設定。

---

## 2026-11-13（v1.2.1 魔獸風格介面與新版實際截圖）

- 本人測試本機版本後明確授權正式上傳。作品介紹新增石紋、金屬框、金色標題與暗紅按鈕的介面說明，仍以選遊戲位置、安裝更新和日常操作為主。
- 舊版介面圖片全部替換為真正v1.2.1版本檢查畫面及免責聲明小視窗。主畫面只留免責聲明入口，網站連結收在說明視窗內；保留作者歸屬及兩種更新按鈕的用途。主畫面1443×1260、說明窗600×350，維持原始比例及點擊放大。
- 首頁摘要同步新介面特色；依既有偏好保留暗金冒險封面，沒有把生成封面冒稱實際畫面。兩個下載鍵同步已正式發布並匿名下載核對的v1.2.1 ZIP。
- 本機手機／桌面、圖片比例及放大、下載和備援已檢查。正式Pages版本與公開核對結果記於魔獸專案工作日誌；沒有更動遊戲或角色設定。

## 2026-11-13（永恆管理器搜尋入口檢查）

- 本人詢問作品頁是否像其他分頁有做Google搜尋設定。確認公開頁／robots／sitemap皆200、沒有X-Robots-Tag或頁面noindex，canonical正確、已列入sitemap且首頁有靜態連結；沿用其他作品相同的基本SEO方式。
- 將較籠統的「休閒個人專案」搜尋標題改為「小黑的永恆插件管理器｜魔獸世界永恆插件下載與更新」，同步摘要與OG／Twitter，清楚描述實際用途並保留第三方作者歸屬。沒有加入關鍵字堆疊、虛構評分或SEO宣傳區塊；body、圖片、下載與腳本完整不變。
- Google實際site:完整頁面查詢目前顯示無符合文件；這不能作為未索引的最終證明。先前紀錄尚未完成Search Console提交，本次未登入該後台／提交索引，不把metadata改善宣稱成已收錄或保證排名。九頁唯一標題／摘要、H1、canonical、sitemap與首頁入口已核對。

## 2026-11-13（分享預覽更新）

- 本人傳 LINE 連結時看到舊版白色介面，要求預覽換成最新魔獸風格。作品頁的 Open Graph 與 Twitter 分享圖片改用真實 v1.2.1 深色介面截圖；首頁與作品頁原有冒險封面維持原樣。LINE 舊訊息或既有網址可能保留預覽快取，更新後需再用新訊息測試，不能保證既有訊息立即刷新。

## 2026-11-13（調整永恆管理器下載區）

- 依本人要求，移除作品頁底部「查看 GitHub 專案」連結，保留兩個 Windows 下載入口及插件作者來源連結。下載次數使用既有 GitHub Release 資產統計查詢，不在公開頁面顯示。


## 2026-11-14（永恆插件介紹與原作者：本機待發布）

- 本人要求在第八個永恆作品內點入插件介紹，不新增首頁第九個作品；涵蓋目前全部插件，並說明本整合的繁中與便利調整。已新增projects/forever-addons.html，管理器頁原列表改為精簡介紹與新頁入口，兩頁可互相返回，首頁projects.json/index.html保持8件且未變。
- 對照當前PACKAGES23組、37個第三方插件/附屬目錄，加上XiaoHeiAddonHub共38個遊戲AddOns目錄全部覆蓋；另介紹Windows管理器，共2個小黑整合工具。AtlasLoot9個模組、DBM核心4個/地城2個/團隊世界首領2個、ShortestPathForever與ForeverCore都逐項附用途、作者/發行維護與官方來源，不將共用資料庫誤稱一律沒有設定。
- 作者資訊交叉核官方發行TOC與作者頁/metadata。Lueur採Armytille；小地圖抽屜TOC寫You，改用官方作者Odigo而非誤記本人作品；ForeverLootSparkles註作者Ashtar Senior與專案維護conoar；What’s Training?用作者實際whats-training-forever官方頁（同project1701676），避免舊placeholder來源頁不好開。AtlasBIStooltips未另標原作者，清楚寫隨附模組/發行維護而非猜作者。
- 每張卡片有用途、原作者/維護者、作者頁/官方下載及本整合實際調整，區分作者原生繁中與本機補翻，將優化定位為安裝/更新/中文入口操作流程，未虛稱全插件為本人開發或未量測的效能提升。按任務升級、地圖採集探索、戰鬥副本、背包拍賣、聊天日常分類，支援搜尋名稱/用途/作者/子模組，套件模組可展開。保留作者原版權利與支持作者入口。
- QuickChannels及後續7組新配套/插件共8組標「下次整合加入」，不宣稱尚未公開的本機版本已在下載包。官方原版連結說明不含本整合額外中文與總入口，指引選Forever版本；沒有公開測試數、API/hash/內部維護步驟。
- 內容資料projects/forever-addons.json為白名單公開介紹，scripts/build-addon-guide.mjs產靜態HTML且可--check；配套CSS/JS與sitemap同步，既有冒險封面標示示意，分享圖沿用真實v1.2.1管理器圖，未新增假程式截圖。
- 驗證：資料23/37與本機清單逐一對上、各模組作者/用途/來源完整；唯一H1/ID、相對連結/anchor/JSON-LD/sitemap、兩生成器check及diff check通過。實際IAB瀏覽桌面與375手機，另測320/768無橫向溢出；DBM-VPVEM搜尋找到核心卡並展開子模組，無結果/清除搜尋/分類點擊重置搜尋均過，主頁→新頁→返回導航通過。主頁兩下載鍵仍指向公開v1.2.1，未改版本描述或下載。
- 證據：E:\魔獸世界-永恆\_codex-backups\website-addon-guide-20261114（官方作者與本機清單、桌面/手機截圖）。本機預覽http://127.0.0.1:8766/projects/forever-addons.html，HTTP server會話20955暫留供本人看。本次只有本機工作檔，沒有commit/push/Pages部署或遊戲變動，等本人週四通知再隨累積修正處理；屆時依正式收錄清單更新upcoming標記並重新產頁。

## 2026-11-14（網站先發布，插件更新繼續暫緩）

- 本人明確解除網站暫緩，授權先發布第八作品內的完整插件介紹子頁。此授權僅限網站；本機管理器1.2.2、23組pending catalog與插件/繁中修正均不發布，仍等本人週四通知，不建立排程。
- 發布範圍為forever-addon-manager.html入口、forever-addons.html/css/js/json、build-addon-guide.mjs與sitemap；首頁仍8作品，公開下載描述檔維持1.2.1。8組尚未公開項目保留「下次整合加入」，原作者與本整合中文/便利調整分別標示。
- 本次發布前兩生成器--check、JS語法及diff check通過；沿用當次已完成桌面/手機與搜尋導航驗證。GitHub Pages使用main根目錄，發布後核對對應commit建置及線上資產再結案。

## 2026-11-14（v1.2.2 正式整合與網站下載同步）

- 本人明確授權本輪插件管理器提前發布，並再次要求網站下載點一起更新。管理器v1.2.2及23組catalog已公開；網站同步release_tools產出的、已匿名下載核對過的forever-addon-latest.json，上下兩個Windows下載鍵均指向XiaoHeiForeverUpdater-v1.2.2.zip，script query更新為20261114-122。
- 主畫面及分享OG/Twitter換成真正v1.2.2執行檔的新版截圖forever-manager-v122-main.jpg（1160x940），畫面取自正式遊戲位置的「只檢查」，結果0可更新/0需查看；聲明窗使用同一正式binary擷取的forever-manager-v122-disclaimer.jpg（600x350）。僅JPEG轉檔，沒有生成或改造UI。首頁/hero仍依偏好用冒險示意，首頁維持8作品。
- 插件介紹23組/37第三方模組維持完整作者與用途，8組新收錄項移除下次加入標記，改成已收錄並提示舊版先更新UI再更新遊戲插件。主作品頁加簡短給使用者看的本輪更新及操作順序，無製作者測試報告。
- 375手機與1280桌面確認無橫向溢出、兩下載鍵皆1.2.2、主圖/聲明圖原始比例與lightbox/下一張/關閉、主頁與子頁導航正常；兩個產生器--check、H1/ID/本機引用及diff檢查過。下載JS在隔離程式環境模擬GitHub API封鎖時仍使用同站1.2.2描述，全部網路失效時保留latest頁備援。
- 管理器公開source/tag目標51575a2e1f6ac70d8f21e7c1d4e57d52a234c49e；發布與遷移詳細證據記在魔獸專案日誌。本站這次只發布圖片/介紹/版本描述，不公開任何遊戲設定、baselines或私人日誌。網站推送後另核對對應Pages建置及公開資產。

## 2026-11-14（v1.3.0 更新內容提醒與網站同步）
- 管理器130已正式發布並匿名下載核對；網站描述檔採release_tools的已驗證website-release.json，兩個Windows下載鍵指向v1.3.0。這次也接續完成先前123未部署的網站同步，不另發布舊123頁。
- 介紹更新為主動提醒、每批只提醒一次、手動查看更新、需要先升級程式的引導。新用詞「更新管理器程式」，對舊版保留原按鈕名稱說明；產品文字不加入製作者驗證過程。
- 真正E槽130執行檔擷取main1160x940、news760x660、disclaimer600x350，使用forever-manager-v130-*新檔名同步主頁與OG/Twitter。新增更新內容視窗圖；首頁/hero冒險示意與8作品、23組/37第三方模組作者介紹維持。
- 主圖取自真實「只檢查」0更新0需查看；更新內容圖為本人現有插件齊全時的本次改善，未偽造缺少插件。僅原始PNG轉JPEG。兩生成器check、圖片存在/尺寸/比例、唯一ID、兩下載鍵、API封鎖仍同站描述/全離線latest備援皆過。CSS與lightbox未修改，沿用既有手機/桌面布局；本輪尚未重新瀏覽器視覺驗收，不宣稱已完成。
- GitHub Pages部署後核對同commit built及公開HTML/JSON/3張圖片與下載描述；維修及遊戲插件驗證詳永恆WORKLOG與release-1.3.0-20261114證據。

## 2026-11-17（AtlasLoot1.4.1修正與v1.3.1下載同步）
- 本人要求立即修復所有使用者可能遇到的AtlasLoot繁中更新衝突。本輪管理器131/source a33bfd541a972476dc59d6dab314338aa1314046及修正catalog已公開；匿名下載exe/ZIP/sums與雜湊/CRC已驗，舊公開130 runtime實際連新catalog及作者141下載，隔離升級成功且重按0。
- 網站採當次release_tools已驗證website-release.json，兩個Windows下載鍵同步131；作品頁更新修正說明，122以上使用者只需退出遊戲後按一鍵更新遊戲插件，不需刪除插件或設定。
- 本次僅修正整合資料、沒有改介面操作，保留標示實際130的既有主圖/提醒/聲明圖（亦作OG），不把舊圖改標成131。本人正在遊戲且已說稍後才關，避免為新截圖搶遊戲焦點。首頁/hero、8作品、完整作者/用途介紹不變。
- 兩生成器check、diff檢查、兩下載鍵在API封鎖時同站131/全部離線latest備援通過；未新增CSS/DOM布局/圖片改動，沿用既有布局，不宣稱本輪重做瀏覽器手機/桌面視覺驗收。發布後另核Pages同commit built與公開HTML/JSON/引用資產一致。

## 2026-11-18（永恆插件推薦搜尋入口）

- 依本人要求改善自然搜尋。管理器頁繼續服務下載與更新，原有子頁改成「魔獸世界永恆插件推薦」，同步頁首、搜尋摘要、分享資訊與結構化資料。頁首增加 Questie、AtlasLoot、DBM 的用途與入門選法，連到原有作者與下載資料；第八作品的入口和兩頁 sitemap 日期同步。
- 保留現有 23 組／37 個第三方插件與模組介紹、作者歸屬、現有封面與截圖。首頁仍為八件作品，管理器下載描述維持 v1.3.1。
- 本機 Chrome 驗證 320、390、1280px 的版面寬度、圖片載入、兩頁跳轉與三個入門項目的錨點；有搜尋條件時，點入門連結可清除篩選並顯示正確插件。GitHub API 封鎖時，兩個 Windows 下載鍵仍取得同站 v1.3.1 描述。兩生成器、JS 語法和 diff 檢查通過。
- Search Console 起始紀錄來自本人截圖：管理器頁查詢「魔獸世界永恆插件」共有 62 次曝光、9 次點擊、14.5% 點閱率、平均排序 2.9。該數字僅適用截圖當時的頁面、期間與查詢篩選；「推薦」另行追蹤。


## 2026-12-07｜永恆管理器 v1.3.7 與三款 PvP 插件

- 更新作品頁下載、分享預覽及 Windows 實際隔離示範畫面。插件介紹新增戰場與野外 PvP 分類，逐項列作者、用途、適用場景和遊戲內設定指令。
- 390px、1280px 核對圖片比例與放大。封鎖 GitHub API 時，兩個下載鍵都取得同站描述的 v1.3.7 分享 ZIP。
