---
name: dune-init
description: 僅在使用者明確點名 `dune-init` 時執行。初始化時使用官方解析器按解析器回報的範圍刪除註解，並移除單獨成句的說明字串，留下寫明改法的檢查。同一檢查接到各家 Agent 的結束鉤子，提交鉤子再攔一次。空專案或新建後端為 Python、JavaScript、Golang、Rust 或 Kotlin 接入一種原生 Linter；既有專案預設只列出存量命中，使用者要求時才按模組分批清理。
disable-model-invocation: true
---

# dune-init

僅在使用者明確點名 `dune-init` 時執行。做完就停，不順手改業務。

日常開發中，不要為了通過檢查而放寬或修改已有 Lint 規則。只有使用者再次點名 dune-init 追加規則時，才改規則檔。

兩種模式：

- 初始化：不新增註解或單獨成句的說明字串，依下述保留 docstring 與 directive prologue。存量命中預設只列清單，使用者要求時才清理。空專案或新建後端在語言有對應規則時，也準備高危 API 與目錄邊界檢查。
- 加規則：使用者用一句話指出反覆寫錯的坑，把它寫進現有 Linter。

完成只看三件事：動過的檔案能被原解析器再解析一次，專案原有建置仍通過，註解檢查已接到可執行指令並接上鉤子。任一項失敗就撤回這一步。

## 動手前

工作區不乾淨就先 commit 或 stash，再開新分支。不要把未提交的變更帶進新分支。先跑專案已在用的建置並確認通過。若建置本來就失敗，就停下來並告知使用者。

保留既有 Lint 與目錄，只追加。不升級大版本，不新增第二份設定，不搬目錄，不改依賴目錄、生成物與壓縮產物。若原建置指令耗時極長（例如完整行動端打包），分批階段可先做語法與型別複解析，最後再統一跑一次建置。批次開始前先向使用者說明這項替代。

## 初始化

本次必須清掉所有新增註解。

存量命中預設只列清單，不擅自改既有檔案。使用者要求清零存量技術債或清理舊程式時，按模組分批修改，每批驗證建置，失敗就撤回該批。

空專案，或使用者指定在既有專案旁新建的後端目錄：為該語言接入一種原生 Linter（Python 用 Ruff，JS/TS 用 ESLint，Go 用 golangci-lint，Rust 用 cargo clippy，Kotlin 在已安裝時用 detekt），並在語言有對應規則時於新目錄開啟高危 API 與目錄邊界檢查。Kotlin 不要為這個技能新裝 detekt；略過 Linter 檢查並說明缺口。檢查指令串行執行這個 Linter 與註解檢查。既有程式且未裝 Linter 的老專案：不要為了高危 API 或目錄邊界新裝 Linter。新建目錄未點名舊目錄時，舊目錄的註解與原有 Lint 保持不動。

### 刪註解

用該語言官方的詞法或語法 API 找出註解範圍，從原檔案刪除這些範圍。其餘文字保持不動。禁止用正則、整行替換或整檔重排來刪註解。使用解析器自己的位移單位：Go、Rust 與 Python `ast` 使用 UTF-8 byte 位移；TypeScript、Babel 與 Kotlin PSI 使用 UTF-16 code unit。依該單位切片原始碼。Python `tokenize` 的欄位是字元位置，需要轉換。

以下範圍要保留，刪除會改變編譯結果：

- 首行 shebang
- Python 第 1 或第 2 行的編碼宣告
- Go 的 `//go:`、`//+build`、`//export`、`//line`，以及緊鄰 `import "C"` 前的完整 cgo 前言
- TypeScript 的 `/// <reference`
- Rust 的 `///`、`//!` 與 `#[doc]`
- Kotlin 的 KDoc `/** ... */`
- 工具指令：`# type: ignore`、`# noqa`、`// eslint-disable-*`、`// @ts-ignore`、`//nolint`、`// prettier-ignore`

每個檔案改完，用同一解析器再解析。Python 用 `compile`，JS/TS 再解析，Go 用 `ParseFile`，Rust 用 `cargo check`，Kotlin 用 `kotlinc` 或 Gradle 編譯工作。失敗就還原該檔。按目錄分批，每批之後編譯這批碰到的套件。全部完成後跑一次原建置。建置失敗就撤回最後一批，不手工改邏輯。

