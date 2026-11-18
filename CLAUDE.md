# minyou_t_forum — 給 Claude Code 的專案筆記

這份檔案是給任何一台機器上、任何一個新開的 Claude Code session 讀的，目的是讓你不用從零開始重新認識這個專案。各子專案的技術細節寫在程式的註解裡；這份檔案負責串起 meta repo 層級才看得出來的脈絡。

## 這是什麼

「老爺華廈論壇」（英文名稱 `minyou_t_forum`，跟資料夾同名）：小社區的住戶論壇，使用者是註冊並通過審核的住戶，規模先抓 100 人。

中文名稱是「華廈」（大樓的那個廈），不是「華夏」。使用者一開始打錯字，2026-11-18 更正，當時已經把專案裡所有地方改過。之後看到「華夏」就是漏改或又寫錯，要改回「華廈」。

**這個專案是開發教學範例**（2026-11-18 使用者說明）：功能不要複雜。有兩種做法可選時，選功能少、好懂的那一種；想加功能之前先問。

## 目前階段：正式版的程式寫完了，還沒上線

規格在 `docs/`，2026-11-18 由使用者宣布定案：`docs/spec-web.md`、`docs/spec-backend.md`。要改規格先問使用者，改完同步更新文件。文件裡每一條都標了來源：【指定】是使用者明確說的，照做、不要自己調整；【建議】是 Claude 提出的；【已確認】是使用者確認過的建議值。

經過（都在 2026-11-18）：

1. 第一階段先做了本機測試版：不登入、權限全開、文件讀本機資料夾。使用者看過後說「初版的教學 demo 完成」。
2. 使用者接著要求「正式做完」，並追加指定：主色改檜木紅；加入後台、開始區分權限，使用者目前只有他一個人；一般使用者有審核中與已審核，管理員與版主都是已審核，管理員可以做所有事，版主基本上也可以但不能動管理員的權限，一般使用者只能發文、不能發公告；使用者管理照 boo-king-king 與 zh-cn-to-tw 的做法。
3. 登入（Google）、註冊審核、角色權限、後台、讀 Google Drive 的模組、上線用的設定都寫好了，本機跑得起來。
4. 使用者說「建立並 push」之後，三個 repo 已經建立並 push：`minyou_t_forum-backend`、`minyou_t_forum-web` 公開，`minyou_t_forum`（這一層）私有。

### 接下來要做的事（照順序）

完整步驟在 `docs/sop-go-live.md`，那份是寫給使用者照著做的。

| 步驟 | 誰做 | 內容 |
|---|---|---|
| 1 | 使用者 | SOP 第 1 到 6 步：Google Cloud（登入用的用戶端 ID、服務帳號）、Google Drive 資料夾、Neon。用戶端 ID 已完成，其餘還不確定做到哪裡 |
| 2 | Claude | **已完成（2026-11-18）**：用戶端 ID 填進 `js/config.js` 與 `.env`；兩個子專案的 README；建 GitHub repo、commit、push、掛 submodule |
| 3 | 使用者 | SOP 第 8、9 步：Render、GitHub Pages |
| 4 | Claude | 使用者給了 backend 的網址之後：填進 `js/config.js`，commit、push |
| 5 | 使用者 | SOP 第 11 步驗證 |

- 進度（2026-11-18）：使用者已經建好登入用的用戶端 ID 並給了 Claude，已填進 `js/config.js` 與 `.env`。他在「把 Google Drive 資料夾共用給服務帳號」那一步卡住過：把用戶端 ID 當成服務帳號的 email 貼進共用視窗，Google Drive 回「系統無法判讀…的電子郵件地址」。已經跟他說明要貼的是服務帳號的 email，SOP 也補了說明。服務帳號建了沒有、Neon 建了沒有，還不知道。
- **push 是對外的動作，使用者說好才做。** 兩個子專案是公開的 repo，推上去就公開了；而且 backend 推到 `main` 會讓 Render 重新部署，web 推到 `main` 會更新 GitHub Pages。這一層（`minyou_t_forum`）是私有的，裡面有維護筆記，不要改成公開。本機 `gh` 已經登入帳號 `beethoreven`。
- 秘密（Neon 的連線字串、服務帳號的金鑰）只由使用者自己貼進 Render，不要請他貼到對話裡，也不要寫進任何檔案。

### 目前是暫時的東西

| 哪裡 | 現在的值 | 什麼時候換掉 |
|---|---|---|
| `js/config.js` 的正式 backend 網址 | `https://minyou-t-forum-backend.onrender.com`，是猜的 | 使用者在 Render 建好服務、給了實際的網址之後 |
| `.env` 的 `FIRST_ADMIN_EMAIL` | Claude 先填了使用者的 Gmail | 使用者如果要用別的 Google 帳號當管理員就改 |
| 本機開發資料庫 | 有一筆第一階段留下的帳號「測試使用者」（`local-test-user@localhost`，已停用），是一則測試公告的作者 | 不影響什麼；正式的資料庫是全新的，不會有它 |

### 還沒驗證過的

