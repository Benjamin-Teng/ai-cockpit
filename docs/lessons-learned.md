# AI Agent Cockpit 封存紀錄：技術、決策與踩過的坑

> **封存日期**：2026-12-19。最後版本 v0.1.6（2026-10-11）。之後不再維護。
> 這份文件寫給之後做類似專案的人與 AI：哪些做法值得沿用、哪些坑會在別的專案重演。
> 細節的權威來源仍是 repo 內的 `openspec/specs/`、`docs/adr/`、`openspec/changes/archive/`；
> 每段落點寫在文中，要深究時去讀原件。

## 1. 專案是什麼

本機執行的儀表板，讓一個人同時盯多個 AI coding agent。資料來源是終端機多工器 HERDR（Windows 端與
WSL 端各一個 runtime），Cockpit 對它**完全唯讀**：把 pane 投影成「Project → Pipeline（Stage）→
Workstream → Task」的看板，提供即時輸出、檔案與 git 檢視、agent 自行回報進度的 HTTP 端點、桌面通知，
並依 repo 內的 OpenSpec 進度自動移動卡片。

- 開發期間：2026-09-13 ～ 2026-10-11，23 個 OpenSpec change，v0.1.0 ～ v0.1.6 共 7 個 release。
- 沒做完、也不會再做的：按鈕直接對 AI 下指令（需要 HERDR 寫入，會推翻 ADR-0001）、自動更新加獨立簽章、
  Authenticode 程式碼簽章、Tauri 包裝。

## 2. 技術組成

| 層 | 用了什麼 | 備註 |
|---|---|---|
| 語言與建置 | Rust 2024 edition、cargo workspace 六個 crate | 工具鏈釘在 `rust-toolchain.toml` |
| 非同步與網頁 | tokio、axum 0.8（含 WebSocket） | 只聽 `127.0.0.1`，檢查 `Host`／`Origin` |
| HERDR 協定 | 自寫 `herdr-client`：NDJSON over Unix socket／named pipe／子程序 stdio | WSL 端經 `wsl.exe -e nc -U <socket>` |
| 終端輸出上色 | `vte` 解析 ANSI | 後端轉成帶樣式的片段推給前端 |
| Markdown | `comrak` | 檔案檢視；PDF、HTML 交給瀏覽器（sandbox iframe） |
| 目錄走訪 | `ignore`（尊重 `.gitignore`） | |
| git | 直接呼叫 `git` 子程序，argv 由 sealed 查詢型別組裝 | 不用 libgit2，Windows 與 WSL 用同一套 |
| 前端 | 無框架原生 ES modules，`include_str!`／`include_dir` 內嵌進執行檔 | 整頁重畫（ADR-0004） |
| 桌面化 | `cockpit-launch.exe` 以 Chrome／Edge `--app` 開獨立視窗，關窗即結束後端 | 先不用 Tauri（ADR-0005） |
| 發版 | GitHub Actions：`ci.yml`、`release.yml`（rc 演練＋正式 tag）、`pages.yml`（官網） | Inno Setup 安裝檔＋zip＋`SHA256SUMS.txt` |
| 自動更新 | `ureq`（rustls）查 `releases/latest`，比對 SHA-256 後啟動安裝檔 | 沒有獨立簽章，見第 7 節 |
| 介面語言 | 自寫 `i18n.js`，依瀏覽器語言與時區選英文或繁中 | 官網共用同一套做法 |

## 3. 值得沿用的架構做法

1. **用 crate 依賴方向把邊界做成編譯錯誤**（ADR-0003、0006、0007）。`cockpit-core` 不依賴任何 HERDR 型別，
   `cockpit-herdr` 是唯一同時看得到兩邊的翻譯層；`cockpit-files`、`cockpit-git` 是純邏輯 crate，不知道 HTTP。
   新增一個能力只動該 crate 加 `cockpit` 一處註冊點。
