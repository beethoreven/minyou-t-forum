# 老爺華廈論壇（minyou-t-forum）backend 規格

狀態：**已定案**（2026-11-18 使用者宣布）。同一天使用者追加了第二批指定（權限的分法、後台、使用者管理照 boo-king-king 與 zh-cn-to-tw 的做法），上線之後又追加了第三批（公告附圖、從後台上傳文檔、文檔放他的 Google Drive 而且之後要能換帳號），這份文件已經照新的指定改過。之後要改規格，先問使用者，改完同步更新這份文件。

標記的意思跟 `spec-web.md` 一樣：【指定】使用者明確說的；【建議】Claude 提出、使用者隨時可以改；【已確認】使用者確認過的建議值。

## 1. 原則

- 這是開發教學範例，從簡。【指定】不加快取、背景工作、排程，也不加沒被要求的功能。
- backend 是唯一的把關。【指定】畫面上的鎖只是顯示效果，每一個要保護的 API 都自己檢查登入憑證、帳號狀態與角色。
- 做法盡量跟使用者其他專案的 backend 一致。使用者管理照 boo-king-king 與 zh-cn-to-tw。【指定】

## 2. 技術與部署

| 項目 | 選擇 | 來源 |
|---|---|---|
| 語言與框架 | Python、Flask | 【建議】跟其他專案的 backend 一致 |
| 資料庫 | PostgreSQL 18，用 Neon | 【建議】同上 |
| 部署 | Render，用 gunicorn 啟動（`wsgi.py`） | 【建議】同上 |
| 版本 | Python 與每個套件都用當下最新的正式版，釘在 `.python-version` 與 `requirements.txt`（2026-11-18 查過） | 【指定】 |
| Repo | 獨立的 repo `minyou-t-forum-backend`、獨立的 Render 服務，不掛進 router-backend | 【已確認】 |

- 獨立 repo 的理由：教學範例要能單獨 clone、單獨執行；論壇的使用者是住戶，不適合跟自用的專案綁在同一個服務裡一起停機。
- 獨立服務的代價：Render 免費方案的 750 小時是整個 workspace 共用的，同一個 workspace 放兩個保持醒著的服務會超過。上線 SOP 建議這個服務單獨放一個 workspace。
- Render 與 Neon 要開在同一區（新加坡）。不同區的話，每次連資料庫都要跨區往返好幾趟，其他專案量過，差了幾十倍。【建議】
- 每個請求自己開一條資料庫連線，不用連線池。Render 免費方案會把閒置的服務凍結，連線池裡的連線醒來後會卡死。【建議】
- gunicorn 只開一個 worker。【建議】
- 本機開發與測試用本機的 PostgreSQL 18，版本跟 Neon 一致。【指定】

程式結構【建議】：

| 位置 | 負責 |
|---|---|
| `app.py` | 路由。每個要保護的路由第一件事都是檢查身分 |
| `wsgi.py` | 正式環境的進入點 |
| `config.py` | 設定的唯一讀取點 |
| `auth_utils/` | `google_auth.py` 驗證 Google 憑證、`sessions.py` 登入憑證、`access.py` 權限規則 |
| `db/` | 連線、建表、各資料表的讀寫。附圖的內容在 `pictures.py` |
| `documents/` | 文件的清單、下載、上傳、刪除。`local_folder.py` 用本機資料夾，`google_drive.py` 用 Google Drive，介面相同 |
| `tools/` | `local_db.sh` 本機資料庫、`dev_session.py` 本機開發時直接發登入憑證、`apps_script/documents.gs` 代為把文檔存進 Google Drive 的小程式 |
| `tests/` | pytest 測試 |

## 3. 資料表【建議】

### users（成員）