使用者要求測試從簡，而且有幾項要等他的帳號設定好才測得了。之後有人回報問題時，先從這裡懷疑起：

- **真的用 Google 登入**：用戶端 ID 已經填好，本機的登入按鈕畫得出來，主控台沒有「來源不被允許」的錯誤。但還沒有人真的按下去登入過（要使用者本人的 Google 帳號）。之前本機都是用 `tools/dev_session.py` 直接發憑證來測的。
- **真的連 Google Drive**：讀 Google Drive 的模組只用假的回應測過邏輯，沒有連過真的。
- **上線之後的一切**：Render、Neon、GitHub Pages、跨來源的請求、手機實機。
- 有驗證的：backend 的 190 個自動測試全過；本機在瀏覽器走過註冊 → 審核中 → 管理員在後台通過審核，重新整理後還是登入狀態。公告與文章的新增、編輯、刪除、回覆、文件下載在加上權限之後沒有再用瀏覽器操作過。

### 本機怎麼跑

```bash
# 資料庫：本機 PostgreSQL 18，port 5442，資料在 minyou_t_forum-backend/.localdb/
minyou_t_forum-backend/tools/local_db.sh start

# backend：http://localhost:5180
cd minyou_t_forum-backend && .venv/bin/python app.py

# web：http://localhost:8180
cd minyou_t_forum-web && python3 -m http.server 8180 --bind 127.0.0.1

# backend 的測試（會清空測試資料庫）
cd minyou_t_forum-backend && TEST_DATABASE_URL=postgresql://postgres@localhost:5442/minyou_t_forum_test .venv/bin/python -m pytest

# 不經過 Google，直接以某個 email 登入（印出來的那一行貼到瀏覽器的主控台）
cd minyou_t_forum-backend && .venv/bin/python tools/dev_session.py someone@example.com
```

- 第一次要先建虛擬環境：`cd minyou_t_forum-backend && python3.15 -m venv .venv && .venv/bin/pip install -r requirements-dev.txt`。
- backend 的本機設定在 `minyou_t_forum-backend/.env`（不進版控），格式見 `.env.example`。本機的文件來源是 `DOCUMENTS_DIR`，指向 meta repo 底下的 `Minyou_T_doc`（使用者指定）。
- 在 Claude Code 桌面版裡，backend 與 web 可以用 `.claude/launch.json` 的兩個設定啟動（`.claude/` 不進版控，換機器要重建）。backend 沒有自動重新載入，改了程式要重啟。
- port 是刻意避開其他專案的：其他專案的本機 PostgreSQL 用了 5434、5436。
- 改了既有資料表的欄位時，本機的開發資料庫不會自己跟著改（啟動時只會建立不存在的表），要手動下 ALTER TABLE，或把開發資料庫清掉重建。

## Repo 結構

這個 repo（`minyou_t_forum`）本身**不會被部署**，純粹是本機開發用的統一入口，透過 git submodule 掛著真正做事的兩個 repo。這一層在 <https://github.com/beethoreven/minyou_t_forum>（私有）。

| 資料夾 | 做什麼 | 目前狀態 |
|---|---|---|
| `minyou_t_forum-backend` | Flask API：登入、註冊審核、公告、文章、回覆、文件、後台 | submodule，<https://github.com/beethoreven/minyou_t_forum-backend>（公開）。還沒部署到 Render |
| `minyou_t_forum-web` | 不用框架、沒有 build 流程的 web | submodule，<https://github.com/beethoreven/minyou_t_forum-web>（公開）。GitHub Pages 還沒開 |
| `Minyou_T_doc` | 本機測試用的文件資料夾，使用者放的檔案 | 被 `.gitignore` 忽略，不進版控 |
| `docs` | 規格與上線 SOP | 在 meta repo 裡 |

使用者其他專案（all-mo-diary、mama-fufood、mama-stocker、fireless-war）的 backend 共用 router-backend。這個專案用獨立的 backend repo 與獨立的 Render 服務，不掛進 router-backend（2026-11-18 使用者確認），理由見 `docs/spec-backend.md` 第 2 節。

- 子 repo 命名一律以專案全名 `minyou_t_forum` 開頭，不能縮寫。子 repo 的名稱是 `minyou_t_forum-backend`、`minyou_t_forum-web`（2026-11-18 使用者確認）。Render 的服務名稱不能有底線，所以是 `minyou-t-forum-backend`（只換分隔符號）。
- `.gitmodules` 裡的子模組網址用 HTTPS（`https://github.com/beethoreven/<repo>.git`），不要用 SSH host alias，那種寫法綁死特定一台機器的 `~/.ssh/config`，換機器會解析失敗。這台機器上各 repo 自己的 `origin` 可以用 SSH 別名 `github.com-beethoreven`。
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

- 上線：見上面「接下來要做的事」。目前等使用者做完第 1 步剩下的部分與第 3 步（Render、GitHub Pages），並回報 backend 的網址。
- 兩個子專案的 README 寫的步驟（本機執行、部署）還沒有人照著從頭跑過一次，上線時順便核對。
