# 老爺華廈論壇（minyou_t_forum）上線 SOP

寫於 2026-11-18。照順序做。標「你」的是要你本人用自己的帳號操作的步驟，標「Claude」的是回來跟 Claude 說一聲、由 Claude 做的步驟。

三樣東西是秘密，**不要貼到對話裡**，只貼到 Render 的環境變數：Neon 的連線字串、服務帳號的金鑰 JSON、（之後如果有）任何密碼。用戶端 ID、資料夾 ID、網址都不是秘密，可以貼給 Claude。

做完之後的樣子：

| 東西 | 放在哪裡 | 網址 |
|---|---|---|
| web | GitHub Pages | `https://beethoreven.github.io/minyou_t_forum-web/` |
| backend | Render（新加坡，免費方案） | `https://minyou-t-forum-backend.onrender.com`（以 Render 實際給的為準） |
| 資料庫 | Neon（新加坡，免費方案） | — |
| 社區文檔 | 你的 Google Drive 的一個資料夾 | — |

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
2. 應用程式類型選「網頁應用程式」，名稱填 `minyou_t_forum-web`。
3. 「已授權的 JavaScript 來源」加兩個，一字不差：
   - `https://beethoreven.github.io`
   - `http://localhost:8180`
4. 「已授權的重新導向 URI」不用填。按「建立」。
5. 複製「用戶端 ID」（長得像 `1234567890-xxxx.apps.googleusercontent.com`）。**這個值貼給 Claude。**

注意：來源只有網域，不含後面的 `/minyou_t_forum-web/`，結尾也沒有斜線。多寫的話登入按鈕會直接失敗。

### 4. Google Cloud：讓程式能讀你的 Google Drive

1. 打開 <https://console.cloud.google.com/apis/library/drive.googleapis.com>，按「啟用」。
2. 打開 <https://console.cloud.google.com/iam-admin/serviceaccounts>，按「建立服務帳號」。
3. 名稱填 `minyou-t-forum-drive`，按「建立並繼續」。角色不用選，直接按「完成」。
4. 在清單上記下這個服務帳號的 email（`minyou-t-forum-drive@….iam.gserviceaccount.com`），步驟 5 會用到。
5. 點進這個服務帳號 →「金鑰」分頁 →「新增金鑰」→「建立新的金鑰」→ 類型選 JSON → 建立。瀏覽器會下載一個 `.json` 檔。**這個檔是秘密**，步驟 8 貼進 Render 之後就可以刪掉。

### 5. Google Drive：建立文件資料夾

1. 打開 <https://drive.google.com/drive/my-drive>，新增一個資料夾，例如「老爺華廈論壇文件」。
2. 把要給住戶下載的檔案放進去（本機 `Minyou_T_doc` 裡那 6 份 PDF 可以直接拖進去）。只有一般檔案會出現在論壇上；Google 文件、試算表這類線上格式不會，要先下載成 PDF 再放。
3. 在資料夾上按右鍵 →「共用」→ 貼上步驟 4 的服務帳號 email → 權限選「檢視者」→ 取消勾選「通知使用者」→「共用」。

   這裡要貼的是**服務帳號的 email**，結尾是 `.iam.gserviceaccount.com`。不是步驟 3 的用戶端 ID（結尾是 `.apps.googleusercontent.com`）：用戶端 ID 不是 email，貼了會出現「系統無法判讀開頭為…的電子郵件地址」。找不到服務帳號的 email 的話，用文字編輯器打開步驟 4 下載的 `.json` 檔，`client_email` 那一行引號裡的就是。
4. 點進資料夾，網址是 `https://drive.google.com/drive/folders/<一串代號>`。複製那一串代號，這就是資料夾 ID。

### 6. Neon：建立資料庫

1. 打開 <https://console.neon.tech/>，按「New Project」。
2. 專案名稱填 `minyou_t_forum`，Postgres 版本選 **18**（跟本機一樣），Region 選 **AWS Asia Pacific (Singapore)**。Region 建好之後不能改。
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
  - `minyou_t_forum-web`：**公開**（GitHub 免費方案的 Pages 只能用公開的 repo）
  - `minyou_t_forum-backend`：公開（教學範例；裡面沒有任何秘密）
  - `minyou_t_forum`：**私有**（這一層放的是維護筆記與規格）