| 欄位 | 型別 | 說明 |
|---|---|---|
| `id` | bigint，自動編號，主鍵 | |
| `email` | text，不可重複，必填 | 帳號：Google 驗證過的 email，一律存小寫 |
| `display_name` | text，必填 | 顯示名稱 |
| `unit_no` | text，預設空字串 | 戶號。註冊時必填；第一位管理員沒有經過註冊，所以可以是空的 |
| `role` | text，預設 `member` | `member` 一般使用者、`moderator` 版主、`admin` 管理員 |
| `status` | text，必填 | `pending` 審核中、`approved` 已審核、`disabled` 已停用 |
| `created_at` | timestamptz | 註冊（或第一次以管理員身分登入）的時間 |

還沒註冊的人在這張表裡沒有資料。

### sessions（登入憑證）

| 欄位 | 型別 | 說明 |
|---|---|---|
| `token_hash` | text，主鍵 | 登入憑證的 SHA-256。資料庫不存憑證原文，資料庫外洩時別人拿不到能用的憑證 |
| `email` | text | 這張憑證是誰的。用 email 不用 users.id：還沒註冊的人也要能登入，才能填註冊表單 |
| `created_at` | timestamptz | |
| `last_seen_at` | timestamptz | 最後一次使用的時間，算到期用 |

### announcements（公告）、posts（文章）

兩張表欄位相同：`id`、`title`、`body`、`author_id`（指向 users）、`created_at`、`updated_at`。

### replies（回覆）

`id`、`post_id`（指向 posts，文章刪除時回覆一起刪）、`body`、`author_id`、`created_at`。

### post_images、announcement_images（哪一張圖屬於誰）

兩張表欄位相同：`id`、`post_id` 或 `announcement_id`（指向文章或公告，刪除時這裡的紀錄一起刪）、`file_id`（指到 stored_pictures 的 `id`）、`created_at`。

### stored_pictures（附圖的內容）

`id`（隨機產生的代號）、`content`（圖片本身，JPEG）、`created_at`。公告或文章刪除時，backend 在同一筆交易裡把它的圖片一起刪掉。

`post_images` 與 `stored_pictures` 分成兩張表，是附圖還可能存到別的地方時留下來的設計。線上已經有資料，所以沒有合併。

### 共通規則

- 時間一律存 UTC，API 回 ISO 8601 格式，web 顯示時轉成台灣時間。
- 內文存純文字原文，backend 不轉換、不跳脫。web 顯示時一律當文字放進頁面，不當 HTML。
- **刪除是真的刪掉，不是標記成已刪除。【已確認】** 理由：最簡單，每一句查詢都不用記得排除已刪除的資料。代價：刪錯了救不回來，也查不到被刪的內容。
- 成員不會被刪除，只會被停用，所以文章的作者永遠查得到。
- 文件沒有資料表，清單直接向文件的來源查（第 6 節）。資料庫裡不記任何 Google Drive 的檔案代號，這是之後能換帳號的前提。
- 服務啟動時自動建立還不存在的表。不用資料庫遷移工具；之後要改既有的表，另外寫 SQL 手動執行。

## 4. 登入與權限檢查

### 4.1 登入流程【指定】（照 google-auth）

1. web 拿到 Google 的 ID Token，送到 `POST /auth/login`。
2. backend 驗證一次：簽章、有沒有過期、是不是發給自己的 `GOOGLE_CLIENT_ID`、email 有沒有驗證過。
3. 產生一個隨機的登入憑證。資料庫存它的 SHA-256，原文只回給 web 這一次。
4. 之後 web 每個請求都帶 `Authorization: Bearer <登入憑證>`。Google 的 ID Token 不再使用。

- 任何 Google 帳號都能登入：還沒註冊的人要先登入，才能填註冊表單。登入不代表能用論壇，能不能用是每個請求另外檢查的。（跟 boo-king-king 一樣。）
- 第一位管理員：email 等於 `FIRST_ADMIN_EMAIL` 的帳號，每次登入都會被設成已審核的管理員。這個帳號不經過審核，也不會被別人鎖在外面。
- Google 連不上（抓不到 Google 的公鑰）回 503，不把人登出。憑證真的無效才回 401。

