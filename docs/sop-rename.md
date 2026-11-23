# 老爺華廈論壇改名成 minyou-t-forum 的 SOP

寫於 2026-11-19。把英文名稱從 `minyou_t_forum`（底線）改成 `minyou-t-forum`（連字號）。照順序做。標「你」的是要你本人用自己的帳號操作的步驟，標「Claude」的是回來跟 Claude 說一聲、由 Claude 做的步驟。

做完之後的樣子：

| 東西 | 改名前 | 改名後 |
|---|---|---|
| meta repo（私有） | <https://github.com/beethoreven/minyou_t_forum> | <https://github.com/beethoreven/minyou-t-forum> |
| backend repo | <https://github.com/beethoreven/minyou_t_forum-backend> | <https://github.com/beethoreven/minyou-t-forum-backend> |
| web repo | <https://github.com/beethoreven/minyou_t_forum-web> | <https://github.com/beethoreven/minyou-t-forum-web> |
| 網站 | `https://beethoreven.github.io/minyou_t_forum-web/` | <https://beethoreven.github.io/minyou-t-forum-web/> |
| 本機資料夾 | `/Users/darkather/Codebase/minyou_t_forum` | `/Users/darkather/Codebase/minyou-t-forum` |

上表是改名當時的樣子。2026-11-23 web 的 repo 又轉移到 GitHub 組織 `minyou-t-forum`：repo 在 <https://github.com/minyou-t-forum/minyou-t-forum-web>，網站在 <https://minyou-t-forum.github.io/minyou-t-forum-web/>。

**不會變的**：backend 的網址（`https://minyou-t-forum-backend.onrender.com`，本來就是連字號）、Google 登入、服務帳號、小程式的網址與密語、Neon、Render 的環境變數、中文名稱「老爺華廈論壇」。

**進度（2026-11-19）**：第 1、2 步做完了，第 3 步不用做（Render 自動跟上了）。還剩第 4、5 步，以及選用的第 6 步，都是你的。本機資料庫的名稱 `minyou_t_forum_dev`、`minyou_t_forum_test` 不改：PostgreSQL 的名稱裡不能直接用連字號。

---

## 1.（你）在 GitHub 把三個 repo 改名，約三分鐘

**已完成（2026-11-19）**。

三個都一樣：打開網址，在最上面的「Repository name」欄位改成新的名稱，按旁邊的「Rename」。

| 打開這個網址 | 改成 |
|---|---|
| <https://github.com/beethoreven/minyou_t_forum-backend/settings> | `minyou-t-forum-backend` |
| <https://github.com/beethoreven/minyou_t_forum-web/settings> | `minyou-t-forum-web` |
| <https://github.com/beethoreven/minyou_t_forum/settings> | `minyou-t-forum` |

- 名稱要一字不差，全部小寫、用連字號。
- web 那一個改完，**舊的網站網址會馬上打不開**（GitHub Pages 改名後不會轉址），新網址要等第 2 步推上去才會出現。所以三個改完就回來跟 Claude 說，不要隔太久。
- 之後不要再用舊的名稱建新的 repo：GitHub 會把舊名稱轉到新名稱，用舊名稱建了新 repo，轉址就失效了。

## 2.（Claude）推上去、確認線上換版

**已完成（2026-11-19）**：推上去之後 Render 自動部署了新版（`/health` 回 `c363ab2`），新網址打得開、舊網址回 404；meta repo 的子模組改了名；本機資料夾改成 `/Users/darkather/Codebase/minyou-t-forum`，虛擬環境重建過，268 個測試全過。

回來跟 Claude 說：「GitHub 改好了」。Claude 會照順序做：

1. 把本機的遠端設定換成新的名稱。
2. 推兩個子專案，確認 Render 自動部署了新版（看 `/health` 回的版本）、新的網站網址打得開、舊的打不開。
3. 把 meta repo 裡的子模組改名，推上去。
4. 最後把本機資料夾改名成 `minyou-t-forum`，重建 backend 的虛擬環境（它的檔案裡寫死了舊的路徑），再跑一次測試。

第 4 步做完，這個 Claude session 就不能再用了：它開在舊的資料夾，資料夾改名之後就找不到了。要接著做的事改到新的 session（第 5 步）。

## 3.（你，只有 Claude 說要做的時候）讓 Render 重新接上 GitHub

**這次不用做**：Render 跟著 GitHub 改名，推上去就自動部署了。下面留著，以後萬一斷了再用。

Render 通常會跟著 GitHub 改名。如果 Claude 在第 2 步發現推了之後 Render 沒有自動部署，會請你做這一步：

1. 打開 <https://dashboard.render.com/>，點進 `minyou-t-forum-backend`，再點左邊的「Settings」。
2. 找到「Build & Deploy」裡的「Repository」，按「Edit」，選 `beethoreven/minyou-t-forum-backend`，儲存。Branch 維持 `main`。
3. Render 會自動部署一次，等它顯示 Live（一兩分鐘），回來跟 Claude 說。

## 4.（你）用新網址登入一次

1. 打開 <https://minyou-t-forum.github.io/minyou-t-forum-web/>，把瀏覽器的書籤換成這個網址（改名當時是 `https://beethoreven.github.io/minyou-t-forum-web/`，2026-11-23 網站又搬到這裡，打開舊的會轉過來）。
2. 要重新登入一次：舊網址存的登入資料帶不過來（存的名稱改了，網站也換了網址）。之前用來註冊的測試帳號也一樣。
3. 舊網址 `https://beethoreven.github.io/minyou_t_forum-web/` 會顯示 404，這是正常的。

## 5.（你）在新的資料夾開一個新的 Claude session

1. 在 Claude 桌面 app 的 Code 分頁開一個新的 session，資料夾選 `/Users/darkather/Codebase/minyou-t-forum`。
2. 如果問要不要信任這個資料夾，選信任。
3. 舊的 session（「老爺華廈論壇 Meta Repo」）可以封存。專案的筆記（`CLAUDE.md`）跟著資料夾走，新的 session 會讀到。

## 6.（選用，你）把各平台上顯示用的名字也改掉

不改也不影響任何功能，只是讓名字一致。

| 哪裡 | 打開這個網址 | 怎麼改 | 改成 |
|---|---|---|---|
| Google 登入的用戶端名稱 | <https://console.cloud.google.com/auth/clients> | 點 `minyou_t_forum-web`，改「名稱」，按「儲存」 | `minyou-t-forum-web` |
| Neon 的專案名稱 | <https://console.neon.tech/> | 點進專案 →「Settings」，改「Project name」，儲存 | `minyou-t-forum` |
| 小程式的專案名稱 | <https://script.google.com/home> | 打開 `minyou_t_forum-documents`，點最上面的名稱，改完按「重新命名」 | `minyou-t-forum-documents` |

- 用戶端改名只改顯示的名字，用戶端 ID 不會變，web 與 backend 都不用改。
- Neon 改名不影響連線字串。
- 小程式改名不影響它的網址，Render 不用改。