- 把兩個子專案掛成 meta repo 的 submodule。

想自己建 repo 也可以：到 <https://github.com/new> 建上面三個，都不要勾「Add a README」，建完跟 Claude 說。想改公開或私有，也在這時候說。

---

## 第三段：你（Render、GitHub Pages）

### 8. Render：建立 backend 服務

**這一步已經在 2026-11-18 做完**：服務在 `https://minyou-t-forum-backend.onrender.com`。下面是當時的設定，之後要檢查或重建時用。

1. 打開 <https://dashboard.render.com/>。**建議先開一個新的 workspace 專門放這個服務**（左上角的 workspace 選單 → 新增）：免費方案每個 workspace 每月共用 750 小時，一個整個月都醒著的服務就會用掉 744 小時，跟別的服務放在一起會超過。
2. 按「New」→「Web Service」，連結 GitHub，選 `minyou_t_forum-backend`。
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
   | `ALLOWED_ORIGINS` | `https://beethoreven.github.io` |
   | `GOOGLE_CLIENT_ID` | 步驟 3 的用戶端 ID |
   | `FIRST_ADMIN_EMAIL` | 你要當管理員的 Google 帳號（你一個人） |
   | `SERVICE_ACCOUNT_JSON` | 步驟 4 下載的 `.json` 檔，用文字編輯器打開，整個內容貼上 |
   | `DRIVE_FOLDER_ID` | 步驟 5 的資料夾 ID |

   不要設 `DOCUMENTS_DIR`：它是本機用的，跟 Google Drive 的設定只能擇一。

5. 按「Create Web Service」，等它顯示 Live。設定有錯的話服務起不來，Logs 裡會用中文寫是哪一個設定有問題。
6. 複製畫面上方的網址（`https://….onrender.com`）。**這個網址貼給 Claude。**
7. 用瀏覽器打開 `https://<那個網址>/health`，看到 `{"status":"ok","version":"…"}` 就是 backend 起來了。`version` 是現在跑的那一版程式的代號，之後每次更新都會變。

### 9. GitHub Pages：讓 web 上線

**這一步已經在 2026-11-18 做完，可以跳過**：Claude 用 `gh` 開好了，網站在 <https://beethoreven.github.io/minyou_t_forum-web/>。下面是當時的設定，之後要檢查或重設時用。

1. 打開 <https://github.com/beethoreven/minyou_t_forum-web/settings/pages>。
2. Source 選「Deploy from a branch」，Branch 選 `main`、資料夾選 `/ (root)`，按「Save」。
3. 一兩分鐘後，網站會出現在 <https://beethoreven.github.io/minyou_t_forum-web/>。

---

## 第四段：Claude（接上正式的 backend）

### 10. 回來跟 Claude 說：「backend 的網址是 …」

**這一步已經在 2026-11-18 做完，可以跳過**：backend 的網址是 `https://minyou-t-forum-backend.onrender.com`，跟 web 原本填的一樣，所以 web 不用改。Claude 確認過 backend 的 `/health` 回 ok，線上的網站也連得到它。

Claude 會把這個網址填進 web 的 `js/config.js`，commit、push。GitHub Pages 一兩分鐘後更新。

---

## 第五段：你（驗證）

### 11. 走一遍

1. 打開 <https://beethoreven.github.io/minyou_t_forum-web/>。backend 如果剛好在休息，第一次要等一分鐘左右。
2. 按「使用 Google 帳戶登入」，用 `FIRST_ADMIN_EMAIL` 那個帳號。登入後右上角應該是「你的名字（管理員）」，還有「後台」。
3. 發一則公告、發一篇文章、回覆一則。
4. 「社區文檔」頁籤應該列出 Google Drive 資料夾裡的檔案，點一份確認下載得到。
5. **關掉分頁再打開**：應該還是登入狀態，不用再按一次登入。
6. 用另一個 Google 帳號（或請一位鄰居）登入：會看到註冊表單，送出後是「審核中」。回到你的帳號，在「後台」按「通過審核」，對方重新整理就能進來。

