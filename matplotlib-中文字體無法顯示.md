自己在機上跑程式時，圖片是能顯示中文字的，但 workflow 產生出來的卻只顯示空格？

# 繪圖裡的英文數字正常，中文字卻為空格

程式中指定了這行：
```
plt.rcParams['font.family'] = 'Microsoft JhengHei'
```

GitHub Actions 用的是 Ubuntu Linux，它 沒有安裝「微軟正黑體（Microsoft JhengHei）」，所以 matplotlib 無法正確繪製中文字，最終只能顯示空白或方塊。

解法：

1. 修改 daily.yml，加上安裝字型的步驟（建議 Google 開源中文字型 [Noto Sans CJK TC](https://fonts.google.com/noto/specimen/Noto+Sans+TC)）。
1. 追加確認已安裝的字型名稱（避免如下錯誤訊息，有安裝字型，但 matplotlib 在執行時找不到那個字型來正確渲染中文情形），在同步到主程式呼叫字型。

錯誤訊息：`findfont: Font family 'Noto Sans CJK TC' not found.`

參考網址：https://github.com/willismax/matplotlib_show_chinese_in_colab/blob/master/matplotlib_show_chinese_in_colab.ipynb

---
> 直接採用預設包含的中文字型？

GitHub Actions（預設作業系統 Ubuntu ）預設字型通常不含中文字。

> 不能在上面部署 JhengHei？

在 GitHub Actions（預設作業系統 Ubuntu ）上直接使用「微軟正黑體（Microsoft JhengHei）」不是預設可行的，因為：

1. GitHub Actions（預設作業系統 Ubuntu ）不是 Microsoft 內建字型，包括 Microsoft JhengHei。
1. 這些字型是微軟授權字型，不是開源的，不能直接用 apt 安裝，也不能合法地重新分發。
---

# 警告：找不到字型 DejaVu Sans
```
UserWarning: Glyph 21270 (\N{CJK UNIFIED IDEOGRAPH-5316}) missing from font(s) DejaVu Sans.
```
由於 matplotlib 在生成圖片時，使用的字體（如 DejaVu Sans）缺少某些字形，導致無法顯示特定的字符（例如中文字符）。你可以通過指定一個支持中文的字體來解決這個問題。