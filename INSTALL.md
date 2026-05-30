# 安裝導引

建議使用 Codex 內建的 **Skill Installer** 從 GitHub 安裝。這樣不用自己下載 ZIP、解壓縮或搬資料夾。

## 最簡單的安裝方式

請在 Codex 開一個新對話，直接貼上這段文字：

```text
請幫我安裝這個 Skill：
https://github.com/daphnegood1/upload-skill-to-github
```

Codex 會使用 Skill Installer，把這個 GitHub repo 安裝到你的 Codex skills 目錄。

## 安裝完成後

1. 重新開啟 Codex。
2. 到 Skill 清單搜尋：

```text
上傳Skill到GitHub
```

3. 如果看得到 `上傳Skill到GitHub`，代表安裝成功。

## 如何使用

安裝後，可以直接對 Codex 說：

```text
請用 上傳Skill到GitHub 幫我把這個 Skill 發布到 GitHub
```

或：

```text
請用 上傳Skill到GitHub 幫我檢查 Skill 裡面有沒有 API key，然後建立 public repo 並 push
```

## 如果 Skill Installer 無法安裝

請確認：

- Codex 的 Skill 清單中有 `Skill Installer`
- 網路可以連到 GitHub
- GitHub repo 網址正確：

```text
https://github.com/daphnegood1/upload-skill-to-github
```

如果仍無法安裝，再改用手動下載或 Git clone。
