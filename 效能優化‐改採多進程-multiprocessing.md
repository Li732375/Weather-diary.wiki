# 多執行緒（Multithreading）與多進程（Multiprocessing）

## 💡 多執行緒 vs 多進程：新手教學

### 🧠 背後想解決什麼問題？

當你的程式需要「同時處理很多事情」時，例如：

* 一邊下載檔案、一邊顯示動畫；
* 或一次處理很多 API 回應；
  你可能會想：「能不能讓程式同時跑好幾段邏輯？」

這就是 **多工（Concurrency）** 的應用，而主要方式有兩種：

| 方法                  | 中文名  | 簡單說明                                              |
| ------------------- | ---- | ------------------------------------------------- |
| **Multithreading**  | 多執行緒 | 同一個程式內「開好幾條小路」同時跑，但資源共享。適合處理 I/O 密集的工作（例如：檔案、網路）。 |
| **Multiprocessing** | 多進程  | 直接「開好幾個獨立副本」來平行處理，不共享記憶體。適合處理 CPU 密集的工作（例如：大量計算）。 |

參考來源：https://zx7978123.medium.com/%E9%80%9F%E5%BA%A6%E9%9D%A9%E5%91%BD-python%E5%9F%B7%E8%A1%8C%E9%80%9F%E5%BA%A6%E7%9A%84%E6%A5%B5%E8%87%B4%E6%8F%90%E5%8D%87%E6%8C%87%E5%8D%97-multiprocessing-threading-asyncio-0500e865cb4e

---

### 🧵 多執行緒（Thread）

* 所有執行緒共享一份程式記憶體（資料能共用）
* 在 Python 裡會被 GIL（Global Interpreter Lock）限制，只能一次處理一個 Python bytecode。
* **適合 I/O 密集任務**：像是下載網頁、等資料回傳的情境。

```python
import threading

def download():
    print("開始下載中...")

t = threading.Thread(target=download)
t.start()
```

---

### 🧪 多進程（Process）

* 每個「子進程」都是獨立的程式，記憶體不共用，互不干擾。
* 可以真正利用多核心 CPU 同時運算。
* **適合 CPU 密集任務**：如數學模擬、大量迴圈計算等。

```python
from multiprocessing import Process

def heavy_task():
    print("處理大量計算中...")

p = Process(target=heavy_task)
p.start()
```

---

### ⚔️ 差異總整理

| 項目   | 多執行緒（Thread） | 多進程（Process） |
| ---- | ------------ | ------------ |
| 記憶體  | 共用           | 獨立           |
| 啟動速度 | 快            | 較慢           |
| 運算效能 | 受 GIL 限制     | 真正多核心處理      |
| 適合場景 | 網路、檔案、資料庫    | 大量計算、影像處理    |

---

### ❗ 注意事項

* 多執行緒容易遇到 **資料競爭（Race Condition）**，要小心加鎖（lock）。
* 多進程佔用更多記憶體，但能提升效能。
* 在 Python 中，如果效能卡住，多進程往往更有感。

---

# 🔄 多執行緒（Thread）與多進程（Process）之間的關係

它們都屬於「**並行處理（Concurrency）/ 平行處理（Parallelism）**」的技術，目的是讓程式**同時做多件事**，但：

---

### 🧩 層級關係（誰包含誰？）

* **一個進程（Process）** 就像是一個「正在執行的程式」。
* **一個進程中可以包含多個執行緒（Thread）**。

🔸 換句話說：

> **執行緒是進程的一部分，進程可以有很多條執行緒。**

這就是為什麼我們說「**多執行緒是在一個進程內開很多小路**」，而「**多進程是開很多份獨立的程式副本**」。

---

### 📌 類比（生活比喻）

想像你在一間廚房（Process）做飯：

* **多執行緒**：你用一雙手（Threads）同時切菜、煮水、翻鍋──但這些都用同一張桌子、同一個瓦斯爐（共用記憶體）。
* **多進程**：你找了三個朋友（Processes）各自用不同廚房做菜──完全獨立互不干擾，但要溝通會比較慢（傳資料需序列化）。