然後在 `scripts/dune_check_comments.py` 留一個短檢查（必要時建立 `scripts/`）。分類方式與刪除時相同。新增的可刪註解或單獨成句說明字串都要失敗，保留的 docstring 與 directive prologue 除外。命中時將 `<path>:<line>: <固定錯誤訊息>` 印到標準輸出並以 1 結束；否則以 0 結束。錯誤訊息固定為：「不要用註解解釋臨時補丁或提醒下一個 Agent，請透過命名、型別或測試表達意圖，並直接修正根因。」把檢查接到既有檢查指令；空專案則接到上面的串行指令。若檢查放在會被 `go build ./...` 編進去的目錄，第一行保留 `//go:build ignore`，並用 `go run -tags ignore` 執行。只留一條需要人記得執行的指令不夠，按「寫完必須檢查」接上鉤子。

用倉庫中確實含有 `https://` 或 `#` 色碼的檔案確認這些字元還在。若沒有這種檔案，加一個最小 fixture，或說明檢查已略過。

- Go：用 `go/parser` 取得註解範圍，依位置範圍略過上述編譯指令與 `import "C"` 前的完整 cgo 前言，從後往前刪除剩餘範圍，再呼叫 `ParseFile`。
- Python：用 `tokenize` 只刪 `#` 註解，它不會把三引號字串當註解。用 `ast` 找出單獨成句的字串，包括模組、類別、函式的 docstring，以及函式體內被丟掉的 `"""說明"""`。先列出 docstring；只有使用者要求才清除，並保留框架或測試使用的 docstring。刪除字串時，從 `lineno`、`col_offset`、`end_lineno`、`end_col_offset` 取得範圍，再從原始碼移除該範圍。不要用 `unparse` 重新生成檔案。指派給變數、傳入參數或作為回傳值的字串保留。最後用 `compile` 覆核。
- JS/TS：用專案已安裝的 TypeScript 或 Babel 取得註解範圍。空專案或新建後端先裝該語言的原生 Linter，再刪註解。專案沒有解析器就略過該語言並說明。從後往前刪除原文，再解析。不要用 `removeComments: true`。JSX/TSX 的 `{/* ... */}` 要連同外層空 `{}` 一起移除。單獨成句且結果被丟掉的字串同樣刪除，但 `'use strict'`、`'use client'`、`'use server'` 等 directive prologue 例外。空專案同時開啟未使用變數規則，避免說明被存進沒用到的名字。
- Rust：在 nightly 用 `rustc_lexer` 取得 LineComment 與 BlockComment 範圍。保留 `///`、`//!` 與 `#[doc]`。從後往前刪除，再跑 `cargo check`。stable 上略過 Rust 並說明沒有官方 lexer API。只有使用者明確同意才用 `ra_ap_syntax`。
- Kotlin：用官方 Kotlin 編譯器 PSI（`kotlin-compiler-embeddable`）取得 `PsiComment` 範圍。保留 KDoc `/** ... */`。從後往前刪除，再跑 `kotlinc` 或 Gradle 編譯工作。
- 其他語言：只用標準庫詞法器按範圍刪除。沒有詞法器就略過該語言並說明。
- 若語言沒有對應的 Linter，略過高危 API 與目錄邊界檢查並說明缺口。

### 高危 API

預設只準備這三類，例外目錄之外才算違規。依語言對照到 Linter：

| 語言 | eval / exec | 丟掉錯誤 | sleep |
|---|---|---|---|
| Python | Ruff `S307`、`S102` | Ruff `BLE001`、`S110` | 無同步規則；ASYNC 規則只覆蓋非同步呼叫 |
| JavaScript | ESLint `no-eval`、`no-new-func` | ESLint `no-empty` | 無內建規則 |
| Golang | 不適用 | golangci-lint `errcheck` | golangci-lint `forbidigo` 擋 `time.Sleep` |
| Rust | 不適用 | Clippy `let_underscore_must_use` | Clippy `disallowed_methods` 擋 `std::thread::sleep` 與 `tokio::time::sleep` |
| Kotlin | 不適用 | detekt `EmptyCatchBlock` | detekt `SleepInsteadOfDelay` |

重試與 backoff 留在例外目錄。

用倉庫中已負責底層封裝的目錄作為例外目錄。空專案或新建後端沒有這種目錄時，建立一個名稱易讀的目錄作為唯一例外。

