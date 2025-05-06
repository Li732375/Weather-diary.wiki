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

# 🚀 新手入門 GitHub Actions：每日氣象自動更新 `.yml` 教學

GitHub Actions 是 GitHub 提供的 CI/CD 工具，可以讓你**自動執行任務**，像是每天定時更新氣象圖表。本教學將帶你快速了解 `.yml` 工作流程設定的關鍵結構與功能。

---

## 🧱 `.github/workflows/*.yml` 是什麼？

這是一個 GitHub Actions 的**工作流程檔案**，用來定義你要自動執行什麼指令、什麼時候執行。

---

# 🚀 GitHub Actions `.yml` 入門教學：以每日氣象更新為例

GitHub Actions 是 GitHub 提供的自動化工具，透過撰寫 `.yml` 檔案，你可以讓程式定時執行、自動部署，甚至每日自動更新資料。本篇將用一個「每日氣象更新」的範例 `.yml`，幫助新手快速理解 GitHub Actions 的語法結構與功能。

---

## 🔩 基本架構：從上到下看應 `.yml`

### 1. `name`：工作流程的名稱

```yaml
name: Daily Weather Update
```

這是你在 GitHub Actions 介面上看到的工作流程名稱，純粹是為了辨識用途。

---

### 2. `on`：觸發條件（什麼時候執行）

```yaml
on:
  schedule:
    - cron: '0 23 * * *'  # 臺灣時間每天早上 07:00（UTC 23:00）
  workflow_dispatch:
```

這裡有兩種觸發方式：