---

### 🧠 結論

* **Thread 是 Process 的子單位**。
* 多執行緒開銷小、共享快，但容易衝突（資源搶用）。
* 多進程開銷大、獨立性強，但溝通成本高。

---

# 🔁 常見新手問題與迷思

## 1. **Thread 和 Process 差在哪裡？什麼時候用哪個？**

* **迷思**：以為兩者只是效能差異，實際上行為模型與記憶體共享方式完全不同。
* ✅ 建議：需要高效共享資料時用執行緒，需避免干擾或 CPU 密集工作時用進程。

---

## 2. **Python 的 Thread 為何沒變快？**

* **迷思**：以為多執行緒會自動加速任務，結果發現沒差或更慢。
* 🧱 原因：Python 有 **GIL（Global Interpreter Lock）**，它會阻止多個執行緒同時執行 Python bytecode。
* ✅ 解法：用 `multiprocessing` 或用 `threading` 跑 **I/O 任務（如下載、讀檔）** 才有效。

---

## 3. **多執行緒會不會互搶資源？會當掉嗎？**

* **迷思**：不小心寫了兩個執行緒同時改同一個變數，結果出錯。
* ✅ 答案：會！這叫 **競爭條件（race condition）**，需用 Lock / Queue 等同步機制。

---

## 4. **為什麼多進程執行很慢，還很佔記憶體？**

* **原因**：每個子進程是**完全複製**主程式的記憶體空間，初期開銷高。
* ✅ 建議：小型任務用 Thread，大型獨立工作才用 Process。

---

## 5. **能不能混合用？**

* ✅ 可以！這叫 **混合並行模型（Hybrid Concurrency）**，例如主程式用多進程，每個子進程內再跑多執行緒。

---

## 6. **我怎麼知道現在是哪個執行緒在跑？**

* 可用 `threading.current_thread()` 或 `multiprocessing.current_process()` 查看。

---

## 7. **多執行緒會加快 for 迴圈嗎？**

* 不一定，若是 CPU-bound 任務（大量運算），GIL 會造成阻礙，**多進程更合適**。

---

## 8. **Queue 跟 Lock 差在哪？**

* `Queue` 是安全的資料傳遞機制。
* `Lock` 是避免多執行緒同時操作資料的鎖。

---

## 9. **用 asyncio 就不用管 Thread 嗎？**

* `asyncio` 是**協程（Coroutine）**，不是 Thread，也不是 Process，但也是一種「非同步並發」模型。
* ✅ 適合處理大量 I/O，執行緒數量少但效率高。

---

## 10. **debug 多執行緒怎麼看得懂？**

* 多執行緒錯誤通常難以重現。建議使用 logging 模組、加上 thread ID、避免使用 `print`。

---

# asyncio

`asyncio` 是 Python 內建的一個模組，用來實作「**非同步 I/O 與協程**（asynchronous I/O and coroutines）」，是寫出高效能、非阻塞程式的現代手法之一，特別適合**處理大量 I/O 任務**，像是：

* 網路請求（例如：爬蟲、API 呼叫）
* 讀寫檔案（非 CPU-heavy）
* 等待外部事件（像是資料庫查詢、socket）

---

## 🔧 和 `threading`、`multiprocessing` 有什麼不同？

| 特性    | `asyncio` 協程     | 多執行緒 `threading`         | 多進程 `multiprocessing` |
| ----- | ---------------- | ------------------------ | --------------------- |
| 適合類型  | I/O 密集任務         | I/O 密集任務                 | CPU 密集任務              |
| 執行單元  | 協程（coroutine）    | 執行緒（thread）              | 進程（process）           |
| 記憶體空間 | 共用               | 共用                       | 獨立                    |
| 是否並行  | 非真正並行，但非阻塞       | 假並行（受 GIL 限制）            | 真並行（可用多核）             |
| 建立成本  | 最低               | 中                        | 高                     |
| 同步方式  | `await`, `async` | `Lock`, `Queue`, `Event` | `Pipe`, `Queue`       |

