# minyou-t-forum — 給 Claude Code 的專案筆記

這份檔案是給任何一台機器上、任何一個新開的 Claude Code session 讀的，目的是讓你不用從零開始重新認識這個專案。各子專案的技術細節寫在程式的註解裡；這份檔案負責串起 meta repo 層級才看得出來的脈絡。

## 這是什麼

「老爺華廈論壇」（英文名稱 `minyou-t-forum`，跟資料夾同名）：小社區的住戶論壇，使用者是註冊並通過審核的住戶，規模先抓 100 人。

英文名稱原本是 `minyou_t_forum`（底線），2026-11-19 使用者決定改成 `minyou-t-forum`（連字號），當天改完：GitHub 的三個 repo（使用者在網頁上改的；Claude 用 `gh repo rename` 改被自動模式擋下來）、網站網址、子模組、本機資料夾、程式與文件。步驟與當時的情況留在 `docs/sop-rename.md`。舊名稱只留在 git 的提交紀錄、本機資料庫 `minyou_t_forum_dev`、`minyou_t_forum_test`（PostgreSQL 不加引號的名稱不能有連字號，照命名規則只換分隔符號），以及打不開的舊網址 `https://beethoreven.github.io/minyou_t_forum-web/`（GitHub Pages 改名後不會轉址）。之後看到其他地方還寫著底線，就是漏改。

中文名稱是「華廈」（大樓的那個廈），不是「華夏」。使用者一開始打錯字，2026-11-18 更正，當時已經把專案裡所有地方改過。之後看到「華夏」就是漏改或又寫錯，要改回「華廈」。

**這個專案是開發教學範例**（2026-11-18 使用者說明）：功能不要複雜。有兩種做法可選時，選功能少、好懂的那一種；想加功能之前先問。

## 目前階段：已經上線，使用者邊用邊提修改

規格在 `docs/`，2026-11-18 由使用者宣布定案：`docs/spec-web.md`、`docs/spec-backend.md`。要改規格先問使用者，改完同步更新文件。文件裡每一條都標了來源：【指定】是使用者明確說的，照做、不要自己調整；【建議】是 Claude 提出的；【已確認】是使用者確認過的建議值。

經過（都在 2026-11-18）：

