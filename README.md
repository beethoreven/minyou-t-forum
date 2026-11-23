# minyou-t-forum

## 中文

「老爺華廈論壇」專案總覽 repo，透過 git submodule 把各子系統掛在一起，方便一次 `clone` 齊全部程式碼。這個 repo 本身**不會被部署**——各子系統各自連到自己的 repo 做部署，這裡純粹是本機開發時的統一入口。各子系統的技術細節請見各自 repo 的 README。

### 子系統

| 子系統 | Repo | 部署/產出 |
|---|---|---|
| 後端 API（Flask、PostgreSQL） | [`minyou-t-forum-backend`](https://github.com/beethoreven/minyou-t-forum-backend) | Render |
| 前端網站（不用框架、沒有 build 流程） | [`minyou-t-forum-web`](https://github.com/minyou-t-forum/minyou-t-forum-web) | GitHub Pages（`https://minyou-t-forum.github.io/minyou-t-forum-web/`） |

用 Google 帳號登入，註冊後要經過審核；角色分成一般使用者、版主、管理員。

### 上線 SOP

兩個子系統各自的部署步驟寫在它們的 README。但有三個值是互相引用的，缺任何一個登入都會失敗，所以整套照順序做的步驟放在這一層的 [`docs/sop-go-live.md`](docs/sop-go-live.md)：

- 前端的來源（`https://minyou-t-forum.github.io`，不含路徑）要填進後端的 `ALLOWED_ORIGINS`，也要填進 Google OAuth 用戶端 ID 的「已授權的 JavaScript 來源」。網站搬到這個網址之前用的舊來源 `https://beethoreven.github.io`，目前兩邊也都還留著，之後會拿掉。
- 後端的網址要填進前端的 `js/config.js`。
- Google OAuth 用戶端 ID 要同時填進後端的 `GOOGLE_CLIENT_ID` 與前端的 `js/config.js`。

### 本機執行

需要 Python 3.15 與 PostgreSQL 18（`brew install postgresql@18`）。

```bash
# 第一次：建立 backend 的虛擬環境與設定檔（.env 裡的 GOOGLE_CLIENT_ID 與 FIRST_ADMIN_EMAIL 要自己填）
cd minyou-t-forum-backend
python3.15 -m venv .venv && .venv/bin/pip install -r requirements-dev.txt
cp .env.example .env
cd ..

# 每次：啟動資料庫、backend、web（backend 與 web 各佔一個終端機）
minyou-t-forum-backend/tools/local_db.sh start
cd minyou-t-forum-backend && .venv/bin/python app.py
cd minyou-t-forum-web && python3 -m http.server 8180 --bind 127.0.0.1
```

然後用瀏覽器打開 `http://localhost:8180`。「社區文檔」頁籤列出的是 `.env` 裡 `DOCUMENTS_DIR` 那個資料夾的檔案。

### 使用方式

**第一次拿到全部程式碼：**

```bash
git clone --recurse-submodules https://github.com/beethoreven/minyou-t-forum.git
```

**已經 clone 過，只是要把子模組抓齊：**

```bash
git submodule update --init --recursive
```

**更新某個子模組到它自己 repo 的最新版本：**

```bash
cd <子模組資料夾>
git pull origin main
cd ..
git add <子模組資料夾>
git commit -m "Update <子模組> submodule pointer"
```

最後這個 `git add` + `commit` 不能省略——沒做的話，子模組本機檔案雖然是新的，但這個 repo 記錄的「該指向哪個 commit」還是舊的，別人 `clone` 還是會抓到舊版本。

---

## English

The project-overview repo for *老爺華廈論壇*, wiring its subsystems together via git submodules so the whole codebase can be pulled with a single `clone`. This repo itself **is never deployed** — each subsystem connects to its own repo for deployment; this one is purely a unified local-dev entry point. For technical details, see each subsystem's own README.

### Subsystems

| Subsystem | Repo | Deployment/Output |
|---|---|---|
| Backend API (Flask, PostgreSQL) | [`minyou-t-forum-backend`](https://github.com/beethoreven/minyou-t-forum-backend) | Render |
| Frontend (no framework, no build step) | [`minyou-t-forum-web`](https://github.com/minyou-t-forum/minyou-t-forum-web) | GitHub Pages (`https://minyou-t-forum.github.io/minyou-t-forum-web/`) |

Members sign in with a Google account and are reviewed after registering; roles are regular user, moderator and administrator.

### Setup Guide

Each subsystem's own deployment steps are in its README. But three values reference each other, and sign-in fails if any one is missing, so the full ordered procedure lives at this level in [`docs/sop-go-live.md`](docs/sop-go-live.md):

- The frontend's origin (`https://minyou-t-forum.github.io`, without a path) goes into the backend's `ALLOWED_ORIGINS` and into the Google OAuth client ID's "Authorized JavaScript origins". The origin used before the site moved to this address, `https://beethoreven.github.io`, is still listed in both places for now and will be removed later.
- The backend's URL goes into the frontend's `js/config.js`.
- The Google OAuth client ID goes into both the backend's `GOOGLE_CLIENT_ID` and the frontend's `js/config.js`.

### Running locally

Requires Python 3.15 and PostgreSQL 18 (`brew install postgresql@18`).

```bash
# First time: create the backend's virtual environment and settings file (fill in GOOGLE_CLIENT_ID and FIRST_ADMIN_EMAIL in .env yourself)
cd minyou-t-forum-backend
python3.15 -m venv .venv && .venv/bin/pip install -r requirements-dev.txt
cp .env.example .env
cd ..

# Every time: start the database, the backend and the web (backend and web each take a terminal)
minyou-t-forum-backend/tools/local_db.sh start
cd minyou-t-forum-backend && .venv/bin/python app.py
cd minyou-t-forum-web && python3 -m http.server 8180 --bind 127.0.0.1
```

Then open `http://localhost:8180` in a browser. The 社區文檔 tab lists the files in the folder that `DOCUMENTS_DIR` in `.env` points to.

### Usage

**First time cloning everything:**

```bash
git clone --recurse-submodules https://github.com/beethoreven/minyou-t-forum.git
```

**Already cloned, just need to fetch the submodules:**

```bash
git submodule update --init --recursive
```

**Updating a submodule to its own repo's latest version:**

```bash
cd <submodule-folder>
git pull origin main
cd ..
git add <submodule-folder>
git commit -m "Update <submodule> submodule pointer"
```

That final `git add` + `commit` cannot be skipped — without it, the submodule's local files are up to date, but this repo's recorded "which commit to point at" is still stale, so anyone else who `clone`s it will still get the old version.