---

## 🧪 基本範例：使用 `asyncio` 寫非同步任務

```python
import asyncio

async def say_hi(delay, name):
    await asyncio.sleep(delay)  # 模擬 I/O 操作
    print(f"Hi, {name} after {delay} seconds")

async def main():
    await asyncio.gather(
        say_hi(1, "Alice"),
        say_hi(2, "Bob"),
        say_hi(3, "Charlie"),
    )

asyncio.run(main())
```

🟡 **執行順序不是照順序，而是誰先等完就先輸出**。

---

## ✅ 適合用 `asyncio` 的場景

* 爬蟲（async + aiohttp）
* 聊天伺服器（async socket）
* 高併發 API 呼叫
* GUI 程式的背景任務（例如 tkinter + asyncio）

---

## 🔒 常見誤區

1. `await` 只能在 `async def` 函數裡用
2. `asyncio.run()` **只能呼叫一次**（在頂層執行）
3. 用 `asyncio.sleep()` 取代 `time.sleep()`，才不會阻塞整個 event loop

---

# 多進程（Multiprocessing）加速繪圖

⚡ 注意：
if __name__ == "__main__" 一定要有！！（Windows 系統要求，否則 multiprocessing 會失敗）

processes=4 可以自己設定（如果電腦 CPU 比較強，可以開更多）

每個進程會獨立畫圖，不會互相干擾

生成速度會比單執行緒快很多！！

### 採用多進程，原本寫好的方法完全不用動?

對，你原本寫好的三個方法：

1. `get_weather_data()`
2. `get_trend_values(Loc_data, index)`
3. `plot_table(...)`

這三個方法邏輯清楚、結構健全，不需要任何更動。

---

### ✅ 原因分析如下：

#### `get_weather_data()`

* 只負責抓資料並儲存 JSON。
* 完全與併發、繪圖、進程無關 → 不動。

#### `get_trend_values(loc, index)`

* 根據傳入的單一區域資料 `loc`，生成該地區所有圖。
* 是我們「分派給進程的工作單元」，本身邏輯正確。
* 不須改，只要包進 `worker()` 呼叫即可。

#### `plot_table(...)`

> 也就是繪製折線圖方法的前身，甘特圖是後來追加！

* 單純繪圖並儲存圖片，不涉及共享資源或 GUI。
* 在每個子進程裡獨立執行，反而更穩定。
* 無需更動，只需注意字體路徑有支援中文即可。

---

# 為何要多經過一層 worker 方法