1. 第一階段先做了本機測試版：不登入、權限全開、文件讀本機資料夾。使用者看過後說「初版的教學 demo 完成」。
2. 使用者接著要求「正式做完」，並追加指定：主色改檜木紅；加入後台、開始區分權限，使用者目前只有他一個人；一般使用者有審核中與已審核，管理員與版主都是已審核，管理員可以做所有事，版主基本上也可以但不能動管理員的權限，一般使用者只能發文、不能發公告；使用者管理照 boo-king-king 與 zh-cn-to-tw 的做法。
3. 登入（Google）、註冊審核、角色權限、後台、讀 Google Drive 的模組、上線用的設定都寫好了，本機跑得起來。
4. 使用者說「建立並 push」之後，三個 repo 已經建立並 push：`minyou-t-forum-backend`、`minyou-t-forum-web` 公開，`minyou-t-forum`（這一層）私有。
5. web 與 backend 上線之後，使用者在線上邊用邊提了一批修改：後台加上「新增公告」「新增文檔」；整個網站的字加大（社區長輩多）；文章可以附圖（最多五張、壓成 480P）；審核中畫面的文字分兩行；頁首把審核中的人標成「審核中」、不能出現 `false`；還不能用論壇的人，網址不該停在 `#/admin`；照 boo-king-king 加防濫用；`/health` 回版本號。這一批都上線了（backend `a7c6427`、web `67e2daf`）。
6. 接著使用者把儲存的要求講清楚，一共三條：「1. 論壇發文要可以附圖 2. 公告要可以附圖 3. 社區文檔放我的Google」，而且文檔要「從介面上可以丟檔案上去，不是開路徑給我」「未來操作的人可能都是3C白痴，這件事不能複雜化」。Claude 一度提議把文檔也存資料庫，被他否決。說明過服務帳號寫不進個人的 Google Drive、也比較過 all-mo-diary 的做法之後，他決定：「那就照小程式做吧 但你要保留未來可能改變這個公用檔案對應帳號的空間」。結果是：附圖（公告與文章）存資料庫；文檔從後台上傳，經過一支由他部署的小程式（Apps Script）放進他的 Google Drive；放檔案的帳號沒有寫死，換帳號只改三個設定。這一批在 2026-11-19 上線了（backend `ba8c030`、web `ce45cdd`，兩邊都用版本號確認過換版）。
7. 2026-11-21：跨專案的協調 session（使用者交給它主導全部專案的安全檢查）先請這個專案做了安全模型與隱性狀態機的分析，之後轉達使用者的指示：「中低風險、不用他介入的」由它主導直接修，卡到要使用者動手的回報給它統一轉達。這個專案修了 13 項：第一位管理員只在沒有任何管理員時建立；停用時作廢所有憑證、後台加「登出他所有的裝置」；後台改帳號帶「改之前的樣子」並鎖住那一筆（舊畫面回 409）；公告與文章編輯帶版本號（回 409）；版主發公告與上傳文檔的上限；寫入上限改成拿個人的 advisory lock 再數（同時送出擋得下）；`/auth/login` 限速；附圖在伺服器重新存檔（Pillow 13.0.0，去掉 EXIF、擋尺寸炸彈）；附圖快取改一小時加 `Vary: Authorization`；版主與管理員名字旁加角色標籤；重新登入後比對 email、換人就丟掉待送的請求；資料庫加「版主與管理員必須已審核」的跨欄位限制（`NOT VALID` 再驗證，既有資料不擋啟動）。照協調 session 的規則，這一批每一項都有測試、commit 前跑了 known-issue-check（跟下面「測試從簡」的慣例不同，是這次安全修正的例外）。協調 session 核對通過，另外要求一起把 `google-auth` 升到 2.63.0（298 個測試照樣全過）、修掉後台「文檔」區連續刪除時舊清單蓋掉新清單的問題（同樣用載入次數比對，在瀏覽器模擬兩次重新載入、讓先發出的那次最後才回來，確認結果正確）。要 commit、push 時被 app 的自動模式擋下（推送的同意來自協調 session，不是使用者本人），使用者本人說「推上去」之後才推。2026-11-22 上線：backend `20f53f6`、web `c3a3dbc`，兩邊都用版本號確認過換版。
8. 2026-11-23：協調 session 把 web 的 repo 轉移到 GitHub 組織 `minyou-t-forum`（安全修正的 S1：前端搬到專屬網址，不再跟使用者其他專案共用同一個來源），網站變成 <https://minyou-t-forum.github.io/minyou-t-forum-web/>。舊網址回 404，`beethoreven.github.io` 的 404 頁「網址已搬家」會用 `redirect.js` 轉到新網址。backend 的 `ALLOWED_ORIGINS` 與 Google 登入用戶端的來源原本暫時新舊都收，使用者當天就從 Render 與 Google 拿掉了舊來源 `https://beethoreven.github.io`（Claude 確認過 backend 對舊來源的預檢不再給 `Access-Control-Allow-Origin`），文件裡「舊來源暫時留著」的說明也一起拿掉。新網址是另一個來源，瀏覽器存的登入資料帶不過去，每個人都要在新網址重新登入一次。同一天把文件裡的網址改成新的（backend 的 README、meta repo 的 README、SOP 與這份筆記），連同搬家腳本改的 `.gitmodules` 一起 commit。

### 接下來要做的事（照順序）

完整步驟在 `docs/sop-go-live.md`，那份是寫給使用者照著做的。