2. **「只能讀」由型別系統保證**：`herdr-client` 的 sealed `Request` trait 只實作三個唯讀 method；
   `cockpit-git` 的查詢也是 sealed 型別，呼叫端拼不出任意 git argv。呼叫端想違反也編譯不過。
3. **兩層模型**：Runtime 層（外部系統說的事實，經翻譯）與 Domain 層（自己認定的進度）嚴格分開，
   唯一接點是 `RuntimeBinding`。外部系統改版只影響翻譯層。
4. **snapshot＋事件流＋定期重拿**的驅動器：連上後先等事件流靜默再取 authoritative snapshot，
   事件提到不存在的物件就判 Drift 重拿，另有定期重拿兜底。外部事件流不可信時這套能自癒。
5. **後端每次推整張狀態**（ADR-0004）：內容相等不推、50 ms 合併。前端邏輯極簡，代價是要處理
   「整頁重畫丟狀態」（第 6.4 節）。
6. **可程式化的預覽 fixture**：`cargo run -p cockpit --example ui_preview` 用假資料起完整畫面，
   截圖、設計審核、瀏覽器驗收腳本都打它，不需要真的 HERDR。
7. **狀態檔帶版本號、載入時遷移**（v1 → v4），讀到未來版本就拒絕啟動，不猜。
8. **agent 自行回報進度**：agent 在 pane 裡打 `POST /api/agent/...`，Cockpit 以 pane 身分判定是哪張卡，
   比解析終端輸出或用 LLM 猜可靠。

## 4. 開發流程上的收穫

- **OpenSpec＋SDD 的節奏**：每個 change 先 brainstorming → proposal／design／tasks → 逐 task 派 subagent
  實作與審查 → 整支分支最終審查 → squash 併回 → archive。每個 change 的 `sdd-ledger.md` 記下每個 task 的
  審查結論與延後項，事後追「為什麼這樣做」很快。
- **最嚴重的缺陷是審查抓到的，不是測試**：本專案最嚴重的幾個缺陷（第 6.1 節前兩條、第 6.5 節第一條）
  全是合併前的 Opus 整支審查抓到的；它們的共同點是「每個 task 的 diff 單看都對，跨 task 才錯」。
  逐 task 審查之外一定要有整支審查。
- **外觀另開一個審查座位**：改外觀時派 fresh subagent 載入 `frontend-design` skill，對照多種寬度的截圖審核；
  設計文件已定的部分不列 finding，要改設計文件的建議交使用者。
- **瀏覽器驗收腳本**（`docs/research/**/*-check.js`，約 20 支）用 CDP 驅動 headless Chrome 打 ui_preview，
  每個 change 留一支。代價見第 6.6 節：固定 port、內嵌資產、PID 判殘留。
- **公開 repo 前的去識別化**：`docs/research/2026-10-02/deid-check.js` 掃工作區與整段歷史；
  詞表放 repo 外的 `.deid-terms`。截圖要逐張看圖，只 grep 文字會漏。
- **發版先推 rc tag 演練**，綠了才推正式 tag；release workflow 檢查 CHANGELOG 標題是否已填日期。
- **對使用者先白話再問取捨**：使用者不熟 Rust 與系統術語，選項要先解釋名詞與後果，再問要哪個。

## 5. 通用經驗法則

第 6 節的坑大多綁著某個工具的某個版本，工具改版後細節就會過時。從中歸納出來、換工具也成立的是這幾條：