### 4.2 登入憑證的有效期【建議】

- 滑動到期：連續 90 天沒有任何請求才失效（`SESSION_IDLE_DAYS`）。有在用就不會過期。
- `last_seen_at` 距離上次寫入超過 60 秒才更新，避免每個請求都寫資料庫。
- 登出就是刪掉那一筆 session。找不到也算成功。
- 過期的 session 在有人登入時順手清掉，不另外開排程。

### 4.3 每個請求怎麼檢查

檢查分三層，前一層過了才看下一層（`auth_utils/access.py`）：

| 層 | 條件 | 不通過時 |
|---|---|---|
| 已登入 | 憑證查得到、沒過期 | 401，代碼 `not_signed_in` |
| 已審核 | users 表裡有他，而且狀態是已審核 | 403，代碼 `unregistered`（還沒註冊）、`pending`（審核中）或 `disabled`（已停用） |
| 角色 | 夠不夠格做這件事 | 403，代碼 `forbidden` |

- 帳號狀態與角色每個請求都直接查資料庫，不做快取，也不寫進登入憑證。所以停用帳號、改角色，都是下一個請求就生效。
- 三種「已登入但不能用」用不同的代碼，web 才知道該顯示註冊表單、審核中，還是帳號無法使用。

### 4.4 角色【指定】

管理員 ⊃ 版主 ⊃ 一般使用者，權限一層包一層。完整的表在 `spec-web.md` 第 3 節。

後台改一個帳號時的規則：

- 誰都不能改自己的角色與狀態。
- 版主不能改管理員的帳號（任何欄位），也不能把別人設成管理員。
- 不能把帳號改回審核中。
- 版主與管理員必須是已審核的帳號。

### 4.5 防濫用【指定：照 boo-king-king 加安全機制，不要讓人狂打 API、狂寫文章】

做法照 boo-king-king 的 `auth_utils/guard.py`：每個帳號各算各的、記在記憶體、管理員不限。boo-king-king 還有累進記點與自動停權，這裡沒有搬過來（從簡）；被限制只是暫時不能操作，要停用由版主或管理員在後台做。【建議】

| 限制 | 數字【建議】 | 怎麼算 |
|---|---|---|
| 請求的頻率 | 每個帳號每分鐘 120 個請求 | 記憶體；每個帶登入憑證的請求算一次，包含還沒註冊、審核中的人 |
| 發文章 | 10 分鐘 5 篇、一天 30 篇 | 數資料庫裡他最近發了幾篇 |
| 回覆 | 10 分鐘 20 則、一天 200 則 | 同上 |
| 登入憑證 | 一個帳號最多留 10 張 | 登入時把最舊的作廢 |

- 超過回 429：請求頻率是代碼 `rate_limited`，帶 `Retry-After`；發文數量是 `write_limited`。訊息裡會說多久之後可以再試。
- 管理員不受請求頻率與發文數量的限制，理由跟 boo-king-king 一樣：唯一的管理員被系統擋在外面，就沒有人能處理了。版主會被限制。
- 請求頻率記在記憶體，所以 gunicorn 只能開一個 worker；服務重啟時計數歸零。
- 沒登入的請求不算在裡面，也沒有另外擋（它們碰不到資料，但還是會佔用服務的資源）。這是已知的缺口。
- 數字都寫在 `auth_utils/guard.py` 最上面，要調直接改。

## 5. API

共通規則：

- 請求與回應都是 JSON，只有上傳文檔的請求是 `multipart/form-data`（瀏覽器上傳檔案的標準格式）。錯誤一律回 `{"error": "給人看的訊息", "code": "代碼"}`。
- 列表一次 20 筆，新的在前面。要下一批時帶 `?before=<上一批最後一筆的 id>`，回應裡的 `has_more` 說還有沒有。
- 成員列表與文章的回覆不分頁，一次回全部（規模小）。
- 請求大小上限 64 KB；新增公告與文章因為可以附圖，放寬到 3 MB；上傳文檔是 10 MB 再加一點表單格式的空間。
- 只接受 `ALLOWED_ORIGINS` 列出的 web 來源。
- `GET /health` 不碰資料庫，給保活用。它也回現在跑的是哪一版：git commit 的前七碼，來自 Render 自動設定的 `RENDER_GIT_COMMIT`；本機是 `local`。push 之後用它確認 Render 換版了沒有。

