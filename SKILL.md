---
name: upload-skill-to-github
description: 將本機 Codex Skill 發布到 GitHub。當使用者要把某個 Skill 上傳到自己的 GitHub、建立 public/private repo、檢查 API key、密碼、token、私人資料、撰寫 Skill Installer 安裝導引、建立 commit、push 到 GitHub，或把 Skill repo 調整成可讓夥伴直接用 Skill Installer 匯入時使用。
---

# 上傳Skill到GitHub

## 目標

把一個本機 Codex Skill 整理成可以安全公開或私下分享的 GitHub repo，並讓其他人能用 Skill Installer 直接安裝。

## 啟動條件

當使用者說「把這個 Skill 上傳到 GitHub」、「幫我 commit / push Skill」、「做成 public Skill repo」、「讓夥伴可以用 Skill Installer 安裝」時使用此流程。

## 核心原則

- repo 根目錄必須直接包含 `SKILL.md`，不要把 Skill 再包一層資料夾，這樣 Skill Installer 才容易安裝。
- 沒有明確指定公開或私有時，先確認 visibility；若使用者明確說 public，才建立公開 repo。
- 發布前一定檢查 API key、token、密碼、私人帳號、本機路徑、`.env`、憑證與私人資料。
- 不要把執行後產生的 `data/`、`dist/`、`reports/`、快取或虛擬環境推到 GitHub。
- 不要在回覆中顯示完整 token、cookie、密碼或憑證。
- 若目標 GitHub repo 已存在，不要覆蓋；先檢查遠端並向使用者確認要連到既有 repo 還是改名。

## 工作流程

1. 定位 Skill 資料夾
   - 確認使用者要發布的是哪一個 Skill。
   - Skill 資料夾第一層應該有 `SKILL.md`。
   - 若資料夾名稱太長或不適合 GitHub，建議使用短的英文 kebab-case，例如 `gmb-order-provider`。

2. 檢查 Skill metadata
   - `SKILL.md` frontmatter 必須有 `name` 和 `description`。
   - `name` 建議使用英文 kebab-case，例如 `upload-skill-to-github`。
   - `#` 主標題可用中文顯示名稱。
   - 若需要 UI 顯示中文名稱，建立或更新 `agents/openai.yaml`。

3. 做公開前安全檢查
   - 掃描關鍵字：`api_key`、`secret`、`token`、`password`、`authorization`、`bearer`、`cookie`、`client_secret`、`private_key`、`ghp_`、`gho_`、`sk-`、`AIza`、`AKIA`、`帳號`、`密碼`、`金鑰`、`私鑰`、`憑證`。
   - 掃描私人路徑與個資線索：`C:\Users\`、`Downloads`、`Desktop`、`OneDrive`、`Google Drive`、`我的雲端硬碟`、`obsidian`、email、手機、地址、身分證。
   - 命中結果要人工判斷；`.gitignore` 或 README 裡的安全提醒不算實際外洩。

4. 補強 `.gitignore`
   - 至少排除：

```gitignore
__pycache__/
*.py[cod]
.DS_Store
Thumbs.db
.env
.env.*
*.pem
*.key
*.p12
credentials*
secrets*
data/
dist/
build/
reports/
*.log
.codex_tools/
.venv/
venv/
```

5. 撰寫安裝導引
   - README 或 INSTALL 應以 Skill Installer 為主，不要把下載 ZIP 當第一推薦。
   - 建議放這段：

```text
請幫我安裝這個 Skill：
https://github.com/<owner>/<repo>
```

   - 說明安裝後要重新開啟 Codex，並搜尋 Skill 顯示名稱。

6. 建立 Git repo
   - 若資料夾還不是 Git repo，使用 `git init -b main`。
   - 使用 `git status --short --branch` 確認要提交的檔案。
   - 只 stage 屬於 Skill 的檔案，不要加入無關檔案或產出資料。
   - commit message 使用清楚描述，例如 `Add <Skill Name> skill`。

7. 建立或連接 GitHub repo
   - 使用 `gh auth status` 確認 GitHub CLI 已登入。
   - 用 `gh repo view <owner>/<repo>` 檢查 repo 是否已存在。
   - 新 repo 可用：

```powershell
gh repo create <repo> --public --source . --remote origin --push --description "<description>"
```

   - 若是 private，改用 `--private`。
   - 若 repo 已存在，改用 `git remote add origin <url>` 或 `git remote set-url origin <url>`，再 push。

8. 驗證發布結果
   - 用 `git status --short --branch` 確認本機乾淨。
   - 用 `git remote -v` 確認遠端網址。
   - 用 `gh repo view <owner>/<repo> --json url,visibility,defaultBranchRef` 確認 repo URL、公開狀態與預設分支。

## 完成回覆格式

完成後回覆使用者：

- GitHub repo URL
- visibility：PUBLIC 或 PRIVATE
- commit hash 與 commit message
- 安裝方式，優先給 Skill Installer 指令：

```text
請幫我安裝這個 Skill：
https://github.com/<owner>/<repo>
```

- 若有執行 commit / push，依 Codex app 規則附上 git directive。
