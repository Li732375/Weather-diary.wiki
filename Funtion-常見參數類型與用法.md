當在 Python 中定義 **函數（function）** 時，參數（arguments / args）是非常重要的一部分，控制函數的 **輸入與靈活度**，以下整理 **各種常見參數類型與用法**，搭配例子說明！

---

## 🧩 1. 位置參數（Positional Arguments）

### ✅ 定義方式：

```python
def greet(name, age):
    print(f"Hello, {name}! You are {age} years old.")
```

### ✅ 呼叫時：

```python
greet("Alice", 30)
```

📌 傳入的參數要依照順序來（第一個是 `name`，第二個是 `age`）。

---

## 🧩 2. 預設參數（Default Arguments）

你可以指定預設值，讓呼叫者可以選擇性傳入。

### ✅ 定義方式：

```python
def greet(name, age=18):
    print(f"Hello, {name}! You are {age} years old.")
```

### ✅ 呼叫時：

```python
greet("Bob")        # age 預設為 18
greet("Bob", 25)    # 覆蓋預設值
```

---

## 🧩 3. 關鍵字參數（Keyword Arguments）

你可以用參數名稱來指定，不需要照順序：

```python
greet(age=40, name="Charlie")
```

✅ 好處：可讀性高、順序無限制。

---

## 🧩 4. 任意參數（`*args`）

接收 **任意數量的位置參數**（組成一個 `tuple`）。

```python
def add_numbers(*args):
    return sum(args)

add_numbers(1, 2, 3, 4)   # => 10
```

* `args` 可以是任何名稱，但慣例寫作 `*args`
* 實際上是一個 tuple

---

## 🧩 5. 任意關鍵字參數（`**kwargs`）

接收任意數量的 **key=value** 參數（組成一個 `dict`）。

```python
def print_info(**kwargs):
    for key, value in kwargs.items():
        print(f"{key}: {value}")

print_info(name="Alice", age=25, country="Taiwan")
```

✅ 這在寫「彈性函數」時非常常見。

---

## 🧩 6. 綜合用法（順序有規則）

```python
def func(a, b=2, *args, **kwargs):
    pass
```

📌 **參數順序規則：**

```
位置參數 ➜ 預設參數 ➜ *args ➜ **kwargs
```

---

## 🧠 實務應用建議

| 想做什麼      | 建議參數寫法                 |
| --------- | ---------------------- |
| 要求一定要傳入參數 | 用普通位置參數                |
| 想要可選項     | 設定預設值                  |
| 想收集不定數量資料 | 用 `*args` 或 `**kwargs` |
| 想提高可讀性    | 用 keyword arguments    |

---

---

## ✅ `*args` 範例：加總任意個數字

```python
def add_all(*args):
    print("args =", args)
    return sum(args)

# 呼叫方式
result = add_all(10, 20, 30)
print("總和 =", result)
```

### 🧾 執行結果：

```
args = (10, 20, 30)
總和 = 60
```

📌 `*args` 會把所有位置參數收集成一個 tuple。

---

## ✅ `**kwargs` 範例：印出用戶資訊

```python
def print_user_info(**kwargs):
    print("kwargs =", kwargs)
    for key, value in kwargs.items():
        print(f"{key}: {value}")

# 呼叫方式
print_user_info(name="Alice", age=25, city="Taipei")
```

### 🧾 執行結果：

```
kwargs = {'name': 'Alice', 'age': 25, 'city': 'Taipei'}
name: Alice
age: 25
city: Taipei
```

📌 `**kwargs` 會把所有關鍵字參數收集成一個字典（dict）。

---

## ✅ 綜合使用範例

```python
def demo(a, b=1, *args, **kwargs):
    print("a =", a)
    print("b =", b)
    print("args =", args)
    print("kwargs =", kwargs)

# 呼叫
demo(10, 20, 30, 40, x=100, y=200)
```

### 🧾 輸出結果：

```
a = 10
b = 20
args = (30, 40)
kwargs = {'x': 100, 'y': 200}
```

## 7. 命名限制上是否為關鍵字?
---
參數名稱並**不一定**要叫 `args` 或 `kwargs`，只是 **Python 社群習慣這樣命名**（為了易讀性與統一風格）。

---

## ✅ 關鍵是「前綴符號」：`*` 和 `**`

* `*`：代表接收「多個位置參數」
* `**`：代表接收「多個關鍵字參數」

參數名稱可以自訂，像這樣也是完全合法的：

```python
def example(*values, **options):
    print("values =", values)
    print("options =", options)

example(1, 2, 3, debug=True, verbose=False)
```

### 🧾 輸出：

```
values = (1, 2, 3)
options = {'debug': True, 'verbose': False}
```

---

## ✅ 慣例名稱建議

| 寫法         | 用途      | 建議名稱     | 是否固定  |
| ---------- | ------- | -------- | ----- |
| `*args`    | 任意位置參數  | `args`   | ❌（可改） |
| `**kwargs` | 任意關鍵字參數 | `kwargs` | ❌（可改） |

但為了團隊合作與他人維護，還是建議使用大家熟悉的名稱 `*args`, `**kwargs`， unless 有明確理由自訂。

---