| 步驟 | 誰做 | 內容 |
|---|---|---|
| 1 | 使用者 | SOP 第 1 到 6 步：Google Cloud（登入用的用戶端 ID、服務帳號）、Google Drive 資料夾、Neon。**已完成**（2026-11-18）。Render 上的文件來源是 Google Drive（`SERVICE_ACCOUNT_JSON` + `DRIVE_FOLDER_ID`），2026-11-19 做第 13 步時確認的 |
| 2 | Claude | **已完成（2026-11-18）**：用戶端 ID 填進 `js/config.js` 與 `.env`；兩個子專案的 README；建 GitHub repo、commit、push、掛 submodule |
| 3 | 使用者 | **已完成（2026-11-18）**：Render 上的 backend 在 `https://minyou-t-forum-backend.onrender.com`。GitHub Pages 由 Claude 開好 |
| 4 | Claude | **不用做**：Render 給的網址跟 `js/config.js` 原本填的一模一樣，web 不用改 |
| 5 | 使用者 | SOP 第 11 步驗證：用自己的 Google 帳號在線上登入、發公告、下載文件、關掉分頁再打開。**還沒做** |
| 6 | 使用者 | SOP 第 13 步：部署小程式，在 Render 加 `APPS_SCRIPT_URL`、`APPS_SCRIPT_SECRET`。**已完成（2026-11-19）**：Claude 一段一段帶著做，使用者在線上的後台上傳一個檔案、再刪掉，兩個都成功 |
| 7 | 使用者 | 改名（`docs/sop-rename.md`）：在 GitHub 把三個 repo 改名，**已完成（2026-11-19）**，Claude 接著推上去、搬好本機資料夾。還剩使用者自己的：用新網址重新登入一次（網站 2026-11-23 又搬到 `https://minyou-t-forum.github.io/minyou-t-forum-web/`，在那裡登入）、在新的資料夾開新的 session、（選用）改 Google 登入用戶端、Neon、小程式上顯示用的名字 |
| 8 | 使用者 | 安全修正裡要使用者自己做的（協調 session 統一轉達）：Neon 主控台設用量警示；前端搬到專屬網址（S1，2026-11-23 搬好了，舊來源也從 Render 與 Google 拿掉了，**已完成**）；GitHub 規則或 Render 自動部署（S2）；拿掉 `.claude/settings.local.json` 的 `Bash(git config *)`（S3）；刪掉下載資料夾裡的服務帳號金鑰檔（S4）；版主之間能不能互改的規則（S9，2026-11-25 使用者決定「不能，那是管理員的事」，程式改好了）；小程式密語外洩時的處理與 LockService（S12，2026-11-25 程式改好了：加鎖、只收常見的文件與圖片，**要使用者重新部署小程式才生效**）；正式的 Google 登入用戶端另外拆一個開發用的（S16，使用者 2026-11-25 決定「等社區同意正式啟用再說，連帳號都要換」，現在不做）。S2、S3、S4、Neon 用量警示**還沒做** |