| 方法與路徑 | 誰可以用 | 做什麼 |
|---|---|---|
| `POST /auth/login` | 任何人 | 用 Google 的 ID Token 換登入憑證 |
| `POST /auth/logout` | 任何人 | 讓帶來的憑證失效 |
| `GET /auth/status` | 已登入 | 回目前的狀態與角色。憑證有效就回 200（包含還沒註冊、審核中、已停用），憑證無效才回 401 |
| `POST /auth/register` | 已登入、還沒有帳號 | 送出顯示名稱與戶號，建立審核中的一般使用者 |
| `GET /announcements`、`GET /announcements/<id>` | 已審核 | 公告列表、公告內容 |
| `GET /announcements/<id>/images/<圖片編號>` | 已審核 | 公告的一張附圖 |
| `POST /announcements` | 版主、管理員 | 新增公告。附圖的規則跟 `POST /posts` 一樣 |
| `PUT /announcements/<id>`、`DELETE /announcements/<id>` | 版主、管理員 | 編輯、刪除公告（附圖一起刪） |
| `GET /posts`、`GET /posts/<id>` | 已審核 | 文章列表（含回覆數）、文章內容與全部回覆 |
| `POST /posts` | 已審核 | 新增文章。可以附最多五張圖，放在請求的 `images` 裡，每張是 base64 編碼的 JPEG、最多 300 KB |
| `GET /posts/<id>/images/<圖片編號>` | 已審核 | 文章的一張附圖 |
| `PUT /posts/<id>`、`DELETE /posts/<id>` | 作者本人、版主、管理員 | 編輯、刪除文章（回覆與附圖一起刪） |
| `POST /posts/<id>/replies` | 已審核 | 回覆 |
| `DELETE /replies/<id>` | 作者本人、版主、管理員 | 刪除回覆 |
| `GET /documents`、`GET /documents/<file_id>/download` | 已審核 | 文件清單、下載 |
| `GET /admin/users` | 版主、管理員 | 成員列表，審核中的排最前面 |
| `PUT /admin/users/<id>` | 版主、管理員 | 改顯示名稱、戶號、角色、狀態。回應的 `changed` 說這次有沒有真的改到東西 |
| `GET /admin/documents` | 版主、管理員 | 回 `can_upload`（能不能從後台上傳）、`max_bytes`（一個檔案的上限）、`manage_url`（不能上傳時，要去哪個網址放檔案） |
| `POST /admin/documents` | 版主、管理員 | 上傳一份文檔，表單欄位名稱是 `file`。同名的檔案會被取代 |
| `DELETE /admin/documents/<file_id>` | 版主、管理員 | 刪除一份文檔 |

檢查規則：

- 字數：標題 1 到 100 字、公告與文章內文 1 到 10,000 字、回覆 1 到 2,000 字、顯示名稱 1 到 30 字、戶號最多 30 字（註冊時必填）。去掉頭尾空白後算。
- 字數的算法 web 與 backend 要一致，都算 Unicode 字元數（JavaScript 用 `[...text].length`，不是 `text.length`）。
- 註冊時角色與狀態寫死成一般使用者、審核中，請求裡多送的值不採用。已經有帳號的人（不管什麼狀態）不能再註冊。

## 6. 社區文檔與附圖

