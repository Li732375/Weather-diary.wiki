# .yml 時區設定

```
git add .
git commit -m "每日氣象更新：$(date '+%Y-%m-%d')" || echo "No changes to commit
```
根據 GitHub Actions runner 預設的時區（UTC） 來執行，因此取得的時間不是台灣時間（UTC+8）。

解法：

使用 TZ 環境變數來指定時區，更新為
```
git add .
git commit -m "每日氣象更新：$(TZ=Asia/Taipei date '+%Y-%m-%d')" || echo "No changes to commit"
```

# YAML 中的 `run: |` 是什麼意思？

在 GitHub Actions 或其他使用 YAML 的情境中，`run: |` 是一個很常見的語法，這段語法的用途是在指定一個 **多行字串**（multi-line string）。

---

### 範例

```yaml
run: |
  echo Hello
  echo World
```

這段指令會被視為以下這段 Shell 指令：

```bash
echo Hello
echo World
```

也就是會依序執行每一行指令。

---

### 為什麼使用 `|`？

* ✅ **清楚表達多行指令**：比起寫在同一行、用 `&&` 或 `\` 續行，這種寫法更直覺也更清楚。
* ✅ **保持縮排與格式**：方便在 YAML 結構中保持一致的縮排格式，減少錯誤。

---

### 單行 vs 多行比較

**單行寫法：**

```yaml
run: echo Hello && echo World
```

**多行寫法（推薦）：**

```yaml
run: |
  echo Hello
  echo World
```

---

### YAML 中的 `>` 是什麼？（延伸）

如果你看到 `>` 而不是 `|`，那代表會將換行符號變成空格，例：

```yaml
run: >
  echo Hello
  echo World
```

上面其實等於：

```yaml
run: echo Hello echo World
```

通常我們在寫指令區塊時會使用 `|`，保留每一行作為獨立命令。

---

### 總結

| 符號  | 作用            |                 |
| --- | ------------- | --------------- |
| \`  | \`            | 保留換行，多行文字（每行分開） |
| `>` | 把換行轉空格（整合成一行） |                 |

使用 `run: |` 可以讓 GitHub Actions 的命令更清楚、易於維護，是撰寫多行 shell 指令的最佳實踐。


# 專案中的空資料夾


# 權限問題
```
remote: Permission to Li732375/weather-diary.git denied to github-actions[bot].
fatal: unable to access 'https://github.com/Li732375/weather-diary/': The requested URL returned error: 403
```
這個錯誤表示 GitHub Actions 嘗試推送（git push）時遭到拒絕（403 Forbidden），原因是 github-actions[bot] 沒有權限對你的儲存庫進行推送。

解法：

確認啟用 workflow 的 GITHUB_TOKEN 寫入權限，請依以下步驟操作：

1. 到你的 GitHub 專案頁面。

1. 點右上角 ⚙️ Settings → 左側選單點 Actions → General

1. 拉到 "Workflow permissions"

1. 確保有勾選 "Read and write permissions"

1. 若有異動，記得點下方 Save

>  repo 為 Private 或 Public 都可

其他參考網址：https://hackmd.io/@xq/github-pages-deploy-action-permission-denied
