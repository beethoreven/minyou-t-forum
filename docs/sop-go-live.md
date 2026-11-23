# 老爺華廈論壇（minyou-t-forum）上線 SOP

寫於 2026-11-18。照順序做。標「你」的是要你本人用自己的帳號操作的步驟，標「Claude」的是回來跟 Claude 說一聲、由 Claude 做的步驟。

這幾樣東西是秘密，**不要貼到對話裡**，只貼到該貼的地方（Render 的環境變數、小程式的指令碼屬性）：Neon 的連線字串、服務帳號的金鑰 JSON、第 13 步的小程式密語、（之後如果有）任何密碼。用戶端 ID、資料夾 ID、網址都不是秘密，可以貼給 Claude。

做完之後的樣子：

| 東西 | 放在哪裡 | 網址 |
|---|---|---|
| web | GitHub Pages | `https://minyou-t-forum.github.io/minyou-t-forum-web/`（2026-11-23 從 `https://beethoreven.github.io/minyou-t-forum-web/` 搬過來） |
| backend | Render（新加坡，免費方案） | `https://minyou-t-forum-backend.onrender.com`（以 Render 實際給的為準） |
| 資料庫（成員、公告、文章、回覆、附圖） | Neon（新加坡，免費方案） | — |
| 社區文檔 | 你的 Google Drive 的一個資料夾 | — |
| 代為把文檔放進資料夾的小程式 | 你的 Google 帳號底下的 Apps Script | 第 13 步部署之後才有 |

---

## 第一段：你（Google、Neon，可以一口氣做完）

### 1. Google Cloud：建專案

1. 打開 <https://console.cloud.google.com/projectcreate>。
2. 專案名稱填 `minyou-t-forum`，按「建立」。
3. 之後每一步都先確認畫面最上方選的是這個專案。

### 2. Google Cloud：設定登入畫面

1. 打開 <https://console.cloud.google.com/auth/overview>，按「開始」。
2. 應用程式名稱填 `老爺華廈論壇`，支援電子郵件選你自己的。
3. 目標對象選「外部」。
4. 聯絡資訊填你自己的 email，同意條款，按「建立」。
5. 打開 <https://console.cloud.google.com/auth/audience>，按「發布應用程式」。不發布的話是測試狀態，只有你手動加進名單的帳號登得進來，住戶會被 Google 擋下。論壇只用到最基本的資料（email 與名稱），發布不需要送審。

### 3. Google Cloud：建立登入用的用戶端 ID

1. 打開 <https://console.cloud.google.com/auth/clients>，按「建立用戶端」。
2. 應用程式類型選「網頁應用程式」，名稱填 `minyou-t-forum-web`。
3. 「已授權的 JavaScript 來源」加兩個，一字不差：
   - `https://minyou-t-forum.github.io`
   - `http://localhost:8180`

   現在的用戶端裡還多一個 `https://beethoreven.github.io`：網站 2026-11-23 搬家之前用的來源，暫時留著，之後會刪。重建用戶端的話不用加它。

4. 「已授權的重新導向 URI」不用填。按「建立」。
5. 複製「用戶端 ID」（長得像 `1234567890-xxxx.apps.googleusercontent.com`）。**這個值貼給 Claude。**

注意：來源只有網域，不含後面的 `/minyou-t-forum-web/`，結尾也沒有斜線。多寫的話登入按鈕會直接失敗。

### 4. Google Cloud：讓程式能讀你的 Google Drive

1. 打開 <https://console.cloud.google.com/apis/library/drive.googleapis.com>，按「啟用」。
2. 打開 <https://console.cloud.google.com/iam-admin/serviceaccounts>，按「建立服務帳號」。
3. 名稱填 `minyou-t-forum-drive`，按「建立並繼續」。角色不用選，直接按「完成」。
4. 在清單上記下這個服務帳號的 email（`minyou-t-forum-drive@….iam.gserviceaccount.com`），步驟 5 會用到。
5. 點進這個服務帳號 →「金鑰」分頁 →「新增金鑰」→「建立新的金鑰」→ 類型選 JSON → 建立。瀏覽器會下載一個 `.json` 檔。**這個檔是秘密**，步驟 8 貼進 Render 之後就可以刪掉。

