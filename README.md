# minyou-t-forum

## 中文

「老爺華廈論壇」的總覽 repo，透過 git submodule 把後端與前端兩個子系統掛在一起，方便一次 `clone` 齊全部程式碼。這個 repo 本身**不會被部署**，各子系統各自部署；技術細節與各自的架設步驟請見各子系統的 README。

### 子系統

| 子系統 | Repo | 部署/產出 |
|---|---|---|
| 後端 API（Flask、PostgreSQL） | [`minyou-t-forum-backend`](https://github.com/beethoreven/minyou-t-forum-backend) | Render |
| 前端網站（不用框架、沒有 build 流程） | [`minyou-t-forum-web`](https://github.com/minyou-t-forum/minyou-t-forum-web) | GitHub Pages |

### 上線 SOP

兩個子系統各自的部署步驟寫在它們的 README，但有三個值互相引用，缺任何一個登入都會失敗。整套照順序做的步驟在 [`docs/sop-go-live.md`](docs/sop-go-live.md)：

- 前端的來源（`https://<帳號>.github.io`，不含路徑）要填進後端的 `ALLOWED_ORIGINS`，也要填進 Google OAuth 用戶端 ID 的「已授權的 JavaScript 來源」。
- 後端的網址要填進前端的 `js/config.js`，以及 `index.html` 的 Content-Security-Policy。
- Google OAuth 用戶端 ID 要同時填進後端的 `GOOGLE_CLIENT_ID` 與前端的 `js/config.js`。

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

最後這個 `git add` + `commit` 不能省略：沒做的話，子模組的檔案雖然是新的，但這個 repo 記錄的「該指向哪個 commit」還是舊的，別人 `clone` 還是會抓到舊版本。

---

## English

The overview repo for *老爺華廈論壇*, wiring the backend and frontend together via git submodules so the whole codebase can be pulled with a single `clone`. This repo itself **is never deployed**; each subsystem deploys on its own. For technical details and each subsystem's setup steps, see its own README.

### Subsystems

| Subsystem | Repo | Deployment/Output |
|---|---|---|
| Backend API (Flask, PostgreSQL) | [`minyou-t-forum-backend`](https://github.com/beethoreven/minyou-t-forum-backend) | Render |
| Frontend (no framework, no build step) | [`minyou-t-forum-web`](https://github.com/minyou-t-forum/minyou-t-forum-web) | GitHub Pages |

### Setup Guide

Each subsystem's deployment steps are in its README, but three values reference each other, and sign-in fails if any one is missing. The full ordered procedure is in [`docs/sop-go-live.md`](docs/sop-go-live.md):

- The frontend's origin (`https://<account>.github.io`, without a path) goes into the backend's `ALLOWED_ORIGINS` and into the Google OAuth client ID's "Authorized JavaScript origins".
- The backend's URL goes into the frontend's `js/config.js` and the Content-Security-Policy in `index.html`.
- The Google OAuth client ID goes into both the backend's `GOOGLE_CLIENT_ID` and the frontend's `js/config.js`.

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

That final `git add` + `commit` cannot be skipped: without it, the submodule's files are up to date, but this repo's record of which commit to point at is still stale, so anyone who `clone`s it gets the old version.