1. **用某個功能或旗標做測試之前，先確認它的保證範圍**：旗標名稱常比實際保證寬，查文件或原始碼確認。
2. **依賴某個欄位或行為之前，在真機、在每個會跑的版本各量一次**，寫進設計前提時附上量過的版本。
3. **exit 0 不是證據**：驗效果不驗回傳值；結束碼單獨看，接管線會被吞；不可逆操作先在副本演練。
4. **檢查回報 0 命中時，先放一個已知會命中的樣本**，確認檢查本身有在作用。
5. **跑驗證前先問：這個工具會不會改變我要觀察的狀態？** 測試要打到剛改的東西（預編執行檔先重建）。
6. **測試會碰真實環境時，先證明隔離成立再往下做**；不是自己起的程序只回報、不砍。
7. **「偶發」先找共享資源與時序**（固定 port、PID 重用、解除阻塞與檢查的先後），插延遲重現後再修；本機綠不等於 CI 綠。
8. **防護檢查副作用的實際目標**，不檢查資料的擁有者或來源。
9. **判定與寫入用同一份事實、在同一把鎖內**；一條規則只存一處；隱含預設取自可編輯定義時，編輯前先補成明確紀錄。
10. **呼叫子程序先問三件事**：經不經 shell、失敗會不會報錯、子程序繼承了什麼（handle、環境、目錄）。
11. **跨 task 的缺陷只有整支審查看得到**；去識別化每種媒介（文字、圖片、歷史）各檢一次。

## 6. 踩過的坑

格式：**機制**（換個檔名、指令也認得出來的那一層）→ 判別 → 對策。粗體標題的都是「不報錯的錯誤」。

### 6.1 狀態、投影與並行

- **用落後的投影做授權檢查會放過剛寫入的狀態**。投影經合併窗才更新，「讀投影判斷 → 呼叫 service 寫入」在窗內
  用舊事實放行；「要寫哪一筆」也是判定。對策：把判定依據傳進 service，在同一把寫入鎖內對 Domain 重驗。
  警訊：測試為了等投影追上而加等待，等於讓測試遷就缺陷。
- **「沒紀錄就用預設」而預設取自當下定義，編輯定義時沒紀錄的項目被靜默搬走**。遷移迴圈只跑紀錄表，
  新建的資料全都沒紀錄，所以這是最常見情況。對策：編輯前先把所有項目以舊預設補成明確紀錄，再一起遷移。
- **防護檢查「資料屬於誰」，副作用卻由「資料指向哪裡」決定**。例：只對已連線 runtime 的 pane 執行 git，
  但 Windows pane 的 cwd 可以是 `\\wsl.localhost\...`，照樣把停止的 WSL 開機。對策：在推導出目標之後檢查目標本身，
  用不會觸發副作用的探測（`wsl.exe --list --running`）。
- **背景工作用自己的 `last_sent` 去重，會不自癒地丟結果**（A→B→A 時 domain 丟掉結果而 `last_sent` 沒變）。
  去重依據改用 domain 內的現有值。
- **偵測與寫入之間歸類可能改變**：寫入服務在鎖內比對整個歸類（repo、worktree、root），不符就當無結果。
- **前端複算後端規則來比對，後端規則一改就永久誤報**。對策：改後端規則前 grep 前端複本，改由後端回傳結果欄位。

### 6.2 串接外部系統的 API

- **schema 宣告的欄位可能永遠是預設值**：看起來像修訂號、版本、計數的欄位，反序列化成功，值卻從來不變。
  依賴某欄位「會變」之前先對真機量；能自己算的（內容雜湊、字串相等）就自己算。
- **事件訂閱可能重播舊事件，而且晚於 snapshot 到達**，合併後的狀態靜默倒退。任何「snapshot＋事件流」合併都要假設
  事件流會送來比 snapshot 舊的狀態；對策是連線後等事件流靜默再取 snapshot，並定期重拿兜底。
- 外部系統的行為以真機觀察為準，不以 schema 或文件推論；不同版本可能行為不同，升版後重測。

### 6.3 Windows、WSL 與子程序

- **`wsl.exe -d X -- cmd` 會經 shell**（引數被展開，可注入）；一律 `--exec`。**`--cd` 路徑不存在時靜默退回 `/`**；
  改用目標程式自己的目錄旗標（`git -C`）並驗證。
- **`wsl.exe` 呼叫巢狀 `setsid -f bash -c` 背景啟動，約四次一次行程憑空消失**（exit 0）。內層 `bash -c` 整條要自己加
  `</dev/null >/dev/null 2>&1`。