### 5. Google Drive：建立文件資料夾

1. 打開 <https://drive.google.com/drive/my-drive>，新增一個資料夾，例如「老爺華廈論壇文件」。
2. 把要給住戶下載的檔案放進去（本機 `Minyou_T_doc` 裡那 6 份 PDF 可以直接拖進去）。只有一般檔案會出現在論壇上；Google 文件、試算表這類線上格式不會，要先下載成 PDF 再放。做完第 13 步之後，也可以改從論壇的後台上傳。
3. 在資料夾上按右鍵 →「共用」→ 貼上步驟 4 的服務帳號 email → 權限選「檢視者」→ 取消勾選「通知使用者」→「共用」。

   這裡要貼的是**服務帳號的 email**，結尾是 `.iam.gserviceaccount.com`。不是步驟 3 的用戶端 ID（結尾是 `.apps.googleusercontent.com`）：用戶端 ID 不是 email，貼了會出現「系統無法判讀開頭為…的電子郵件地址」。找不到服務帳號的 email 的話，用文字編輯器打開步驟 4 下載的 `.json` 檔，`client_email` 那一行引號裡的就是。
4. 點進資料夾，網址是 `https://drive.google.com/drive/folders/<一串代號>`。複製那一串代號，這就是資料夾 ID。

### 6. Neon：建立資料庫

1. 打開 <https://console.neon.tech/>，按「New Project」。
2. 專案名稱填 `minyou-t-forum`，Postgres 版本選 **18**（跟本機一樣），Region 選 **AWS Asia Pacific (Singapore)**。Region 建好之後不能改。
3. 建好後按「Connect」，複製連線字串（`postgresql://…` 開頭，有 `-pooler` 的那個）。**這個字串是秘密**，步驟 8 貼進 Render。

資料表不用自己建，backend 第一次啟動時會自動建好。

---

## 第二段：Claude（把程式放上 GitHub）

這一段也可以最先做：一開始就跟 Claude 說可以建 repo，之後第 1 到 9 步你可以一口氣做完，最後再把用戶端 ID 與 backend 的網址一起給 Claude（第 7 步的前半與第 10 步合成一次）。

### 7. 回來跟 Claude 說：「用戶端 ID 是 …，可以建 repo 了」

**這一步已經在 2026-11-18 做完，可以跳過**：用戶端 ID 已經填好，三個 repo 也都建好並 push 了。

Claude 會做這幾件事：

- 把用戶端 ID 填進 web 的 `js/config.js` 與本機 backend 的 `.env`（填完本機就能用 Google 登入）。
- 幫兩個子專案寫 README。
- 用 `gh` 在你的 GitHub 帳號建三個 repo，commit 並 push：
  - `minyou-t-forum-web`：**公開**（GitHub 免費方案的 Pages 只能用公開的 repo）
  - `minyou-t-forum-backend`：公開（教學範例；裡面沒有任何秘密）
  - `minyou-t-forum`：**私有**（這一層放的是維護筆記與規格）
- 把兩個子專案掛成 meta repo 的 submodule。

想自己建 repo 也可以：到 <https://github.com/new> 建上面三個，都不要勾「Add a README」，建完跟 Claude 說。想改公開或私有，也在這時候說。

---

## 第三段：你（Render、GitHub Pages）

### 8. Render：建立 backend 服務

**這一步已經在 2026-11-18 做完**：服務在 `https://minyou-t-forum-backend.onrender.com`。下面是當時的設定，之後要檢查或重建時用。