- 進度（2026-11-18）：使用者已經建好登入用的用戶端 ID 並給了 Claude，已填進 `js/config.js` 與 `.env`。他在「把 Google Drive 資料夾共用給服務帳號」那一步卡住過：把用戶端 ID 當成服務帳號的 email 貼進共用視窗，Google Drive 回「系統無法判讀…的電子郵件地址」。已經跟他說明要貼的是服務帳號的 email，SOP 也補了說明。後來服務帳號、資料夾的共用、Neon 都設定好了（2026-11-19 確認：線上讀得到、也寫得進 Google Drive 的資料夾）。
- **帶使用者操作時的教訓**（2026-11-19 做第 13 步）：Claude 給了一行「要在終端機執行」的 `pbcopy < …` 指令，使用者把那一行指令本身貼進了 Apps Script 的編輯器，存檔時報「Invalid regular expression flags」（第一行的 `/Users/darkather` 被當成正規表示式）。之後給指令要寫明是「執行」，要貼的內容另外給網址；網址放在 ```text 區塊，不要放在會出現執行按鈕的 ```bash 區塊。Claude 自己的 Bash 執行 `pbcopy` 放不進使用者的剪貼簿（沙盒擋住）；`pbpaste` 讀得到，但要加 `LC_ALL=en_US.UTF-8`，不然中文會亂碼、看起來像內容壞掉。
- **push 之後怎麼確認線上換版了**：backend 看 `curl https://minyou-t-forum-backend.onrender.com/health` 回的 `version`，要等於 `git -C minyou-t-forum-backend rev-parse --short HEAD`（通常一分鐘內）。web 看 `gh api repos/minyou-t-forum/minyou-t-forum-web/pages/builds/latest` 的 commit。這兩個都確認過才算上線了。
- **push 是對外的動作，使用者說好才做。** 兩個子專案是公開的 repo，推上去就公開了；而且 backend 推到 `main` 會讓 Render 重新部署，web 推到 `main` 會更新 GitHub Pages。這一層（`minyou-t-forum`）是私有的，裡面有維護筆記，不要改成公開。本機 `gh` 已經登入帳號 `beethoreven`。
- 秘密（Neon 的連線字串、服務帳號的金鑰、小程式的密語）只由使用者自己貼進 Render 與小程式的指令碼屬性，不要請他貼到對話裡，也不要寫進任何檔案。
- **放文檔的 Google 帳號之後可能會換**（使用者指定要留這個空間）。所以不要把 Google Drive 的檔案代號、資料夾、帳號寫進資料庫或程式：backend 只認 `DRIVE_FOLDER_ID`、`APPS_SCRIPT_URL`、`APPS_SCRIPT_SECRET` 三個設定，小程式只認它的兩個指令碼屬性，文件清單一律即時向資料夾查。換帳號的步驟在 `docs/sop-go-live.md` 的「以後要換一個 Google 帳號放文檔」。

### 目前是暫時的東西

| 哪裡 | 現在的值 | 什麼時候換掉 |
|---|---|---|
| 雲端資料夾裡的 `Pic` 子資料夾 | 使用者建的，原本要放附圖。現在附圖存資料庫，它沒有用到；它是子資料夾，不會出現在社區文檔的清單 | 不影響什麼。使用者問起時告訴他可以刪 |
| 本機開發資料庫 | 有一筆第一階段留下的帳號「測試使用者」（`local-test-user@localhost`，已停用），是一則測試公告的作者。2026-11-21 驗證安全修正時另外加了「本機管理員」（`local-admin@example.com`，直接在資料庫設成管理員，因為第一位管理員的規則改了之後，本機不能再靠設定檔變出第二個管理員）與「王住戶」（`resident@example.com`），還有幾篇標題是「（本機測試）…」的文章 | 不影響什麼；正式的資料庫是全新的，不會有它們。本機要換身分測試時可以直接用這兩個帳號（`tools/dev_session.py`） |

### 還沒驗證過的

使用者要求測試從簡，而且有幾項要等他的帳號設定好才測得了。之後有人回報問題時，先從這裡懷疑起：