[參考版本](https://github.com/Li732375/Weather-diary/commit/278782e88f8501f94c35813a94200d1ee3e3d714< 278782e88f8501f94c35813a94200d1ee3e3d714)

### 🔧 1. **`map()` 更通用，與單參數函式相容**

許多程式一開始設計時，目標函式只接受「一個參數」，例如：

```python
def square(x):
    return x * x
```

這種情況下自然使用 `map()`，直覺簡單：

```python
pool.map(square, [1, 2, 3])
```

因此許多教學和模板習慣優先介紹 `map()`，因為它符合「80% 情況」：單參數函式。

---

### 🔄 2. **參數轉接技巧彈性更高，便於包裝邏輯**

使用 `worker()` 函式還有一個好處：

你可以在這裡「包裝錯誤處理、Log、預處理」等其他任務：

```python
def worker(args):
    try:
        loc, index, Date_Now = args
        print(f"處理：{loc['LocationName']}")
        return get_trend_values(loc, index, Date_Now)
    except Exception as e:
        return f"錯誤：{e}"
```

這樣一來，就能把錯誤集中在一處處理，比直接用 `starmap()` 更方便調試。

---

### 🧠 3. **某些人對 `starmap()` 的認識較少**

`map()` 是 Python 內建的概念，而 `starmap()` 是 `multiprocessing` 專屬 API，不是每位新手一開始就熟悉。這使得很多網路文章和 Stack Overflow 回答仍偏好用 `map()` + tuple unpack。

---
### 🔍 執行效率是否一樣？
幾乎一樣。在 CPython 的 multiprocessing.Pool 實作中：

map() 和 starmap() 底層使用同樣的任務分配與 IPC 管道（由 multiprocessing.forkserver 或 spawn 管理）；

效率差異微乎其微（除非你在 worker() 中多包了一層耗時的錯誤處理或 log）；

所以你可以理解為：

效率基本一樣，但語意與程式碼可讀性是最大差別。
### ✅ 何時應該直接用 `starmap()`？

當你：

* 你的函式就是接受多參數；
* 不需要在中間做額外包裝；
* 想要程式碼更簡潔直接。

這時 `starmap()` 更合適。

---

### 🧪 總結建議

| 狀況                  | 選擇方式                 |
| ------------------- | -------------------- |
| 單參數函式               | `map()`              |
| 多參數函式，簡單轉呼叫         | `starmap()`          |
| 多參數函式，但需錯誤處理/log 包裝 | `map()` + `worker()` |

---

### 平行處理應用時機

所以通常這些處理應用於：

1. 有批量資料(可疊代) 

2. 重複工作且輸出結果彼此沒有順序

3. 若有同樣儲存等寫入點，須留意競爭問題

那麼逢上多層迴圈怎辦，每層都使用該策略?

平行處理（不管是多進程、執行緒、或 async）**確實最適合用在：可分割、可重複、結果彼此獨立的批量任務**。
至於「多層迴圈要不要每層都採平行處理」，這是一個經典的效能設計問題，下面是完整的分析方式：

---

## ✅ 多層迴圈平行化的判斷原則

### 1. **外層優先（最常見策略）**

* **外層迴圈代表任務的單位更粗、粒度更大** → 效率最明顯。
* 優點：

  * 任務拆分成本小（不會切太細造成過多 overhead）。
  * 更容易控制資源數量。
* 範例：

```python
# 假設外層是「每個城市」
for city in cities:
    process(city)  # 可以將這層交給多進程 pool.map() 處理
```

---

### 2. **內層也可平行處理，但需特別留意以下條件**

若你**確實發現內層處理時間也長**（如影像處理、API 查詢、模型推論），可以考慮進一步平行化：

* ✅ 條件：

  * 任務彼此獨立。
  * CPU / I/O 成本值得攤平。
  * 有效控制資源總量（如開幾層 pool、async 佇列限制）。
* ❌ 風險：

  * **開兩層多進程容易爆炸**（例如開 4×8 = 32 個進程，在筆電就會炸掉）。
  * 競爭狀況、死鎖、同步問題變得更複雜。

---

### 3. **平行化層數最佳實務建議**

| 層數        | 建議                                             |
| --------- | ---------------------------------------------- |
| **一層外迴圈** | 最推薦，CPU 資源可控，容易 debug                          |
| **兩層**    | 僅當外層任務過少（如 3 筆資料），且內層耗時大，才考慮第二層 async / Thread |
| **三層以上**  | 幾乎不建議（除非是深度學習訓練等重度任務，且需用到 Dask、Ray 等工具）        |

---

## ✅ 實務評估流程

1. **Profile 效能**：使用 `time`, `cProfile`, `line_profiler` 找出最慢區段。
2. **確認資料切割點**：是否每層迴圈中，每項任務能被獨立執行？
3. **評估任務數量 vs 核心數**：

   * 外層任務 ≥ 核心數：直接外層平行化即可。
   * 外層任務少，但每筆內層多、又耗時 → 考慮內層 async。
4. **考慮資料輸出衝突**：是否會寫檔案、寫 DB？需要加鎖嗎？
5. **設限處理量**：避免爆炸性產生 1000+ 個任務（尤其是多進程）。

---

## 範例策略建議

```python
# 單層平行化（外層程式，適合用 multiprocessing）
with Pool(processes=cpu_count()) as pool:
    pool.map(worker_for_city, city_list)

# 若 city_list 太少，可在每個程式內，再使用 async 處理各時段任務
# def worker_for_city(city):
#     asyncio.run(process_all_time_slots(city))
```

---