1. 打開 <https://dashboard.render.com/>。**建議先開一個新的 workspace 專門放這個服務**（左上角的 workspace 選單 → 新增）：免費方案每個 workspace 每月共用 750 小時，一個整個月都醒著的服務就會用掉 744 小時，跟別的服務放在一起會超過。
2. 按「New」→「Web Service」，連結 GitHub，選 `minyou-t-forum-backend`。
3. 設定：

   | 欄位 | 值 |
   |---|---|
   | Name | `minyou-t-forum-backend`（Render 的名稱不能有底線，所以改成連字號） |
   | Language | Python 3 |
   | Branch | `main` |
   | Region | **Singapore**（要跟 Neon 同一區） |
   | Build Command | `pip install -r requirements.txt` |
   | Start Command | `gunicorn wsgi:app --workers 1 --threads 8 --timeout 120` |
   | Instance Type | Free |
   | Health Check Path（在 Advanced 裡） | `/health` |

   Python 的版本不用設定，Render 會讀 repo 裡的 `.python-version`。

4. 環境變數（Environment Variables）加這六個。**值的前後不要加引號。**

   | 名稱 | 值 |
   |---|---|
   | `DATABASE_URL` | 步驟 6 的 Neon 連線字串 |
   | `ALLOWED_ORIGINS` | `https://minyou-t-forum.github.io,https://beethoreven.github.io`（後面那個是網站 2026-11-23 搬家之前的來源，暫時留著，之後會刪；重建服務的話只填前面那個） |
   | `GOOGLE_CLIENT_ID` | 步驟 3 的用戶端 ID |
   | `FIRST_ADMIN_EMAIL` | 你要當管理員的 Google 帳號（你一個人） |
   | `SERVICE_ACCOUNT_JSON` | 步驟 4 下載的 `.json` 檔，用文字編輯器打開，整個內容貼上 |
   | `DRIVE_FOLDER_ID` | 步驟 5 的資料夾 ID |

   不要設 `DOCUMENTS_DIR`：它是本機用的，跟 Google Drive 的設定只能擇一。

5. 按「Create Web Service」，等它顯示 Live。設定有錯的話服務起不來，Logs 裡會用中文寫是哪一個設定有問題。
6. 複製畫面上方的網址（`https://….onrender.com`）。**這個網址貼給 Claude。**
7. 用瀏覽器打開 `https://<那個網址>/health`，看到 `{"status":"ok","version":"…"}` 就是 backend 起來了。`version` 是現在跑的那一版程式的代號，之後每次更新都會變。

### 9. GitHub Pages：讓 web 上線

**這一步已經在 2026-11-18 做完，可以跳過**：Claude 用 `gh` 開好了。2026-11-23 web 的 repo 轉移到 GitHub 組織 `minyou-t-forum`，網站跟著搬到 <https://minyou-t-forum.github.io/minyou-t-forum-web/>，設定照舊。下面是現在的設定，之後要檢查或重設時用。

1. 打開 <https://github.com/minyou-t-forum/minyou-t-forum-web/settings/pages>。
2. Source 選「Deploy from a branch」，Branch 選 `main`、資料夾選 `/ (root)`，按「Save」。
3. 一兩分鐘後，網站會出現在 <https://minyou-t-forum.github.io/minyou-t-forum-web/>。

---

## 第四段：Claude（接上正式的 backend）

### 10. 回來跟 Claude 說：「backend 的網址是 …」

**這一步已經在 2026-11-18 做完，可以跳過**：backend 的網址是 `https://minyou-t-forum-backend.onrender.com`，跟 web 原本填的一樣，所以 web 不用改。Claude 確認過 backend 的 `/health` 回 ok，線上的網站也連得到它。

Claude 會把這個網址填進 web 的 `js/config.js`，commit、push。GitHub Pages 一兩分鐘後更新。

---

## 第五段：你（驗證）

### 11. 走一遍