- **真的用 Google 登入**：用戶端 ID 已經填好，本機的登入按鈕畫得出來，主控台沒有「來源不被允許」的錯誤。但還沒有人真的按下去登入過（要使用者本人的 Google 帳號）。之前本機都是用 `tools/dev_session.py` 直接發憑證來測的。
- **真的連 Google Drive**：2026-11-19 確認了。使用者在線上的後台上傳一個檔案後，清單（服務帳號讀資料夾）列得出那個檔案，刪除後也消失了。
- **線上，已經確認的**（2026-11-18）：backend 的 `/health` 回 ok；沒帶憑證的請求回 401；只放行 `https://beethoreven.github.io` 這個來源，帶登入憑證的 PUT 的預檢也過；線上的網站打得開、登入按鈕畫得出來、主控台沒有錯誤，從那個網頁連得到 backend。
- **線上，使用者自己走過的**（2026-11-18）：用 Google 登入、用另一個帳號註冊並看到審核中的畫面。所以線上的 Google 登入與註冊是通的。管理員是 `beethoreven@gmail.com`（使用者指定）。
- **線上，已經確認的**（2026-11-19，推上公告附圖與文檔上傳之後）：`/health` 回新的版本，代表新版在正式的資料庫上起得來（啟動時會建 `announcement_images` 表）；新的路徑（`/admin/documents` 的上傳與刪除、公告的附圖）不帶憑證都回 401；上傳的預檢從 `https://beethoreven.github.io` 過，別的來源不過；線上的網站拿到的是新的程式，打得開、主控台沒有錯誤。
- **線上，改名之後已經確認的**（2026-11-19）：GitHub 改名後 Render 自動跟上（推了之後 `/health` 回 `c363ab2`，不用重新接 repo）；新網址 `https://beethoreven.github.io/minyou-t-forum-web/` 打得開、登入按鈕畫得出來、主控台沒有錯誤，用的是新的 `minyou-t-forum.session`；舊網址回 404；backend 的跨來源設定不用改（來源還是 `https://beethoreven.github.io`）。本機資料夾改名後重建了虛擬環境，268 個測試全過。
- **線上，還沒確認的**：附圖（公告與文章都還沒有人在線上附過圖）、發文與回覆、文件下載、關掉分頁再打開還是登入狀態、手機實機。這些都要使用者本人的帳號（SOP 第 11 步）。還沒部署小程式時的「開啟文檔的資料夾」畫面，在線上沒有確認過；現在用不到了，除非之後拿掉小程式的設定。
- **2026-11-21 的安全修正**：backend 298 個測試全過；上次分析時重現過的五個問題用同一支腳本再跑，全部擋下來了（版主連發公告在第 6 則被擋、舊畫面改帳號回 409、停用後舊憑證 401 且恢復後不復活、附圖快取標頭、同時送 8 篇只進去上限的 2 篇）。本機瀏覽器走過：角色標籤、編輯衝突（打的字留著）、後台舊畫面回 409 後重新載入並說明、「登出他所有的裝置」、真的從網頁附一張 1600×1200 的圖（瀏覽器縮成 640×480，伺服器重新存檔後沒有任何中繼資料）。重新登入比對 email 的兩種情況（換人、同一個人）是用模擬的 Google 回應驗證的，**真的 Google 登入畫面沒有在這個流程裡按過**。線上（2026-11-22 推上去之後）：`/health` 回 `20f53f6`，代表新版在正式資料庫上起得來（啟動時補上 version 欄位、document_uploads 表、跨欄位限制，Pillow 也在啟動時載入）；新的路徑不帶憑證都回 401；網站拿到新的程式，打得開、登入按鈕畫得出來、主控台沒有錯誤。登入之後的新功能（角色標籤、409、登出所有裝置、附圖重新存檔）在線上還沒有人實際操作過。正式資料庫的跨欄位限制有沒有驗證通過（convalidated），要看 Render 的 log 有沒有那一行 warning，或在 Neon 查；這次沒有碰正式資料庫。
- **線上，網站搬家之後已經確認的**（2026-11-23）：新網址回 200，Pages 從 `minyou-t-forum/minyou-t-forum-web` 的 `main` 根目錄建置，版本是 `c3a3dbc`；打得開、登入按鈕畫得出來、主控台沒有任何訊息（沒有「來源不被允許」，代表 Google 用戶端已經加了新來源）；backend 對新舊兩個來源的預檢都回對應的 `Access-Control-Allow-Origin`，不相干的來源拿不到；舊網址回 404，頁面是「網址已搬家」，`redirect.js` 裡有轉到新網址的對應；`gh api` 用舊的 repo 路徑查，會轉到 `minyou-t-forum/minyou-t-forum-web`。在新網址真的按 Google 登入，還沒有人試過。
- **「false」那個錯**：使用者在線上看到頁首多出 `false`。原因是把 `條件 && 元素` 直接傳給 `replaceChildren`，條件不成立時 `false` 被當成文字顯示。同一個寫法也讓每一則公告的內容頁底下多出 `false`，那一處是事後自己查出來的。兩處都改用 `js/ui.js` 的 `fill` 了。這個錯從加上權限那一版就在，當時沒有在瀏覽器裡打開過公告的內容頁，所以沒發現。以後畫面上有條件的內容一律用 `fill` 或 `el`。
- **附圖**：公告與文章都可以附圖，存在資料庫（`stored_pictures` 表）。本機走通了：在瀏覽器發了一則附圖的公告，1600×1200 的圖縮成 640×480，顯示正常，刪除公告後資料庫裡沒有留下圖。文章的附圖是同一段程式，這一版只靠自動測試（兩邊各跑一次），沒有再用瀏覽器發一次。線上還沒有人真的附過圖。
- **後台的文檔上傳與刪除**：本機用本機資料夾走通了（上傳、超過 10 MB 被擋、刪除、還沒開啟上傳時的畫面）。正式環境（backend → 小程式 → Google Drive）在 2026-11-19 由使用者在線上上傳一個檔案、再刪掉，兩個都成功。還沒試過的：接近 10 MB 的檔案、上傳同名的檔案、設定錯誤時畫面上的紅字。
- **小程式（`tools/apps_script/documents.gs`）**：2026-11-19 部署了（網頁應用程式，執行身分是使用者自己、存取權是任何人）。Claude 從本機用跟 backend 一樣的 `requests.post` 呼叫過：帶錯的密語回 `forbidden`、不是 JSON 回 `bad_request`，兩次都是 302 轉到 `script.googleusercontent.com` 之後拿到 JSON，大約 1.5 秒，所以「`requests` 跟著 302 轉址拿不拿得到回應」已經確認。還沒驗證的：`doPost` 收不收得到接近 13 MB 的 JSON（10 MB 的檔案 base64 之後）、上傳同名的檔案時舊的有沒有進垃圾桶。大檔案上傳失敗時，先看畫面上的紅字，再從這裡懷疑起。
- **「服務帳號寫不進個人的 Google Drive」**：Google 官方文件寫明的（服務帳號沒有儲存空間、不能擁有檔案），但沒有在這個專案實際試過。文檔上傳要繞道小程式、附圖存資料庫，都是根據這一點，細節在 `docs/spec-backend.md` 第 6 節。
- **防濫用**（2026-11-18 使用者要求照 boo-king-king 加）：每個帳號每分鐘 120 個請求、發文與回覆的數量上限、一個帳號最多 10 張登入憑證，管理員不限。規則與數字在 `minyou-t-forum-backend/auth_utils/guard.py`，說明在 `docs/spec-backend.md` 4.5。自動測試涵蓋了；線上沒有實際觸發過。boo-king-king 的累進記點與自動停權沒有搬過來。上傳文檔沒有另外的數量限制（只有版主與管理員能用，版主一樣受每分鐘 120 個請求的限制）。
- **字級與留白**：使用者先說可以加大到兩倍，上線看過後說當時視窗開太小，改成當時的七成（140%），又說畫面四周太擠，所以把留白一起加大。現在的樣子在本機用 375、320、1015、1280 四種寬度看過。使用者還沒在線上確認這一版。
- **GitHub Pages 的快取**：檔案會被瀏覽器留 10 分鐘。push 之後使用者如果說「沒變」，先請他強制重新整理（Cmd+Shift+R）或等幾分鐘，不要急著改程式。
- 有驗證的：backend 的 268 個自動測試全過；本機在瀏覽器走過註冊 → 審核中 → 管理員在後台通過審核，重新整理後還是登入狀態；後台上傳與刪除文檔、發一則附圖的公告再刪除。線上：後台上傳與刪除文檔（2026-11-19，使用者操作）。文章的新增、編輯、回覆、文件下載在加上權限之後沒有再用瀏覽器操作過。

