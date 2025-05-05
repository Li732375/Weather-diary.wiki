利用 GitHub Actions 自動執行有趣的小程式（像是天氣日記、隨機抽獎記錄、甚至自動改變背景顏色的程式碼），並每天自動提交更新到你的 repo。這樣不僅能讓貢獻紀錄維持活躍，還能實現全自動化，超讚 ✨

***
🔧 如何在 GitHub 上自動執行程式？
步驟總覽：
1. 在專案根目錄建立 .github/workflows/ 資料夾

1. 建立一個 .yml 工作流程文件（例如 daily.yml）

1. 設定你要跑的腳本和自動提交指令
***
GitHub Actions 是有免費額度的，但對於大多數個人使用者來說，做像「天氣日記」、「隨機抽獎」、「背景更新」這類輕量工作流程是絕對足夠用的👌

針對 免費帳號（public & private repos），執行在 Linux 上，有 2,000 分鐘額度，儲存空間 500 MB。

只要有「執行」起來（無論成功還失敗），都會算進分鐘數額度裡。

⚠️ 額度用完會怎樣？
* 免費帳號：跑不動自動流程了，要等下個月恢復配額。

* 不會扣錢、不會自動升級收費帳號，請放心使用。

* 你可以隨時在你的帳號後台查看使用狀況：👉 https://github.com/settings/billing

> ⚡ GitHub Actions 最小計算單位是「分鐘」，所以這樣即使不到一分鐘，也會記作 1 分鐘。

## 設置 GitHub Secrets
1. 進入你的 Weather-diary 專案

1. 點右上角「⚙️ Settings」→ 左邊「Secrets and variables」→ Actions

1. Repository secrets → 點「New repository secret」

1. Name：WEATHER_API_KEY

1. Value：貼上你的 API 金鑰
***
建立 GitHub Actions 自動流程

1. 在 repo 中新增 .github/workflows/daily.yml 檔案

1. 撰入逐步執行內容
***

將 weather_diary.py 的內容改存為 weather_diary.py.template 並推上 GitHub。

## .yml 時區設定

## 專案中的空資料夾

## 模板檔



## 權限問題

參考網址：