1. 打開 <https://minyou-t-forum.github.io/minyou-t-forum-web/>。backend 如果剛好在休息，第一次要等一分鐘左右。
2. 按「使用 Google 帳戶登入」，用 `FIRST_ADMIN_EMAIL` 那個帳號。登入後右上角應該是「你的名字（管理員）」，還有「後台」。
3. 發一則公告、發一篇文章、回覆一則。公告與文章各附一張圖試試看。
4. 「社區文檔」頁籤應該列出 Google Drive 資料夾裡的檔案，點一份確認下載得到。
5. **關掉分頁再打開**：應該還是登入狀態，不用再按一次登入。
6. 用另一個 Google 帳號（或請一位鄰居）登入：會看到註冊表單，送出後是「審核中」。回到你的帳號，在「後台」按「通過審核」，對方重新整理就能進來。

### 12.（選用）讓第一位訪客不用等

Render 免費方案的服務閒置 15 分鐘就休息，下一位訪客要等它醒來。web 已經會在有人開著頁面時每 10 分鐘碰一下 backend，但救不了「很久沒人來之後的第一位」。想連這個也解決：

1. 打開 <https://console.cron-job.org/jobs>，註冊後按「Create cronjob」。
2. URL 填 `https://<backend 的網址>/health`，排程選每 10 分鐘。
3. 存檔。

這支 `/health` 不碰資料庫，不會把 Neon 叫醒。做了這一步，這個 Render workspace 就不要再放別的醒著的服務（見步驟 8 的說明）。

### 13. 開啟後台的文檔上傳（你，約十分鐘，只要做一次）

**這一步已經在 2026-11-19 做完**：後台已經可以上傳、刪除文檔，線上試過一次上傳與刪除都成功。下面是當時實際的做法，之後要重做（例如換帳號）時照著做。

做完這一步，後台的「文檔」才會出現「上傳文檔」的按鈕。之後不管是誰在後台上傳，檔案都會進你的 Google Drive 資料夾，操作的人不需要知道背後有 Google Drive。

**還沒做之前**：社區文檔照樣看得到、下載得到；後台的「文檔」顯示的是「開啟文檔的資料夾」，要新增檔案只能直接到 Google Drive 放。

為什麼需要這一步：論壇的程式沒辦法自己把檔案寫進你個人的 Google Drive（Google 的規定：服務帳號不能擁有檔案，設成編輯者也一樣）。所以要靠一支你自己部署的小程式（Google Apps Script），它用你的身分執行，檔案就算你的。

#### 13-1. 建立小程式

1. 用**文件資料夾主人的那個 Google 帳號**打開 <https://script.google.com/home>，按左上角的「新專案」。
2. 在另一個分頁打開 <https://raw.githubusercontent.com/beethoreven/minyou-t-forum-backend/main/tools/apps_script/documents.gs>，在那一頁按 Cmd+A 全選、Cmd+C 複製。要複製的是那一頁的程式內容，不是網址。
3. 回到小程式的編輯器，按 Cmd+A 全選原本的內容，再按 Cmd+V 貼上蓋掉。第一行應該是 `/**`，一共 118 行；上方「偵錯」旁邊的選單會出現 `doPost`。不用按「執行」。
4. 點最上面的「未命名的專案」，改成 `minyou-t-forum-documents`。按存檔（Cmd+S）。

#### 13-2. 填兩個指令碼屬性

先填 `FOLDER_ID`，再產生密語、填 `SECRET`，剪貼簿才不會被蓋掉。

1. 打開 <https://dashboard.render.com/>，點進 `minyou-t-forum-backend` →「Environment」，按 `DRIVE_FOLDER_ID` 旁邊的眼睛圖示顯示它的值，複製起來。也可以打開 Google Drive 的那個資料夾，複製網址 `folders/` 後面那一串。（換帳號的時候，這裡要改用新資料夾的代號，見最後一節。）
2. 回到小程式，按左邊的齒輪「專案設定」，拉到最下面的「指令碼屬性」，按「新增指令碼屬性」：屬性填 `FOLDER_ID`，值貼上剛剛複製的代號。
3. 在終端機**執行**下面這一行（是執行，不是貼進編輯器）。它會產生一串 64 個字的亂碼，直接放進剪貼簿，畫面上不會顯示：

   ```bash
   openssl rand -hex 32 | tr -d '\n' | pbcopy
   ```