* `schedule`: 定時執行，格式為 [Cron](https://crontab.guru/)
* `workflow_dispatch`: 允許你手動觸發

---

### 3. `jobs`：定義任務（可以有多個）

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
```

這裡的 `build` 是一個任務名稱，整個任務會在 `ubuntu-latest` 虛擬機器上執行（可改用 Windows 或 macOS）。

---

## 🔧 `steps`: 一步一步定義要做什麼

### ✅ 第一步：檢出 repo 原始碼

```yaml
- name: Checkout repository
  uses: actions/checkout@v3
```

這讓虛擬機器取得你專案的完整內容。

---

### 🐍 第二步：設定 Python 環境

```yaml
- name: Set up Python
  uses: actions/setup-python@v4
  with:
    python-version: '3.10'
```

選擇你要用的 Python 版本。

---

### 📚 第三步：安裝相依套件

```yaml
- name: Install dependencies
  run: |
    python -m pip install --upgrade pip
    pip install matplotlib requests
```

---

### 🌐 第四步：安裝中文字型以支援 matplotlib

```yaml
- name: Install Noto Sans TC font manually
  run: |
    sudo apt-get update
    sudo apt-get install -y fontconfig wget
    wget https://github.com/googlefonts/noto-cjk/raw/main/.../NotoSansCJKtc-Regular.otf
    sudo mv NotoSansCJKtc-Regular.otf /usr/share/fonts/
    sudo fc-cache -fv
```

這步驟解決 `matplotlib` 中文亂碼問題。

---

### 🔍 可選：檢查字型有沒有安裝成功

```yaml
- name: Check installed fonts
  run: find /usr/share/fonts -iname "*noto*"
```

---

### 🧪 第五步：用範本產生主程式

```yaml
- name: Generate weather_diary.py from template
  run: sed "s/YOUR_API_KEY/${{ secrets.WEATHER_API_KEY }}/" weather_diary.py.template > weather_diary.py
```

這是安全的方式，用 GitHub 的 Secrets 加入秘密 API 金鑰。

---

### ☁️ 第六步：執行主程式

```yaml
- name: Run weather script
  run: python weather_diary.py
```

---

### 🔁 第七步：自動提交變更

```yaml
- name: Commit and push changes
  env:
    TOKEN: ${{ secrets.GITHUB_TOKEN }}
  run: |
    git config --global user.name 'github-actions[bot]'
    git config --global user.email 'github-actions[bot]@users.noreply.github.com'
    git add .
    git commit -m "每日氣象更新：$(TZ=Asia/Taipei date '+%Y-%m-%d (%a)')" || echo "No changes to commit"
    git push https://x-access-token:${TOKEN}@github.com/${{ github.repository }}.git HEAD:main
```

這段會將產生的圖表檔案自動推回 GitHub。

---

## 重點整理給你背

| 區塊      | 功能簡述                   |
| ------- | ---------------------- |
| `name`  | 工作流程的名字                |
| `on`    | 觸發條件（定時、手動）            |
| `jobs`  | 定義工作任務                 |
| `steps` | 一步一步執行指令或呼叫 Action     |
| `uses:` | 呼叫官方現成的 Action 套件      |
| `run:`  | 寫自己想跑的指令（Shell、Python） |

---

## 🧪 想進階？可研究的主題

* 使用 `matrix` 平行跑不同版本
* 上傳圖表到 artifact 或外部空間（如 S3）
* 將 log 轉成報告格式（HTML/PDF）
* 設定條件分支、快取 `.venv` 加速 CI

---

***

將 weather_diary.py 的內容改存為 weather_diary.py.template 並推上 GitHub。






































































































































































當然可以！以下是一篇為 GitHub Actions 新手設計的教學文章，透過你提供的 `daily weather update` 工作流程 YAML 檔，快速帶你掌握 `.yml` 的結構與重點概念。

---

# 🚀 GitHub Actions `.yml` 入門教學：以每日氣象更新為例

GitHub Actions 是 GitHub 提供的自動化工具，透過撰寫 `.yml` 檔案，你可以讓程式定時執行、自動部署，甚至每日自動更新資料。本篇將用一個「每日氣象更新」的範例 `.yml`，幫助新手快速理解 GitHub Actions 的語法結構與功能。

---

## 🧩 基本架構：從上到下看懂 `.yml`

### 1. `name`：工作流程的名稱

```yaml
name: Daily Weather Update
```

這是你在 GitHub Actions 介面上看到的工作流程名稱，純粹是為了辨識用途。

---

### 2. `on`：觸發條件（什麼時候執行）

```yaml
on:
  schedule:
    - cron: '0 23 * * *'  # 台灣時間每天早上 07:00（UTC 23:00）
  workflow_dispatch:
```

這裡有兩種觸發方式：

* `schedule`: 定時執行，格式為 [[Cron](https://crontab.guru/)](https://crontab.guru/)
* `workflow_dispatch`: 允許你手動觸發

---

### 3. `jobs`：定義任務（可以有多個）

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
```

這裡的 `build` 是一個任務名稱，整個任務會在 `ubuntu-latest` 虛擬機器上執行（可改用 Windows 或 macOS）。

---

## 🔧 `steps`: 一步一步定義要做什麼

### ✅ 第一步：檢出 repo 原始碼

```yaml
- name: Checkout repository
  uses: actions/checkout@v3
```

這讓虛擬機器取得你專案的完整內容。

---

### 🐍 第二步：設定 Python 環境

```yaml
- name: Set up Python
  uses: actions/setup-python@v4
  with:
    python-version: '3.10'
```

選擇你要用的 Python 版本。

---

### 📦 第三步：安裝相依套件

```yaml
- name: Install dependencies
  run: |
    python -m pip install --upgrade pip
    pip install matplotlib requests
```

---

### 🌐 第四步：安裝中文字型以支援 matplotlib

```yaml
- name: Install Noto Sans TC font manually
  run: |
    sudo apt-get update
    sudo apt-get install -y fontconfig wget
    wget https://github.com/googlefonts/noto-cjk/raw/main/.../NotoSansCJKtc-Regular.otf
    sudo mv NotoSansCJKtc-Regular.otf /usr/share/fonts/
    sudo fc-cache -fv
```

這步驟解決 `matplotlib` 中文亂碼問題。

---

### 🔍 可選：檢查字型有沒有安裝成功

```yaml
- name: Check installed fonts
  run: find /usr/share/fonts -iname "*noto*"
```

---

### 🧪 第五步：用模板產出主程式

```yaml
- name: Generate weather_diary.py from template
  run: sed "s/YOUR_API_KEY/${{ secrets.WEATHER_API_KEY }}/" weather_diary.py.template > weather_diary.py
```

這是安全的方式，用 GitHub 的 Secrets 加入私密 API 金鑰。

---

### ☁️ 第六步：執行主程式

```yaml
- name: Run weather script
  run: python weather_diary.py
```

---

### 🔁 第七步：自動提交變更

```yaml
- name: Commit and push changes
  env:
    TOKEN: ${{ secrets.GITHUB_TOKEN }}
  run: |
    git config --global user.name 'github-actions[bot]'
    git config --global user.email 'github-actions[bot]@users.noreply.github.com'
    git add .
    git commit -m "每日氣象更新：$(TZ=Asia/Taipei date '+%Y-%m-%d (%a)')" || echo "No changes to commit"
    git push https://x-access-token:${TOKEN}@github.com/${{ github.repository }}.git HEAD:main
```

這段會將產生的圖表檔案自動推回 GitHub。

---

## 🧠 重點整理給你背

| 區塊      | 功能簡述                   |
| ------- | ---------------------- |
| `name`  | 工作流程的名字                |
| `on`    | 觸發條件（定時、手動）            |
| `jobs`  | 定義工作任務                 |
| `steps` | 一步一步執行指令或呼叫 Action     |
| `uses:` | 呼叫官方現成的 Action 套件      |
| `run:`  | 寫自己想跑的指令（Shell、Python） |

---

## 🧪 想進階？可研究的主題

* 使用 `matrix` 平行跑不同版本
* 上傳圖表到 artifact 或外部空間（如 S3）
* 將 log 輸出成報告格式（HTML/PDF）
* 設定條件分支、快取 `.venv` 加速 CI

---

需要我幫你轉成一頁式 markdown 說明書嗎？