### 本機怎麼跑

```bash
# 資料庫：本機 PostgreSQL 18，port 5442，資料在 minyou-t-forum-backend/.localdb/
minyou-t-forum-backend/tools/local_db.sh start

# backend：http://localhost:5180
cd minyou-t-forum-backend && .venv/bin/python app.py

# web：http://localhost:8180
cd minyou-t-forum-web && python3 -m http.server 8180 --bind 127.0.0.1

# backend 的測試（會清空測試資料庫）
cd minyou-t-forum-backend && TEST_DATABASE_URL=postgresql://postgres@localhost:5442/minyou_t_forum_test .venv/bin/python -m pytest

# 不經過 Google，直接以某個 email 登入（印出來的那一行貼到瀏覽器的主控台）
cd minyou-t-forum-backend && .venv/bin/python tools/dev_session.py someone@example.com
```

- 虛擬環境（`.venv`）的檔案裡寫死了資料夾的絕對路徑，資料夾搬家或改名之後要重建：`cd minyou-t-forum-backend && python3.15 -m venv --clear .venv && .venv/bin/pip install -r requirements-dev.txt`。2026-11-19 改名時就重建過一次。
- 第一次要先建虛擬環境：`cd minyou-t-forum-backend && python3.15 -m venv .venv && .venv/bin/pip install -r requirements-dev.txt`。
- backend 的本機設定在 `minyou-t-forum-backend/.env`（不進版控），格式見 `.env.example`。本機的文件來源是 `DOCUMENTS_DIR`，指向 meta repo 底下的 `Minyou_T_doc`（使用者指定）。
- 在 Claude Code 桌面版裡，backend 與 web 可以用 `.claude/launch.json` 的兩個設定啟動（`.claude/` 不進版控，換機器要重建）。backend 沒有自動重新載入，改了程式要重啟。
- port 是刻意避開其他專案的：其他專案的本機 PostgreSQL 用了 5434、5436。
- 改了既有資料表的欄位時，本機的開發資料庫不會自己跟著改（啟動時只會建立不存在的表），要手動下 ALTER TABLE，或把開發資料庫清掉重建。