### 12.（選用）讓第一位訪客不用等

Render 免費方案的服務閒置 15 分鐘就休息，下一位訪客要等它醒來。web 已經會在有人開著頁面時每 10 分鐘碰一下 backend，但救不了「很久沒人來之後的第一位」。想連這個也解決：

1. 打開 <https://console.cron-job.org/jobs>，註冊後按「Create cronjob」。
2. URL 填 `https://<backend 的網址>/health`，排程選每 10 分鐘。
3. 存檔。

這支 `/health` 不碰資料庫，不會把 Neon 叫醒。做了這一步，這個 Render workspace 就不要再放別的醒著的服務（見步驟 8 的說明）。

### 13.（選用）把附圖放進 Google Drive 的 Pic（你，約五分鐘）

**附圖不用做這一步就能用**，預設存在資料庫。

論壇的程式沒辦法自己把檔案寫進你個人的 Google Drive（Google 的規定：服務帳號不能擁有檔案，設成編輯者也一樣）。想讓圖片出現在雲端資料夾的 `Pic` 裡，要靠一支你自己部署的小程式代為存檔。不做這一步，功能完全一樣，只是圖片不在 Google Drive 裡。

1. 用**文件資料夾主人的那個 Google 帳號**打開 <https://script.google.com/home>，按「新專案」。
2. 把編輯器裡原本的內容全部刪掉，貼上這個檔案的全部內容：<https://github.com/beethoreven/minyou_t_forum-backend/blob/main/tools/apps_script/pictures.gs>。專案名稱可以改成 `minyou_t_forum-pictures`，按存檔。
3. 左邊的齒輪「專案設定」→ 最下面「指令碼屬性」→「新增指令碼屬性」，加兩個：
   - `SECRET`：自己取一串夠長的亂碼（英數字，至少 30 個字）。**這是秘密**，等一下要原封不動填進 Render。
   - `FOLDER_ID`：文件資料夾的代號，跟 Render 的 `DRIVE_FOLDER_ID` 一樣。
4. 右上角「部署」→「新增部署作業」→ 類型按齒輪選「網頁應用程式」：
   - 執行身分：**我**
   - 誰可以存取：**所有人**
   - 按「部署」。第一次會要求授權：選你的帳號 →「進階」→「前往（不安全）」→「允許」。這個警告是因為指令碼是你自己寫的、沒有送給 Google 審核，屬於正常情況。
5. 複製部署完成後的「網頁應用程式」網址（`https://script.google.com/macros/s/…/exec`）。
6. 到 Render 的 `minyou-t-forum-backend` →「Environment」，加兩個環境變數，存檔：
   - `APPS_SCRIPT_URL`：上一步的網址
   - `APPS_SCRIPT_SECRET`：第 3 步的那串亂碼
7. Render 重新部署完之後，發一篇附圖的文章，再到 Google Drive 的 `Pic` 資料夾確認檔案在裡面。之前存在資料庫的圖不會搬過去，但照樣看得到。

「所有人」可以連到那個網址，但沒有密語的請求一律被拒絕，而且那支小程式只會動 `Pic` 資料夾，碰不到你 Google Drive 裡的其他東西。之後如果改了那支程式的內容，要在「部署」→「管理部署作業」建立新版本才會生效。

---

## 之後的日常

- **新住戶**：他自己用 Google 登入、填註冊表單，你（或版主）在後台按「通過審核」。
- **設版主**：後台把那個人的角色改成「版主」。版主可以發公告、刪改任何人的文章、審核與停用一般使用者，但不能改管理員的帳號，也不能把別人設成管理員。
- **住戶搬走**：後台把狀態改成「已停用」，他下一次操作就會被擋下。
- **換文件**：直接在 Google Drive 的資料夾裡加、刪、改名，論壇那邊重新整理就看得到。
- **改程式**：改完 push 到 GitHub，Render 與 GitHub Pages 會自動更新。
