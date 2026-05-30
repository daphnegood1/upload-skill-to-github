# 上傳Skill到GitHub

這是一個 Codex Skill，用來協助把本機 Codex Skill 發布到 GitHub，包含公開前安全檢查、建立 GitHub repo、commit、push，以及撰寫 Skill Installer 安裝導引。

## 適用情境

- 把本機 Skill 上傳到 GitHub
- 建立 public 或 private Skill repo
- 發布前檢查 API key、密碼、token、私人資料
- 補強 `.gitignore`
- 撰寫讓夥伴可用 Skill Installer 匯入的安裝說明
- 建立 commit 並 push 到 GitHub

## 安裝方式

建議使用 Codex 內建的 **Skill Installer** 安裝。

請在 Codex 開一個新對話，貼上：

```text
請幫我安裝這個 Skill：
https://github.com/daphnegood1/upload-skill-to-github
```

安裝完成後，重新開啟 Codex，然後搜尋：

```text
上傳Skill到GitHub
```

完整安裝說明請看 [INSTALL.md](INSTALL.md)。

## Skill 結構

```text
upload-skill-to-github/
  SKILL.md
  README.md
  INSTALL.md
  agents/
    openai.yaml
```

## 注意事項

這個 Skill 會要求發布前檢查私密資訊，但仍應由使用者確認要上傳的 repo 是否可以公開。