## Repo 結構

這個 repo（`minyou-t-forum`）本身**不會被部署**，純粹是本機開發用的統一入口，透過 git submodule 掛著真正做事的兩個 repo。這一層在 <https://github.com/beethoreven/minyou-t-forum>（私有）。

| 資料夾 | 做什麼 | 目前狀態 |
|---|---|---|
| `minyou-t-forum-backend` | Flask API：登入、註冊審核、公告、文章、回覆、文件、後台 | submodule，<https://github.com/beethoreven/minyou-t-forum-backend>（公開）。已部署到 Render：`https://minyou-t-forum-backend.onrender.com` |
| `minyou-t-forum-web` | 不用框架、沒有 build 流程的 web | submodule，<https://github.com/minyou-t-forum/minyou-t-forum-web>（公開；2026-11-23 從 `beethoreven` 轉移到 GitHub 組織 `minyou-t-forum`）。GitHub Pages 已經開好（2026-11-18，使用者同意後 Claude 用 `gh` 開的，`main` 分支的根目錄）：<https://minyou-t-forum.github.io/minyou-t-forum-web/> |
| `Minyou_T_doc` | 本機測試用的文件資料夾，使用者放的檔案 | 被 `.gitignore` 忽略，不進版控 |
| `docs` | 規格與上線 SOP | 在 meta repo 裡 |

使用者其他專案（all-mo-diary、mama-fufood、mama-stocker、fireless-war）的 backend 共用 router-backend。這個專案用獨立的 backend repo 與獨立的 Render 服務，不掛進 router-backend（2026-11-18 使用者確認），理由見 `docs/spec-backend.md` 第 2 節。