4. 回到「指令碼屬性」，再按一次「新增指令碼屬性」：屬性填 `SECRET`，值按 Cmd+V 貼上。
5. 按「儲存指令碼屬性」。存好之後會有 `FOLDER_ID`、`SECRET` 兩列，名稱要全大寫、一字不差。

**這串密語是秘密**，不要貼到對話裡。也不用另外記下來：13-4 要填進 Render 時，再回這個設定頁複製。

#### 13-3. 部署

1. 按右上角的「部署」→「新增部署作業」。
2. 「選取類型」旁邊的齒輪 → 選「網頁應用程式」。
3. 兩個選項一定要這樣選：
   - 執行身分：**我**
   - 存取權（可能寫「具有存取權的使用者」）：**任何人**。不要選有「Google 帳戶」字樣的那一個：那個要先登入 Google，論壇的伺服器登不進去，上傳就會失敗。
4. 按「部署」。第一次會要求授權：
   1. 按「授權存取權」，選你的帳號。
   2. 畫面會說「Google 尚未驗證這個應用程式」。這是因為這支小程式是你自己的、沒有送給 Google 審核，屬於正常情況。按左下角的「進階」→「前往 minyou-t-forum-documents（不安全）」。
   3. 如果出現一排可以勾選的權限，全部勾選。
   4. 按「允許」。授權畫面寫的是可以存取你整個雲端硬碟，那是 Google 給這類小程式的最小單位，沒辦法只勾一個資料夾；實際上這支小程式只會動 `FOLDER_ID` 那一個資料夾，程式碼就是你剛剛貼的那一份。
5. 部署完成後，按「網頁應用程式」底下的網址的「複製」（`https://script.google.com/macros/s/…/exec`，結尾是 `/exec`），再按「完成」。這個網址不是秘密，可以貼給 Claude，讓它先從外面試打一次：帶錯的密語應該回 `forbidden`。

#### 13-4. 告訴 backend

1. 打開 <https://dashboard.render.com/>，點進 `minyou-t-forum-backend` →「Environment」。
2. 先加 `APPS_SCRIPT_URL`，值貼上 13-3 複製的網址。
3. 再加 `APPS_SCRIPT_SECRET`，值從小程式複製：回到小程式 → 齒輪「專案設定」→「指令碼屬性」→「編輯指令碼屬性」→ 點一下 `SECRET` 的值那一格 → Cmd+A、Cmd+C →「取消」（不要改到任何東西）→ 回到 Render 貼上。
4. 兩個都加好之後按「Save Changes」。跳出選單時，選有「deploy」的那一個，不要選「Save only」。**值的前後不要加引號，也不要多空白。**
5. 等 Render 顯示部署完成（Live），大約一兩分鐘。部署失敗的話看 Logs 最後幾行：它只會寫是哪一個設定有問題，不會印出設定的值。

#### 13-5. 試一次

1. 打開論壇的「後台」，重新整理。「文檔」那一塊應該出現「上傳文檔」的按鈕。
2. 按下去，選一個檔案。畫面顯示「已上傳 1 個檔案」，下面的清單多出那個檔案。
3. 到 Google Drive 的資料夾看，檔案應該在裡面，擁有者是你。
4. 回後台按那個檔案的「刪除」。它會從清單消失，並進到 Google Drive 的垃圾桶（30 天內救得回來）。

上傳失敗時，畫面上的紅字會寫該檢查什麼：