- 文件放在 Google Drive，先串使用者自己的。【指定】
- 檔案不公開，下載經過 backend。【已確認】
- 讀（清單、下載）用 Google 的服務帳號讀一個指定的資料夾：使用者在自己的 Google Drive 把那個資料夾分享給服務帳號的 email，權限選「檢視者」。權限範圍只申請唯讀。【建議】
- 清單：每次請求向 Google Drive 查一次，不做快取，照檔名排序。Google Drive 一次查不完時要把後面的也查完，不能默默漏掉。【建議】
- **只列一般檔案（PDF、Word、Excel、圖片等）。Google 文件、試算表、簡報這類線上格式，還有子資料夾，不會出現在清單裡。【已確認】**
- 下載：先確認這個檔案真的在指定的資料夾裡，再把內容從 Google Drive 轉給瀏覽器，邊收邊送。【建議】
- 對外的連線一律設逾時：讀 Google Drive 是 10 秒，請小程式存檔是 120 秒。讀不到時回 503，文件頁籤顯示「暫時讀不到文件」，其他頁籤不受影響。【建議】
- 本機開發與測試改用本機的一個資料夾（`DOCUMENTS_DIR`），不用連 Google Drive；後台上傳的檔案直接放進那個資料夾。兩種來源介面相同，設定只能擇一。【建議】

### 6.1 從後台上傳與刪除

【指定，2026-11-18：「我要的是從介面上可以丟檔案上去，不是開路徑給我」「未來操作的人可能都是 3C 白痴，這件事不能複雜化」。已確認：「那就照小程式做吧」】

卡住的地方是 backend 自己寫不進使用者的 Google Drive（原因在 6.4）。所以寫入是請一支小程式（Apps Script，`tools/apps_script/documents.gs`）代勞：

- 它由資料夾的主人部署成網頁應用程式、用主人的身分執行，所以放進去的檔案算主人的、用主人的空間。
- 流程：瀏覽器把檔案傳給 backend（要是版主或管理員）→ backend 檢查檔名與大小 → 用 JSON 把檔案交給小程式 → 小程式放進資料夾。瀏覽器不直接連小程式。
- backend 跟小程式之間用一個只有兩邊知道的密語確認身分（`APPS_SCRIPT_SECRET` 與小程式的指令碼屬性 `SECRET`）。小程式只會動指定的那一個資料夾（指令碼屬性 `FOLDER_ID`）。
- 一個檔案最多 10 MB。【建議】檔名保留中文，只拿掉路徑、擋掉隱藏檔與控制字元，最多 100 字。
- 上傳同名的檔案，新的放進去之後，舊的才丟進垃圾桶。刪除也是丟進垃圾桶。Google Drive 的垃圾桶留 30 天，刪錯了主人救得回來。【建議】
- 沒有設定小程式（`APPS_SCRIPT_URL` 沒填）時，文檔照樣讀得到，`GET /admin/documents` 回 `can_upload: false`，後台改成顯示「開啟文檔的資料夾」的按鈕。【建議】上線之後、使用者還沒部署小程式之前就是這個狀態。
- 設定不對時（密語對不上、資料夾代號不對、網址或部署方式不對），回給後台的錯誤訊息會寫出該檢查哪一項設定。訊息裡只有設定的名稱，沒有設定的值。【建議】使用者自己設定時看得到線索，不用翻 Render 的 log。

### 6.2 保留換帳號的空間

【指定：「你要保留未來可能改變這個公用檔案對應帳號的空間」】

存放文檔的 Google 帳號沒有寫死在任何地方：

- backend 只認三個設定：`DRIVE_FOLDER_ID`、`APPS_SCRIPT_URL`、`APPS_SCRIPT_SECRET`。
- 小程式只認它自己的兩個指令碼屬性，程式碼裡沒有任何帳號或資料夾。
- 資料庫不記任何 Google Drive 的檔案代號；文件有哪些，以資料夾裡現在有什麼為準。

所以要改由另一個 Google 帳號放文檔時，新的主人準備一個資料夾（分享給同一個服務帳號）、部署一份同樣的小程式，再把那三個設定換成新的。程式、資料庫、web 都不用動。步驟在 `sop-go-live.md` 的「以後要換一個 Google 帳號放文檔」。