- **Windows 經 `\\wsl.localhost` 看 Linux 符號連結是無法跟隨的 reparse point**：canonicalize 失敗、指向資料夾也看成檔案。
  要判斷連結目標只能在 WSL 端解析。
- **驗證工具本身會把停止的 WSL 開機**（任何 `wsl.exe -d` 或 UNC 存取）。驗「不會開機 WSL」時，觀察窗內不跑碰 WSL 的工具。
- **Windows spawn 的長命子程序會繼承呼叫端給父程序的 stdout pipe**：父程序 exit 0，擷取輸出的呼叫端卻卡到孫程序結束。
  spawn 前以 `SetHandleInformation` 清掉自身三個標準 handle 的 `HANDLE_FLAG_INHERIT`。
- **UNC 讀檔卡住會讓程式關不掉**：`#[tokio::main]` 的 runtime drop 會無限期等 `spawn_blocking`。讀檔包逾時，
  `main.rs` 手動建 runtime 並用 `shutdown_timeout`。
- **Windows 上 `git rev-parse --show-toplevel` 不 canonicalize**，CI runner 的 8.3 短名讓路徑比對失敗；比對前先 canonicalize。
- 子程序一律加 `CREATE_NO_WINDOW`，不與 `DETACHED_PROCESS` 併用（ADR-0002）。
- **測啟動器時改 `ProgramFiles` 藏不住已安裝的 Chrome**（子程序依 `ProgramW6432` 重算），會在使用者桌面開真視窗。
  用專用環境變數指向假瀏覽器；萬一開出真視窗，只關自己起的後端，不砍 Chrome。

### 6.4 前端（整頁重畫架構）

- **整頁重畫會丟掉只存在 DOM 上的狀態**：內層捲動位置歸零、旁路更新（直接改 DOM 的連線燈號）被蓋回預設。
  捲動位置在換樹前記下、換樹後寫回；旁路狀態存模組變數。「間歇點空」「flaky」先懷疑它。
- **新增第三個列舉值時，舊的 `===` 二選一判斷把新值歸錯邊**，切換當下被同步 DOM 遮住、下次重畫才現形。
  新增值時 grep 舊值的比較逐一檢查；驗收要有「停在新值＋重畫」。
- **「貼底跟著走」在捲動容器自己變矮時永久失效**（多一行提示就把距底撐過門檻）。切換會改尺寸的節點前先記下是否貼底，切換後補捲。
- **滑鼠操作沒聚焦元素時，之後的程式 `focus()` 被 Chrome 判成 `:focus-visible`**，外框殘留。依最後輸入方式傳
  `focusVisible: false`，不可無條件傳（鍵盤操作會失去外框）。
- **父頁面看不到 iframe 內的互動**：`pointerdown` 不冒泡，iframe 之間移焦點父頁面收不到任何事件。
  只能 window `blur`＋activeElement 條件式輪詢；驗收要測兩個 iframe 互點。
- **文字回應不帶 charset 會被繁中 Windows 的 Chrome 當 Big5 解碼**（亂碼是罕用 CJK 夾 `�`）。確定 UTF-8 才帶
  `charset=utf-8`，不確定就不帶，讓檔內宣告決定。

### 6.5 git

- **porcelain 的 `git diff`（工作區側）即使加 `--no-optional-locks` 仍會重寫 index**、搶 `index.lock`，只有 `status` 守這個旗標。
  輪詢式唯讀工具改用 plumbing：`diff-files`、`diff-index`。
- **對衝突中的檔案 `git diff` 輸出 `diff --cc` 三方格式**（exit 0），unified 解析器會誤判。要一般 diff 就以 HEAD 為左側。
- **`for-each-ref` 的 `%(*objecttype)` 剝 tag 深度隨 git 版本而異**（2.43 只剝一層、2.50 剝到底）。依賴 git 輸出格式細節的判定，
  Windows 與 WSL 兩端各實測。