| 畫面上寫 | 要檢查 |
|---|---|
| 密語對不上 | Render 的 `APPS_SCRIPT_SECRET` 與小程式的 `SECRET` 是不是一模一樣（前後有沒有多的空白） |
| 打不開文檔的資料夾 | 小程式的 `FOLDER_ID` 是不是資料夾的代號（不是整個網址）；部署小程式的帳號是不是資料夾的主人 |
| 沒有照約定的格式回應 | `APPS_SCRIPT_URL` 是不是結尾 `/exec` 的那個網址；13-3 的存取權是不是選「任何人」 |
| 不認得這個要求 | 貼進去的是不是最新的 `documents.gs`；改過內容之後有沒有重新部署新的版本（見下面） |
| 還沒有開啟從後台上傳的功能 | Render 的兩個環境變數有沒有存進去、服務有沒有重新部署完 |

任何人都連得到小程式的網址，但沒有密語的請求一律被拒絕，而且它只會動那一個資料夾，碰不到你 Google Drive 裡的其他東西。

之後如果 `documents.gs` 的內容有更新：把新的內容貼進小程式、存檔，再到「部署」→「管理部署作業」→ 鉛筆（編輯）→ 版本選「新版本」→「部署」。網址不會變，Render 不用改。

---

## 以後要換一個 Google 帳號放文檔

例如之後成立了管委會的公用帳號，想把社區文檔改放到那個帳號底下。程式、資料庫、網站都不用改，只換三個設定。下面的「新主人」指的是之後要放檔案的那個 Google 帳號。

1. **先把還要用的檔案留一份**：到論壇的「社區文檔」把要保留的檔案下載下來。
2. **新主人建資料夾**：用新主人的帳號在 Google Drive 建一個資料夾，照第 5 步的做法共用給**同一個服務帳號的 email**（權限選「檢視者」），記下新資料夾的代號。
3. **新主人部署小程式**：用新主人的帳號照第 13 步的 13-1 到 13-3 做一次。`FOLDER_ID` 填新資料夾的代號，`SECRET` 另外產生一串新的，不要沿用舊的。
4. **換 Render 的三個設定**，存檔後等它重新部署完：

   | 名稱 | 換成 |
   |---|---|
   | `DRIVE_FOLDER_ID` | 新資料夾的代號 |
   | `APPS_SCRIPT_URL` | 新主人部署出來的網址 |
   | `APPS_SCRIPT_SECRET` | 新主人的那串密語 |

5. **把檔案放回去**：到後台把第 1 步下載的檔案重新上傳，再到「社區文檔」確認都列得出來。從後台上傳的檔案，擁有者就是新主人。
6. **關掉舊的**：舊主人到自己的小程式 →「部署」→「管理部署作業」→「封存」，舊的網址就失效了。舊資料夾要不要留，由舊主人決定。

換的過程中（第 4 步存檔到第 5 步傳完之間），住戶在「社區文檔」會看到空的清單，挑沒什麼人用的時間做。

不用動的東西：Google 登入（用戶端 ID）、服務帳號與它的金鑰、Neon、GitHub、公告與文章的附圖（附圖在資料庫，跟 Google Drive 無關）。

如果要交出去的不只是放檔案的帳號，而是整個 Google Cloud 專案（登入用的用戶端 ID、服務帳號也要換人管），那是另一件比較大的事，到時候再跟 Claude 說。

---

## 之後的日常

- **新住戶**：他自己用 Google 登入、填註冊表單，你（或版主）在後台按「通過審核」。
- **設版主**：後台把那個人的角色改成「版主」。版主可以發公告、刪改任何人的文章、審核與停用一般使用者，但不能改管理員的帳號，也不能把別人設成管理員。
- **住戶搬走**：後台把狀態改成「已停用」，他下一次操作就會被擋下。
- **換文件**：在後台的「文檔」上傳或刪除（要先做完第 13 步）。你自己也可以直接在 Google Drive 的資料夾裡加、刪、改名，論壇那邊重新整理就看得到。要改檔名的話，後台沒有改名的功能：刪掉重新上傳，或直接在 Google Drive 改。
- **改程式**：改完 push 到 GitHub，Render 與 GitHub Pages 會自動更新。