服務帳號與 Google 登入用的用戶端 ID 在使用者的 Google Cloud 專案裡，跟「檔案是誰的」無關，換放檔案的帳號時不用動它們。

### 6.3 附圖存資料庫

【指定：文章與公告都可以附圖，最多五張、480P。已確認：存資料庫】

- 公告與文章都可以附圖，規則相同。使用者一開始指定圖片放雲端資料夾底下的 `Pic`，後來說「其他人的圖片就走 DB」，之後列出三個要求時也同意附圖都存資料庫、只有社區文檔放 Google Drive。
- 圖片存在 `stored_pictures` 表。`post_images`、`announcement_images` 記哪一張圖屬於誰。
- web 先把圖縮成 480P 的 JPEG 才上傳，backend 只檢查張數、大小（每張最多 300 KB）、檔頭，不做影像處理。
- 新增時，內文、圖片、兩者的對應在同一筆資料庫交易裡寫入；刪除也是。不會留下沒有人用的圖。
- 看圖要是已審核的成員，而且要同時說出是哪一則公告或哪一篇文章的圖，所以沒辦法用猜的拿到別的圖。
- 為什麼附圖不走小程式放進 Google Drive：附圖是每一位住戶發文都會用到的，走小程式的話每次發文都要等外面的服務，它出狀況時就發不出去。480P 的圖一張只有幾十 KB，Neon 免費方案的容量大約 0.5 GB，放得下上萬張。接近上限時再考慮搬到物件儲存。
- 小程式原本是寫來存圖片的（`pictures.gs`），現在改成只管文檔（`documents.gs`）。線上從來沒有部署過舊的那一支，所以沒有任何一張圖在 Google Drive，不需要搬資料。

### 6.4 為什麼 backend 寫不進個人的 Google Drive