- **在 repo 子目錄建暫存 repo，`git init` 失敗後的 add／commit 靜默落到外層 repo**。暫存 repo 建在 repo 外，先驗
  `rev-parse --show-toplevel`。
- **git-filter-repo 有多種 exit 0 卻沒生效的寫法**（單欄 mailmap、指向 tree 的 ref、`#` 行與 BOM、PNG 被跳過），而且結束即 gc。
  改寫前整份備份、在副本演練、用獨立掃描驗證。

### 6.6 測試、CI 與工具

- **前提檢查在解除阻塞之後才取樣，CI 負載下偶發失敗**。前提要在 send／notify 之前存成變數；插入人工延遲可穩定重現。
- **測試假伺服器在 accept 時就登記連線，早於收到第一行**；輪詢只算已收到行的連線。
- **CI 用未釘版本的工具鏈比本機新，新 lint 讓 `-D warnings` 只在 CI 失敗**。釘 `rust-toolchain.toml`。
- **gate 接管線後結束碼被吞**（`gate | tail` 恆 exit 0），`&&` 鏈照樣 commit／push。gate 單獨跑看 exit，或 `set -o pipefail`。
  `openspec archive` 新增 capability 時 `## Purpose` 下缺空行（MD022），archive 後先跑 markdownlint。
- **驗收腳本跑的是已編好的執行檔，前端資產內嵌**：改了 assets 沒重建＝驗舊版、假 PASS。
- **驗收腳本寫死 port**，兩個 session 同時跑會互撞，像 flaky；**收尾用 PID 判殘留會誤報**（PID 重用、剛 taskkill 就查），
  改比對 PID＋建立時間，那個 PID 可能是使用者的程式，不可砍。
- **Git Bash 的 MSYS 路徑轉換會改寫以 `/` 開頭的引數**：`taskkill /PID` 失效，`git grep "/home/x/"` 靜默 0 命中。
  對原生 Windows 程式加 `MSYS_NO_PATHCONV=1`；殘留檢查在 Node／Python 內比對。
- **PowerShell 5.1 在呼叫端導向錯誤串流時，原生程式的 stderr 變終止錯誤**；**32 位元 PS 讀 64 位元程序的 Path 為空**。
  原生程式經 `cmd /c "... 2>&1"` 跑、只看結束碼；「執行中」以獨占開啟檔案判定。PS 5.1 的 here-string 管線會在 JSON 前加 BOM。
- **Claude in Chrome 的點擊座標框不是 CSS 像素**；點座標前先量 `innerWidth` 與截圖寬的比例，或用元素參照點。
- **Codex review 只有最後的 `# Codex Adversarial Review` 段才算數**，開頭的 verdict 可能是占位，斷線仍 exit 0。
  `codex-companion` 子命令沒有 `--help`，多餘字串會直接開 job。

### 6.7 去識別化

- **只 grep 文字會漏掉截圖裡的使用者名稱**：fixture 的 cwd 用了真實 `%TEMP%`。拍攝前用 `MutationObserver` 持續遮罩並斷言；
  真機 pane 截圖遮不住畫面內容，一律不進 repo；已進歷史的舊圖重拍清不掉。

## 7. 封存時的已知限制與未決事項

- 自動更新只驗「HTTPS＋同 release 的 `SHA256SUMS.txt`」，擋不住 release 本身被替換；獨立簽章未做。
- 安裝檔沒有 Authenticode 簽章，首次執行會有 SmartScreen 警告。
- 啟動器模式下關窗後 agent 回報會遺失（change 11 審查 I1）；WSL 探測把「在跑」也快取 60 秒；
  `split-check.js` 的殘留 headless Chrome 偶發誤報。
- 其餘延後項見 `docs/handover.md` 第 4、6 節與各 change 的 `sdd-ledger.md`（grep `minor (deferred)`）。