Kotlin 只在已安裝 detekt 時使用。ktlint 不提供這些規則。若某類沒有現成規則，略過該類並說明缺口。錯誤訊息要寫明應改成哪種寫法。既有程式先列出例外目錄之外的命中。未要求清零時不改這些呼叫，也不讓檢查失敗。要求清零時按模組分批修改，改完再讓檢查失敗。不要把業務程式搬進新建目錄換通過。

### 目錄邊界

一對目錄只有在兩邊本來互不引用時才加規則。規則只有一條：任一方 import 另一方都失敗。繼續用現有目錄名。Python、JavaScript 或 Golang 的空專案或新建後端，只建立兩個名稱能說明職責的目錄，並用剛裝好的 Linter 開啟這條規則。Rust 用 crate 邊界。Kotlin 用 Gradle module 邊界。Linter 沒有目錄對規則時不要憑空發明。

先數兩邊的 import。有一邊已經在引用，就不要加規則，也不要搬程式。需要互相呼叫的兩層不是這一對。既有程式沒有 import 檢查時，不要手寫掃描器。可用時使用 ESLint `no-restricted-imports` 或 golangci-lint `depguard`。Ruff、Clippy 與 detekt 沒有目錄對規則；略過並說明缺口，或改用 crate／Gradle module 邊界。

## 寫完必須檢查

編輯器紅線不會替 Agent 跑這條註解檢查。初始化時用本機既有 `python` 執行 `scripts/dune_check_comments.py`，只看 `git diff HEAD` 的新增行與未追蹤的原始檔。不要寫 bash 腳本。命中時附上固定錯誤訊息與位置，把這一輪拉回去改。既有設定只追加這條鉤子，不覆蓋別的 key。檢查還沒在目前改動上跑通時，不要先裝會擋住所有後續修改的鉤子。

接鉤子前，先向各家目前官方文件核對 schema 與追問次數上限。在 commit 訊息記錄工具版本與核對日期。各家結束時的回傳格式不能混用，用錯等於放行：

- Cursor：`.cursor/hooks.json` 的 `stop` 與 `subagentStop`。退出碼 0，標準輸出 `{"followup_message":"..."}`。非零退出預設放行。自動追問預設最多 5 次。
- Claude Code：`.claude/settings.json` 的 `Stop` 與 `SubagentStop`。退出碼 0，標準輸出 `{"decision":"block","reason":"..."}`。不要輸出 `continue: false`，那會直接結束。連續攔下預設最多 8 次。
- Codex：`.codex/hooks.json` 的 `Stop` 與 `SubagentStop`。退出碼 0，標準輸出同一句 `{"decision":"block","reason":"..."}`。不要輸出 `continue: false`。專案鉤子要等使用者在 `/hooks` 信任後才會跑。
- Copilot：`.github/hooks/dune-comments.json`，`version` 為 1，事件 `agentStop` 與 `subagentStop`。退出碼 0，標準輸出只放一個 `{"decision":"block","reason":"..."}`。退出碼 2 在這裡不會逼它繼續。連續攔下預設最多 8 次。雲端任務還要寫 `bash` 欄位，內容與 `command` 相同。
- Gemini CLI：`.gemini/settings.json` 的 `hooks.AfterAgent`。退出碼 0，標準輸出只放 `{"decision":"deny","reason":"..."}`。不要輸出 `continue: false`，那會停下且不重試。其他非零退出只當警告。

### Windsurf 寫入前鉤子

Windsurf 用 `.windsurf/hooks.json` 的 `pre_write_code`，不是結束鉤子。後置事件攔不住已經寫完的檔案。新增內容含註解時以退出碼 2 結束，原因寫到標準錯誤。退出碼 0 放行，其他退出碼也放行。

提交鉤子為每一次 `git commit` 兜底，包括沒有結束鉤子的工具。既有鉤子就追加，不要換掉原本的 hooks 路徑。命中時以非零退出碼拒絕提交，不跑完整建置。各家自動追問都有次數上限，所以這道鉤子必須有。

## 把一句話寫進 Lint

1. 在已在用的 Linter 追加一條規則。空專案沒有 Linter 時，先按初始化接入該原生 Linter，再追加規則。錯誤訊息要寫清錯在哪裡、應改成什麼。
2. 放一個最小違規樣本，確認輸出就是這句訊息，再刪掉樣本。
3. 跑原建置。
4. 先列出倉庫中已有的同類寫法。使用者要求清零存量技術債或清理舊程式時，按模組分批修改，每批驗證建置。未要求時不改那些檔案，也不放寬已有規則。