- 子 repo 命名一律以專案全名 `minyou-t-forum` 開頭，不能縮寫。子 repo 的名稱是 `minyou-t-forum-backend`、`minyou-t-forum-web`（2026-11-18 使用者確認，2026-11-19 從底線改成連字號）。Render 的服務名稱是 `minyou-t-forum-backend`，跟 repo 同名（Render 的名稱本來就不能有底線，這也是改成連字號的原因之一）。
- `.gitmodules` 裡的子模組網址用 HTTPS（`https://github.com/<擁有者>/<repo>.git`：backend 在 `beethoreven` 底下，web 從 2026-11-23 起在組織 `minyou-t-forum` 底下），不要用 SSH host alias，那種寫法綁死特定一台機器的 `~/.ssh/config`，換機器會解析失敗。這台機器上各 repo 自己的 `origin` 可以用 SSH 別名 `github.com-beethoreven`。
- 推的順序：先推兩個子專案，再推 meta repo，因為 meta repo 記的是子專案的 commit。
- 子模組更新後，要在這個 repo `git add <子模組>` 並 commit，否則這裡記錄的指標還是舊的。

## 跟這個專案協作時的慣例

- **溝通一律用繁體中文**（包含過程說明、狀態更新，不只是程式碼/commit）。
- **子專案裡不寫開發工具與開發歷程**：子專案的程式、註解、測試、README、commit 訊息裡，不寫 skill 名稱、CLAUDE.md、known-issue 編號、session ID、本機文件參照、討論與核准紀錄、「沿用某專案」這類出處、私事。技術理由照寫，但要寫成理由本身；實測數字與日期當證據可以寫。維護筆記只能放在這個 meta repo，而且不寫進 README。
- **不要主動 commit/push 本機還沒測過的改動**，等使用者明確說可以了才動作。例外：需要上線才驗證得了的已部署內容（例如 DB schema、API）。
- **診斷問題要有直接證據**（實際 log、實際量測、真的重現過），不要停在「這個理論聽起來合理」。
- README 一律套用 `zh-en-readme` 格式（中文在前、英文在後）。
- **測試從簡**（2026-11-18 使用者要求：「測試不用跑那麼辛苦，這只是教學流程而已，把測試時間通通都省下來」）：不要花時間寫大量測試、在瀏覽器逐項操作驗證，或跑 `known-issue-check`。改完確認服務起得來、畫面打得開就好；使用者另外要求時才做完整驗證。沒驗證到的部分要在回報時講清楚。
- **卡住時照自己的建議走，不要停下來問**（2026-11-18 使用者要求：「有卡住什麼東西，直接照你的建議走。真的建議做不了的，你再告訴我，我應該選擇什麼樣的做法」）：遇到要選做法的地方，直接照建議做，事後在回報裡說明選了什麼、為什麼。只有建議真的做不了（例如需要使用者的帳號、金鑰、付費，或要使用者本人動手）才停下來，而且要直接告訴使用者該選哪一個做法，不要丟一排選項讓他挑。例外：對外或無法復原的動作（在 GitHub 建 repo、push、上線、刪除資料）仍然要先講一聲。

## 待處理事項

- 上線：web 與 backend 都在線上，後台的文檔上傳也開了（2026-11-19）。SOP 第 11 步還剩：在線上發附圖的公告與文章、回覆、下載文件、關掉分頁再打開。保活的外部排程（SOP 第 12 步）是選用的，使用者還沒決定。
- 三個 repo 在 2026-11-22 都推上去了。2026-11-23 網站搬家後改文件裡網址的 commit（backend 與 meta repo 各一個），要使用者本人同意才推；有沒有推過，用 `git log origin/main..` 看。之後動手前一樣先看 `git status`；commit、push 前要使用者說好。backend 推上去會讓 Render 重新部署，web 推上去會更新線上的網站。web 會用到 backend 新的 API 時，backend 先推、web 後推。
- 兩個子專案的 README 寫的步驟（本機執行、部署）還沒有人照著從頭跑過一次，上線時順便核對。
- 2026-11-21 的安全修正已經在 2026-11-22 上線（backend `20f53f6`、web `c3a3dbc`）。線上的人要重新整理才拿到新畫面；舊畫面改帳號、編輯時會收到 409「請重新整理」，這是刻意的。
- 套件：`google-auth` 升到 2.63.0、加入 Pillow 13.0.0，已經上線；其他直接相依的套件 2026-11-21 查過都是最新版。