2026-11-18 查證：服務帳號在 Google Drive 沒有自己的儲存空間，在別人（個人帳號）的資料夾裡建立檔案會被拒絕，錯誤是 `storageQuotaExceeded`、訊息是「Service Accounts do not have storage quota」。把資料夾共用給服務帳號並給編輯權限也沒用。Google 建議的兩條路是共用雲端硬碟（要 Google Workspace，個人帳號沒有）或用資料夾主人的身分寫入。Google 官方文件也這樣寫（Drive API 的 [Shared drives overview](https://developers.google.com/workspace/drive/api/guides/about-shareddrives) 與 [Resolve errors](https://developers.google.com/workspace/drive/api/guides/handle-errors)：「Service accounts don't have storage quota and can't own any files」）。在這個專案沒有實際試過。

使用者在 2026-11-18 提過的做法，以及結論：

- **照 all-mo-diary、mama-fufood 的做法**：那兩個 App 是用「每位使用者自己的 Google 授權」（`drive.appdata`、`drive.file`）把檔案存進**他自己的**雲端硬碟（見 `mama-fufood-app/lib/services/drive_store.dart`）。論壇要的是不管誰上傳，檔案都進同一個人的資料夾：別人的授權寫不進去。如果上傳的人永遠只有資料夾的主人，這條路可以用、而且不用小程式；但使用者說之後會有別人操作，所以沒有採用。小程式「用資料夾主人的身分執行」，就是這個做法搬到伺服器這一邊的版本。
- **把服務帳號設成編輯者**：沒用。限制不在權限，而在服務帳號不能擁有檔案。
- **文檔也存資料庫**：Claude 提過，使用者否決了：他要的是文檔放他的 Google Drive。

## 7. 設定（環境變數）【建議】

名稱沿用其他專案已經在用的。每一個怎麼取得寫在 repo 的 `.env.example`。

| 名稱 | 必填 | 說明 |
|---|---|---|
| `DATABASE_URL` | 必填 | PostgreSQL 的連線字串 |
| `ALLOWED_ORIGINS` | 必填 | 允許呼叫這個 backend 的 web 來源，逗號分隔，不含路徑、結尾沒有斜線 |
| `GOOGLE_CLIENT_ID` | 必填 | Google 登入用的 OAuth 用戶端 ID，web 的 `js/config.js` 要填同一個 |
| `FIRST_ADMIN_EMAIL` | 必填 | 第一位管理員的 Google 帳號 |
| `SERVICE_ACCOUNT_JSON`、`DRIVE_FOLDER_ID` | 正式環境必填 | 讀 Google Drive 用的服務帳號金鑰與資料夾 ID |
| `APPS_SCRIPT_URL`、`APPS_SCRIPT_SECRET` | 選填，兩個要一起填 | 代為把文檔存進 Google Drive 的小程式的網址與密語。沒填的話文檔照樣讀得到，但後台不能上傳 |
| `DOCUMENTS_DIR` | 本機必填 | 本機的文件資料夾，後台上傳的檔案直接放進去。跟上面四個只能擇一 |
| `SESSION_IDLE_DAYS` | 選填，預設 90 | 登入憑證閒置幾天失效 |
| `PORT` | 選填，預設 5180 | 本機啟動用的 port |

- 必填的設定沒設、格式不對、值被引號包住，服務直接起不來，並說明是哪一個。訊息不印出設定的值。
- 秘密不進版控、不印進 log。

## 8. 這一版不做

快取、背景工作與排程、連線池、資料庫遷移工具、email 通知、公告與文章發出後更換附圖、文檔的改名、搜尋、操作紀錄（誰審核、誰刪文）、在後台直接新增成員、累進記點與自動停權。

已知的限制：任何 Google 帳號都能登入並送出註冊。有人亂送時，版主或管理員把他停用即可。沒登入的大量請求沒有另外擋（見 4.5）。

## 9. 驗收

自動測試（pytest，用測試資料庫，不連 Google）已經涵蓋：

- 每一個要保護的路由，沒帶憑證或帶假憑證都回 401。
- 註冊、審核中、通過審核、停用，每個狀態的回應與代碼；停用是下一個請求就生效。
- 一般使用者不能發公告、不能改或刪別人的文章、進不了後台；版主可以，但不能動管理員。
- 誰都不能改自己的角色與狀態；第一位管理員重新登入就恢復。
- 登入憑證閒置過期、登出、重新啟動之後憑證還能用、資料庫不存憑證原文。
- 讀 Google Drive 的邏輯（翻頁、略過線上格式、不在資料夾裡的檔案拒絕下載）。這一項用假的回應測，沒有連過真的 Google Drive。
- 公告與文章的附圖：張數、大小、檔頭的檢查；刪除時圖片一起刪；內文被拒絕時圖片不會留下來。
- 後台上傳與刪除文檔：只有版主與管理員能用、檔名的檢查、大小上限、同名取代；請小程式存檔的那一段（送出的內容、各種失敗的回應會變成什麼訊息）用假的回應測。小程式本身在 Google 那邊執行，不在自動測試裡。

上線之後要在實機確認的寫在 `sop-go-live.md` 第 11 步，包含關掉分頁再打開還是登入狀態、手機上下載一份中文檔名的文件。

## 10. 上線

步驟見 `sop-go-live.md`。

## 11. 待確認事項

目前沒有。

2026-11-18 使用者確認下面四項都照建議值做，文件裡標成【已確認】：

1. backend 用獨立的 repo 與獨立的 Render 服務，不掛進 router-backend（第 2 節）。
2. 刪除是真的刪掉，救不回來（第 3 節）。
3. 文件清單只列一般檔案，Google 文件這類線上格式不列（第 6 節）。
4. 子 repo 的名稱：`minyou-t-forum-backend`、`minyou-t-forum-web`。（原本是底線的 `minyou_t_forum-…`，2026-11-19 使用者決定整個專案改用連字號。）
